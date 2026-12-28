# Day 5 - FortiGate SD-WAN over Dual IPsec Tunnels

## Objective
HQ and a branch are each dual-homed to ISP1 and ISP2. Build one route-based
IPsec tunnel over each ISP, group both tunnels into a single SD-WAN zone on
each FortiGate, watch every path with a Performance SLA health check, and let
a Manual priority rule prefer ISP1 - so a dead ISP link fails over to the
backup tunnel automatically and fails back when it recovers.

Platform: PNETLab | Firewalls: FortiGate VM 7.4.14 (x2) | ISP routers: Cisco IOL (x2) | Hosts: Windows 10 (x2)

## Addressing
| Device | Interface | Address | Role |
|---|---|---|---|
| FGT-HQ | port1 (ISP1) | 198.51.100.2/30 | Tunnel HQ-BR-ISP1 endpoint |
| FGT-HQ | port2 (ISP2) | 203.0.113.2/30 | Tunnel HQ-BR-ISP2 endpoint |
| FGT-HQ | port3 (LAN) | 192.168.1.1/24 | HQ LAN gateway, PC 192.168.1.10 |
| FGT-BR | port1 (ISP1) | 198.51.101.2/30 | Tunnel HQ-BR-ISP1 endpoint |
| FGT-BR | port2 (ISP2) | 203.0.114.2/30 | Tunnel HQ-BR-ISP2 endpoint |
| FGT-BR | port3 (LAN) | 192.168.2.1/24 | Branch LAN gateway, PC 192.168.2.10 |

## Design
1. **Underlay pinning** - Four /32 static routes force each tunnel endpoint
   out of its own ISP link, so the two tunnels never share one fate.
2. **Route-based IPsec** - Custom tunnels, IKEv1 main mode, PSK, matched
   Phase 1/2 proposals, DH group 14, PFS on, selectors 0.0.0.0/0.
   Routing decides what enters the tunnel - required for SD-WAN steering.
3. **SD-WAN zone** - Zone `SDWAN` on both sides; members HQ-BR-ISP1
   (priority 1) and HQ-BR-ISP2 (priority 2), gateway 0.0.0.0, cost 0.
   Policies and the remote-LAN route point at the zone, NAT off.
4. **Health check** - Performance SLA ping to the remote LAN gateway through
   each member every 500 ms, 5 failures = dead, restore after 5 successes.
5. **Rule** - Manual strategy, ISP1 tunnel preferred, ISP2 backup
   (BR-Traffic on HQ, HQ-Traffic on the branch).

## What was proven
- Both tunnels Up together; LAN-to-LAN ping through the SD-WAN zone 4/4.
- Health check: both members alive, ~2 ms latency, 0% loss.
- **Failover**: ISP1 stopped during a continuous ping - exactly one reply
  lost, traffic continued over the ISP2 tunnel, rule showed
  "Selected route" on HQ-BR-ISP2.
- **Failback**: ISP1 restored - selected route returned to HQ-BR-ISP1
  automatically, no ping loss.

## Traps hit and fixed
- Tunnel stayed down: GUI Custom template leaves `net-device disable`, so no
  tunnel interface existed. Fixed with `set net-device enable`.
- IKE debug: `ignoring request to establish IPsec SA, no policy configured` -
  FortiOS will not raise a tunnel until a policy references its interface.
- Health check dead on both members: unnumbered tunnels give probes no
  returnable source IP. Fixed with an explicit health-check `set source`.
- A tunnel referenced by a policy/route cannot join an SD-WAN zone:
  delete references, join the zone, rebuild policies/route on the zone.
- With Manual strategy the Measured SLA field is locked by design;
  failover is driven by health-check link status.

## Files
- `Day05-FortiGate-SDWAN-Lab.pdf` - full lab document with steps and evidence
- `configs.md` - configuration summary for both FortiGates
- `screenshots/` - ordered evidence screenshots
