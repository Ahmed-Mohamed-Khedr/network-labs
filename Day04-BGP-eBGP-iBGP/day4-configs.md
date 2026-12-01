# Day 4 – Configuration Changes (on top of Day 3, as built and verified, 1 Dec 2026)

Base: every router keeps its full Day 3 configuration (see day3-configs.md in the Day03 folder). Below are ONLY the Day 4 additions/changes per router.

## R9 — ISP router (AS 65002)
Removed: the Day 3 static default route (ip route 0.0.0.0 0.0.0.0 172.16.4.1). R9 now learns the company networks from BGP itself.

interface Loopback1
 ip address 203.0.113.1 255.255.255.255
!
router bgp 65002
 neighbor 172.16.4.1 remote-as 65001
 neighbor 172.16.4.1 default-originate
 network 203.0.113.1 mask 255.255.255.255

## BR3 — Company edge: ABR + ASBR + BGP speaker (AS 65001)

ip route 192.168.0.0 255.255.0.0 Null0
!
router bgp 65001
 neighbor 172.16.4.2 remote-as 65002
 network 192.168.0.0 mask 255.255.0.0
 neighbor 1.1.1.1 remote-as 65001
 neighbor 1.1.1.1 update-source Loopback0
 neighbor 1.1.1.1 next-hop-self
!
router ospf 1
 default-information originate

Notes:
- The Null0 route anchors the 192.168.0.0/16 summary so the BGP network statement has an exact match in the RIB.
- default-information originate is used WITHOUT always: BR3 advertises the default into OSPF only while it really has one.
- next-hop-self is set toward HQ only (the iBGP neighbor).

## HQ — iBGP peer (AS 65001)

router bgp 65001
 neighbor 4.4.4.4 remote-as 65001
 neighbor 4.4.4.4 update-source Loopback0

## BR1 / BR2
No changes. They receive the default route purely from OSPF (O*E2).

## Verification evidence (1 Dec 2026)
- BR3 show ip bgp summary: neighbor 172.16.4.2 (AS 65002) Established, 2 prefixes received; neighbor 1.1.1.1 (iBGP) Established.
- BR3 show ip route bgp: B* 0.0.0.0/0 [20/0] via 172.16.4.2 and B 203.0.113.1/32 [20/0] via 172.16.4.2.
- HQ show ip route: O*E2 0.0.0.0/0 [110/1] via 10.0.13.2.
- HQ show ip bgp BEFORE next-hop-self: next hop 172.16.4.2 unchanged; AFTER: 4.4.4.4. HQ RIB: B 203.0.113.1 [200/0] via 4.4.4.4.
- HQ PC: ping 203.0.113.1 — 5/5 replies, TTL 252.
- Break/fix: R9 remote-as 65099 → NOTIFICATION 2/2 (peer in wrong AS); corrected to 65001 → session Up, prefixes back.
