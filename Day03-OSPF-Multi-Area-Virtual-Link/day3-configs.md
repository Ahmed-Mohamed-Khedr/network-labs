# Day 3 – Full Configurations (as built and verified, 29 Nov 2026)

## HQ — ABR (Areas 0/1/2), RID 1.1.1.1
```
hostname HQ
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
interface Ethernet0/0
 description HQ-LAN-Area0
 ip address 192.168.1.1 255.255.255.0
!
interface Ethernet1/1
 description to-BR1-Area1
 ip address 10.0.12.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Day3@OSPF
!
interface Ethernet2/2
 description to-BR2-Area2
 ip address 10.0.13.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Day3@OSPF
!
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 1.1.1.1 0.0.0.0 area 0
 network 10.0.12.0 0.0.0.3 area 1
 network 10.0.13.0 0.0.0.3 area 2
 passive-interface Ethernet0/0
 passive-interface Loopback0
 area 2 virtual-link 4.4.4.4 authentication message-digest
 area 2 virtual-link 4.4.4.4 message-digest-key 1 md5 Day3@OSPF
```

## BR1 — Internal (Area 1), RID 2.2.2.2
```
hostname BR1
!
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
!
interface Ethernet0/0
 description BR1-LAN-Area1
 ip address 192.168.2.1 255.255.255.0
!
interface Ethernet1/1
 description to-HQ-Area1
 ip address 10.0.12.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Day3@OSPF
!
router ospf 1
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 1
 network 192.168.2.0 0.0.0.255 area 1
 network 2.2.2.2 0.0.0.0 area 1
 passive-interface Ethernet0/0
 passive-interface Loopback0
```

## BR2 — Internal / Transit (Area 2), RID 3.3.3.3
```
hostname BR2
!
interface Loopback0
 ip address 3.3.3.3 255.255.255.255
!
interface Ethernet0/0
 description BR2-LAN-Area2
 ip address 192.168.3.1 255.255.255.0
!
interface Ethernet2/2
 description to-HQ-Area2
 ip address 10.0.13.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Day3@OSPF
!
interface Ethernet3/3
 description to-BR3-Area2
 ip address 10.0.34.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Day3@OSPF
!
router ospf 1
 router-id 3.3.3.3
 network 10.0.13.0 0.0.0.3 area 2
 network 10.0.34.0 0.0.0.3 area 2
 network 192.168.3.0 0.0.0.255 area 2
 network 3.3.3.3 0.0.0.0 area 2
 passive-interface Ethernet0/0
 passive-interface Loopback0
```

## BR3 — ABR (Areas 2/3) + ASBR, RID 4.4.4.4
```
hostname BR3
!
interface Loopback0
 ip address 4.4.4.4 255.255.255.255
!
interface Ethernet0/0
 description BR3-LAN-Area3
 ip address 192.168.4.1 255.255.255.0
!
interface Ethernet1/1
 description External-to-R9-NO-OSPF
 ip address 172.16.4.1 255.255.255.252
!
interface Ethernet3/3
 description to-BR2-Area2
 ip address 10.0.34.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Day3@OSPF
!
ip route 172.16.5.0 255.255.255.0 172.16.4.2
!
router ospf 1
 router-id 4.4.4.4
 network 10.0.34.0 0.0.0.3 area 2
 network 192.168.4.0 0.0.0.255 area 3
 network 4.4.4.4 0.0.0.0 area 3
 passive-interface Ethernet0/0
 passive-interface Loopback0
 redistribute static subnets
 area 2 virtual-link 1.1.1.1 authentication message-digest
 area 2 virtual-link 1.1.1.1 message-digest-key 1 md5 Day3@OSPF
```

## R9 — External router (NO OSPF)
```
hostname R9-EXT
!
interface Ethernet1/1
 description to-BR3
 ip address 172.16.4.2 255.255.255.252
!
interface Loopback0
 ip address 172.16.5.1 255.255.255.0
!
ip route 0.0.0.0 0.0.0.0 172.16.4.1
```

## VPCS hosts
```
HQ PC:   ip 192.168.1.10 192.168.1.1 24
BR1 PC:  ip 192.168.2.10 192.168.2.1 24
BR2 PC:  ip 192.168.3.10 192.168.3.1 24
BR3 PC:  ip 192.168.4.10 192.168.4.1 24
```
