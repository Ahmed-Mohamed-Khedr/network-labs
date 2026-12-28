# Day 5 - Configuration Summary

## FGT-HQ
- port1 ISP1: 198.51.100.2/30, ping only
- port2 ISP2: 203.0.113.2/30, ping only
- port3 LAN: 192.168.1.1/24
- Static routes: 198.51.101.2/32 via 198.51.100.1 port1;
  203.0.114.2/32 via 203.0.113.1 port2; 192.168.2.0/24 via SDWAN zone
- Tunnels: HQ-BR-ISP1 (remote 198.51.101.2, port1),
  HQ-BR-ISP2 (remote 203.0.114.2, port2); IKEv1 main, PSK, DH14, PFS,
  selectors 0.0.0.0/0, auto-negotiate + keep-alive, net-device enable
- SD-WAN zone SDWAN: members HQ-BR-ISP1 priority 1, HQ-BR-ISP2 priority 2,
  gateway 0.0.0.0, cost 0
- Policies: LAN-to-BR (port3 -> SDWAN), BR-to-LAN (SDWAN -> port3),
  all/all, always, ALL, ACCEPT, NAT off
- Health check "Health BR": ping 192.168.2.1, all members, 500 ms,
  5 failures inactive, restore after 5, update static route,
  source 192.168.1.1 (CLI)
- SD-WAN rule BR-Traffic: Manual, preference HQ-BR-ISP1 then HQ-BR-ISP2

## FGT-BR
- port1 ISP1: 198.51.101.2/30, ping only
- port2 ISP2: 203.0.114.2/30, ping only
- port3 LAN: 192.168.2.1/24
- Static routes: 198.51.100.2/32 via 198.51.101.1 port1;
  203.0.113.2/32 via 203.0.114.1 port2; 192.168.1.0/24 via SDWAN zone
- Tunnels: HQ-BR-ISP1 (remote 198.51.100.2, port1),
  HQ-BR-ISP2 (remote 203.0.113.2, port2); same proposals as HQ
- SD-WAN zone SDWAN: same members and priorities
- Policies: LAN-to-HQ (port3 -> SDWAN), HQ-to-LAN (SDWAN -> port3),
  all/all, always, ALL, ACCEPT, NAT off
- Health check "Health HQ": ping 192.168.1.1, source 192.168.2.1 (CLI)
- SD-WAN rule HQ-Traffic: Manual, preference HQ-BR-ISP1 then HQ-BR-ISP2

## Key CLI
```
config vpn ipsec phase1-interface
    edit HQ-BR-ISP1
        set net-device enable
    next
end

config system sdwan
    config health-check
        edit "Health BR"
            set source 192.168.1.1
        next
    end
end

diagnose sys sdwan health-check status
diagnose vpn ike gateway list
```
