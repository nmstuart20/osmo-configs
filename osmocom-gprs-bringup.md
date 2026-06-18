# Osmocom GPRS Data Bring-Up: Debugging Runbook

End-to-end notes for bringing up GPRS data service on a private Osmocom GSM
network (osmo-bsc / osmo-pcu / osmo-sgsn / osmo-ggsn), using a USRP B205mini
for RF and a test handset. Captures the full chain of issues resolved, in
order, with the exact commands and config changes that fixed each one.

**Environment:** Ubuntu 24 guest in a macOS-hosted VM (UTM / Apple
Virtualization), B205mini over USB, BLU Z4 handset.

**Software versions:**
- OsmoSGSN 1.12.0.81
- OsmoPCU 1.5.2.3
- OpenGGSN 0.94.1
- OsmoBSC (matching build)

---

## Summary of issues resolved

| # | Symptom | Layer | Root cause | Fix |
|---|---------|-------|-----------|-----|
| 1 | `Rejecting message without NSVCI` | NS/Gb | SGSN had no NSVC matching the BSC's static config | Add `nse`/`nsvc` to SGSN `ns` node |
| 2 | NSVC stuck `RECOVERING` / `DEAD` | NS/Gb | Dialect mismatch — SGSN static-alive vs PCU RESET/BLOCK | Use `nsvc ipa` (RESET/BLOCK) form |
| 3 | `Create PDP ctx req timed out`, GGSN silent | GTP | GGSN instance + APN in shutdown; tun never created | Add `no shutdown` (APN **and** ggsn) |
| 4 | Phone packets reach `apn0` but not forwarded | Host routing | `rp_filter` strict-mode reverse-path drop | Set `rp_filter=0` |
| 5 | Forwarded + MASQUERADE'd, but no reply | Hypervisor | macOS vmnet Shared NAT won't return masqueraded subscriber flows | Bridged/bare-metal, or demo against local target |

---

## 1. NS/Gb layer — static NSVC + correct dialect

### Symptom
```
DLNS NOTICE gprs_ns2.c:726 NSEI=1234 Rejecting message without NSVCI.
Tx NS STATUS (cause=PDU not compatible with protocol state)
```
Later, after a partial fix, `show ns` showed the NSVC stuck:
```
RECOVERING PERSIST ... DEAD (cause: remote)
```

### Root cause
The BSC pushes a **static** Gb config to the co-located PCU (`gprs nsvc 0
nsvci 1234 ...`), which uses the ip.access **RESET/BLOCK** dialect. The SGSN
had no matching NSVC at all, then once one was added with the plain `nsvc udp`
form, it came up as **static-alive** (ALIVE/ALIVE-ACK only, no RESET) — which
the PCU (waiting for a RESET-ACK) never accepts. The two sides must use the
same dialect.

Key tell in `show ns`:
- PCU side: `NSVCI 01234: RESET DYNAMIC` ← ip.access RESET/BLOCK
- SGSN side (wrong): `RECOVERING PERSIST` with no NSVCI ← static-alive

### Fix — `osmo-sgsn.cfg`
Use the `ipa` NSVC form so the SGSN speaks RESET/BLOCK with a pinned NSVCI:

```
ns
 bind udp local
  listen 127.0.0.1 23000
 nse 1234
  nsvc ipa local 127.0.0.1 23001 nsvci 1234
```

