# Day 3 – OSPF Multi-Area Design, Virtual Link & MD5 Authentication

## Objective
Design a scalable OSPF network for a company with a Headquarters and three branches, where every site lives in its own area. Prove what breaks when an area has no connection to the backbone (Area 0), repair it with an OSPF Virtual Link, redistribute an external network, and secure every OSPF adjacency with MD5 authentication.

## Topology
Platform: PNETLab | Routers: Cisco IOL L3 (x5, incl. external router) | Hosts: VPCS (x4)

| Router | Role | Areas | Router ID |
|---|---|---|---|
| HQ | ABR | 0 / 1 / 2 | 1.1.1.1 |
| BR1 | Internal | 1 | 2.2.2.2 |
| BR2 | Internal (Transit) | 2 | 3.3.3.3 |
| BR3 | ABR + ASBR | 2 / 3 | 4.4.4.4 |
| R9 | External (no OSPF) | – | – |

## IP Plan
| Link / Network | Subnet | Area |
|---|---|---|
| HQ LAN | 192.168.1.0/24 (PC .10, GW .1) | 0 |
| HQ – BR1 | 10.0.12.0/30 | 1 |
| BR1 LAN | 192.168.2.0/24 (PC .10, GW .1) | 1 |
| HQ – BR2 | 10.0.13.0/30 | 2 |
| BR2 LAN | 192.168.3.0/24 (PC .10, GW .1) | 2 |
| BR2 – BR3 | 10.0.34.0/30 | 2 (Transit) |
| BR3 LAN | 192.168.4.0/24 (PC .10, GW .1) | 3 |
| BR3 – R9 | 172.16.4.0/30 (BR3 .1, R9 .2) | external |
| R9 network | 172.16.5.0/24 (Lo0 172.16.5.1) | external |

## What was proven
1. **Isolation** – OSPF built WITHOUT the Virtual Link: all physical adjacencies FULL, but HQ had **no route to 192.168.4.0/24** and the HQ PC ping to the BR3 PC failed ("Destination host unreachable" from HQ). The control ping to the BR1 PC worked.
2. **Virtual Link** – `area 2 virtual-link` between the ABRs (RIDs 1.1.1.1 ↔ 4.4.4.4) across Transit Area 2. Adjacency came up FULL on **OSPF_VL0**; 192.168.4.0/24 appeared at HQ as **O IA** (cost 30) and the end-to-end ping succeeded. Traceroute: HQ → BR2 → BR3 → target.
3. **LSA diversity** – Type 1 (Router), Type 3 (Summary, from the ABRs) and Type 5 (External, from redistribution) LSAs, giving **O, O IA and O E2** routes side by side in one table.
4. **Redistribution** – BR3 redistributes a static route to 172.16.5.0/24 (R9's network) into OSPF and acts as ABR + ASBR. HQ PC pings 172.16.5.1 end to end.
5. **Security** – Passive interfaces on all LANs, and **MD5 cryptographic authentication** on all three WAN links AND on the Virtual Link (verified: "Cryptographic authentication enabled, Youngest key id is 1", all adjacencies FULL).

## Key configuration excerpts
HQ (ABR):
```
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 1
 network 10.0.13.0 0.0.0.3 area 2
 area 2 virtual-link 4.4.4.4
```
BR3 (ABR + ASBR):
```
router ospf 1
 router-id 4.4.4.4
 network 10.0.34.0 0.0.0.3 area 2
 network 192.168.4.0 0.0.0.255 area 3
 redistribute static subnets
 area 2 virtual-link 1.1.1.1
ip route 172.16.5.0 255.255.255.0 172.16.4.2
```
WAN links: `ip ospf network point-to-point`, `ip ospf authentication message-digest`, `ip ospf message-digest-key 1 md5 <key>`.

## Real troubleshooting from this lab
The BR3–R9 link was up/up but passed no traffic (ARP Incomplete, ping 0%). Restarts and rebuilding the link did not help. `show cdp neighbors` showed R9, proving Layer 2 was alive — so the fault was Layer 3: R9's address had been typed as **17.16.4.2** instead of **172.16.4.2**. One missing digit put the two routers on different networks. Lesson: up/up means the cable works; it does not mean the address is right.

## Files in this folder
- `01-topology.png` – final topology with area plan, LSA types and per-router config notes
- `02-isolation-failed-ping.png` – Branch 3 unreachable before the Virtual Link
- `03-hq-neighbors-and-routes.png` – all adjacencies FULL (incl. OSPF_VL0) and the full routing table (O / O IA / O E2)
- `04-md5-authentication.png` – cryptographic authentication enabled on BR1
- `05-final-pings.png` – HQ PC reaching 192.168.4.10 and 172.16.5.1 after the fix
