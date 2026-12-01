# Day 4 – BGP: eBGP to the ISP + iBGP Inside the Company

## Objective
Give the Day 3 multi-area OSPF company an Internet edge. Build an eBGP session between the company edge (BR3) and an ISP router, receive the default route and a public network by BGP, advertise one summary for the whole company, inject the default into OSPF so every site reaches the Internet, then add an iBGP session between HQ and BR3 and fix the classic iBGP next-hop problem.

Built as a copy of the Day 3 lab (Day03 cloned to Day04) — the OSPF design, Virtual Link and MD5 authentication are unchanged.

## BGP design
Platform: PNETLab | Routers: Cisco IOL L3 (x5) | Hosts: VPCS (x4)

| Router | BGP role | AS | Peers |
|---|---|---|---|
| BR3 | Edge / ASBR | 65001 | eBGP → R9 (172.16.4.2), iBGP → HQ (1.1.1.1) |
| HQ | iBGP peer | 65001 | iBGP → BR3 (4.4.4.4), loopback peering |
| R9 | ISP | 65002 | eBGP → BR3 (172.16.4.1) |
| BR1, BR2 | No BGP | – | Default received from OSPF only |

Addressing additions: BR3–R9 link 172.16.4.0/30 (from Day 3); R9 Loopback1 203.0.113.1/32 represents a host on the public Internet.

## What was proven
1. **eBGP session** – BR3 ↔ R9 came up, Established with **2 prefixes received**: the default route and 203.0.113.1/32. R9's old static default route was removed first — it now learns the company summary 192.168.0.0/16 from BGP.
2. **Summary advertisement** – BR3 advertises 192.168.0.0/16 for the whole company, anchored by a Null0 static route so the BGP `network` statement has an exact RIB match.
3. **Default into OSPF** – `default-information originate` (deliberately WITHOUT `always`): HQ's table gained `O*E2 0.0.0.0/0 [110/1] via 10.0.13.2`. If the BGP session dies, the default honestly disappears instead of black-holing the company.
4. **End to end** – HQ PC pings 203.0.113.1: 5/5 replies, TTL 252.
5. **iBGP next hop** – HQ↔BR3 iBGP session Established on loopbacks. HQ first received the ISP routes with next hop **172.16.4.2 unchanged** — iBGP does not rewrite the next hop. Fix: `neighbor 1.1.1.1 next-hop-self` on BR3 → HQ's BGP table now shows next hop **4.4.4.4** for both routes, and 203.0.113.1/32 is installed in HQ's routing table as `B [200/0] via 4.4.4.4`.
6. **Break & fix** – R9's neighbor was set to the wrong AS (65099). The session never established; R9 logged `%BGP-3-NOTIFICATION ... 2/2 (peer in wrong AS)`. Correcting the AS recovered the session and all prefixes.

## Key configuration excerpts
BR3 (edge):