- `local` is the bind name from `bind udp local`
- `nse 1234` matches the BSC's `gprs nsei 1234`
- `nsvci 1234` matches the BSC's `gprs nsvc 0 nsvci 1234` and the PCU's `NSVCI 01234`
- remote `127.0.0.1:23001` matches the BSC's `gprs nsvc 0 local udp port 23001`
- SGSN listens on `127.0.0.1:23000` (BSC's `remote udp port 23000`)

The three `nsvc` sub-types under the `nse` node:
- `fr`  — frame relay
- `udp` — NS over UDP (static-alive)
- `ipa` — NS over UDP, **ip.access style (uses RESET/BLOCK)** ← the one you want here

### Verify
```
# SGSN VTY (telnet localhost 4245)
show ns
# Want: NSEI 1234 NSVC ALIVE / UNBLOCKED (not RECOVERING/DEAD)
```
Once the NSVC is UNBLOCKED, the BVC reset for BVCI 1234 follows and the BTS
GPRS NSE flips to `Oper 'Enabled'`.

---

## 2. GTP / GGSN — take it out of shutdown

### Symptom
```
# SGSN
sgsn_libgtp.c:413 Create PDP ctx req timed out
gsn.c:289 Retransmit req queue timeout of seq 32768
```
`tcpdump -i lo udp port 2123` showed Create PDP Context Requests going
`127.0.0.6 -> 127.0.0.2` with **no response**. The GGSN was running but the
tun device `apn0` did not exist:
```
$ ip addr show apn0
Device "apn0" does not exist.
```
GGSN foreground startup printed only its telnet/CTRL banners and then idled —
no "Successfully started", no "Opening tun device apn0".

### Root cause
In current osmo-ggsn, **both the GGSN instance and each APN start in shutdown
mode** and must be explicitly enabled. Without `no shutdown`, the daemon parses
config, opens its VTY/CTRL, and idles — no tun, no GTP processing.

### Fix — `osmo-ggsn.cfg`
```
ggsn ggsn0
 gtp state-dir /tmp
 gtp bind-ip 127.0.0.2
 apn internet
  gtpu-mode tun
  tun-device apn0
  type-support v4
  mtu default apply
  ip prefix dynamic 10.45.0.0/16
  ip dns 0 8.8.8.8
  ip dns 1 8.8.4.4
  ip ifconfig 10.45.0.1/16
  no shutdown          # <-- enables the APN
 default-apn internet
 no shutdown ggsn       # <-- enables the GGSN instance
```

Note the two distinct commands:
- `no shutdown` inside the `apn` block
- `no shutdown ggsn` inside the `ggsn` block

> If you add the IPv6 / v4v6 APNs (`inet6`, `inet46`) back later, each needs
> its own `no shutdown`, and the host must have working IPv6 or those APNs can
> abort startup.

### Verify
On restart you should now see:
```
TUN(apn0,...): Physical link state changed: UP
NETDEV(apn0,...): MTU changed: 1420
GGSN(ggsn0): Successfully started
```
and:
```
$ ip addr show apn0      # apn0 with 10.45.0.1/16
```
On a data attempt:
```
PDP(<imsi>:5): Successful PDP Context Creation: APN=...(internet), IPv4=10.45.0.2
PDP(<imsi>:5): Packet received on APN(internet): forwarding to tun apn0
```

---

## 3. Host routing — forwarding, NAT, and rp_filter

At this point the phone gets an IP (e.g. `10.45.0.x`), packets land on `apn0`,
but nothing reaches the internet. This is pure host-side Linux routing.

### The rp_filter gotcha
Packets arrived on `apn0` but the FORWARD chain counters stayed at zero —
they were being dropped **before** FORWARD by strict reverse-path filtering.
Loosening `rp_filter` is what got packets flowing into FORWARD.

### Commands — apply all of these

```bash
# --- 1. Enable IPv4 forwarding ---
sudo sysctl -w net.ipv4.ip_forward=1

# --- 2. Loosen reverse-path filtering (THIS was the blocker) ---
sudo sysctl -w net.ipv4.conf.all.rp_filter=0
sudo sysctl -w net.ipv4.conf.default.rp_filter=0
sudo sysctl -w net.ipv4.conf.apn0.rp_filter=0

# --- 3. Identify the real uplink interface ---
ip route get 8.8.8.8        # note the "dev XXX" (here: enp0s1)

# --- 4. NAT subscriber pool out the uplink ---
sudo iptables -t nat -A POSTROUTING -s 10.45.0.0/16 -o enp0s1 -j MASQUERADE

# --- 5. Allow forwarding both directions ---
sudo iptables -A FORWARD -i apn0   -o enp0s1 -j ACCEPT
sudo iptables -A FORWARD -i enp0s1 -o apn0   -m state --state RELATED,ESTABLISHED -j ACCEPT

# --- 6. (optional) Clamp TCP MSS to path MTU (tun MTU is 1420) ---
sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

Replace `enp0s1` with whatever `ip route get 8.8.8.8` reports.

### Verify the path with paired captures
```bash
# terminal 1 — phone -> tun
sudo tcpdump -i apn0 -n host 8.8.8.8
# terminal 2 — masqueraded egress
sudo tcpdump -i enp0s1 -n host 8.8.8.8
```
Hit `8.8.8.8` on the phone. Success at the host boundary looks like:
```
# apn0:    10.45.0.4.20120 > 8.8.8.8.80: Flags [S] ...
# enp0s1:  x.x.x.x.20120 > 8.8.8.8.80: Flags [S] ...   (source rewritten)
```

Check counters are incrementing:
```bash
sudo iptables -L FORWARD -n -v
sudo iptables -t nat -L POSTROUTING -n -v
```

---

## 4. The hypervisor NAT wall (macOS vmnet)

### Symptom
The SYN egresses `enp0s1` correctly rewritten to the VM's IP
(`x.x.x.x`), but **no SYN-ACK ever returns**. The VM's own traffic to the
same destination works fine.

### Root cause
The macOS **vmnet Shared NAT** only returns traffic for the VM's *native*
flows. Doubly-NAT'd subscriber traffic (subscriber → MASQUERADE → vmnet) is
not tracked/returned, even though it's sourced from the VM's own IP. This is a
known limitation of NAT-mode hypervisor networking when the guest acts as a
router. **Not fixable from inside the guest.**

### Confirm it's vmnet (not the destination)
```bash
curl -v -m 5 http://8.8.8.8/    # VM's own flow — vmnet WILL return this
```
If the VM's own connection works but the forwarded one (identical source IP)
doesn't, that's airtight: vmnet drops the forwarded flow's return.

### Real fixes for public-internet egress
1. **Bridged over *wired* Ethernet.** UTM bridged mode over Wi-Fi is
   notoriously broken (APs drop frames whose MAC ≠ the associated station). On
   wired Ethernet the VM gets a real LAN IP and egresses through the physical
   router's NAT, which returns traffic normally.
2. **Run the core on a native Linux host / bare metal.** MASQUERADE goes
   straight out the physical NIC — no second NAT. Also removes
   USB-through-hypervisor timing jitter, which matters for the B205mini.

---

## 5. Working demo without leaving the VM

To prove the **full GPRS data plane** (attach → PDP → bidirectional
user-plane) without depending on vmnet, serve a page from the VM itself. The
phone hits `apn0`'s address (`10.45.0.1`), the reply goes straight back down
the tunnel — no forwarding, no MASQUERADE, no vmnet involved.

```bash
mkdir -p /tmp/gprs-demo && cd /tmp/gprs-demo
echo '<h1>GPRS works.</h1><p>Served from osmo-ggsn apn0 over a private GSM/GPRS network.</p>' > index.html
sudo python3 -m http.server 80 --bind 0.0.0.0
```

If ufw is active, allow inbound on the tun:
```bash
sudo ufw status
sudo ufw allow in on apn0 to any port 80   # only if ufw is active
```

From the phone's browser:
```
http://10.45.0.1/
```

Watch the round trip (SYN, SYN-ACK, data all present):
```bash
sudo tcpdump -i apn0 -n host 10.45.0.1
```

> Use the raw IP, not a hostname — the phone's DNS (`8.8.8.8`) isn't reachable
> in this config (same vmnet limitation).

---

## 6. After a restart — expected GMM behavior

On SGSN restart you'll see:
```
DMM ERROR gprs_gmm.c:1762 ... Rejecting GMM RA Update Request: MS should GMM Attach first
DMM NOTICE gprs_gmm.c:1831 ... Rejecting RA Update Request with cause 'Implicitly detached' (10)
```
This is **correct and self-healing.** The SGSN lost MM state on restart; the
phone still holds a P-TMSI and sends a Routing Area Update. Cause #10
("Implicitly detached") tells the phone to drop its stale GMM context and
re-Attach. Toggle airplane mode (or mobile data) to force an immediate fresh
Attach, then watch for `GMM ATTACH REQUEST → ACCEPT → COMPLETE` followed by
`ACTIVATE PDP CONTEXT REQ`.

---

## 7. Making it survive reboots

`sysctl -w` settings and `iptables` rules are **not persistent** — they vanish
on reboot or network restart (this bit mid-session).

### Persist sysctls
```bash
sudo tee /etc/sysctl.d/99-gprs.conf >/dev/null <<'EOF'
net.ipv4.ip_forward=1
net.ipv4.conf.all.rp_filter=0
net.ipv4.conf.default.rp_filter=0
EOF
sudo sysctl --system
```
> `apn0` only exists when osmo-ggsn is running, so set its per-interface
> `rp_filter` from a bring-up script (below) rather than sysctl.d.

### Persist iptables
```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

### Or a bring-up script alongside the Osmocom stack
```bash
#!/usr/bin/env bash
# gprs-net-up.sh — run after osmo-ggsn is up and apn0 exists
set -euo pipefail
UPLINK="$(ip route get 8.8.8.8 | grep -oP 'dev \K\S+')"

sysctl -w net.ipv4.ip_forward=1
sysctl -w net.ipv4.conf.all.rp_filter=0
sysctl -w net.ipv4.conf.apn0.rp_filter=0

iptables -t nat -C POSTROUTING -s 10.45.0.0/16 -o "$UPLINK" -j MASQUERADE 2>/dev/null \
  || iptables -t nat -A POSTROUTING -s 10.45.0.0/16 -o "$UPLINK" -j MASQUERADE
iptables -C FORWARD -i apn0 -o "$UPLINK" -j ACCEPT 2>/dev/null \
  || iptables -A FORWARD -i apn0 -o "$UPLINK" -j ACCEPT
iptables -C FORWARD -i "$UPLINK" -o apn0 -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null \
  || iptables -A FORWARD -i "$UPLINK" -o apn0 -m state --state RELATED,ESTABLISHED -j ACCEPT

echo "GPRS forwarding/NAT applied via $UPLINK"
```

---

## Reference — VTY ports

| Daemon | VTY port |
|--------|----------|
| osmo-bsc | 4242 |
| osmo-pcu | 4240 |
| osmo-sgsn | 4245 |
| osmo-ggsn | 4260 |

## Reference — IP / port map for this bench

| Element | Address |
|---------|---------|
| SGSN GTP local | 127.0.0.6 |
| GGSN GTP bind | 127.0.0.2 |
| SGSN NS listen | 127.0.0.1:23000 |
| PCU/BSC NS local | 127.0.0.1:23001 |
| NSEI / NSVCI / BVCI | 1234 |
| Subscriber pool | 10.45.0.0/16 (gw 10.45.0.1) |
