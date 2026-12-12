# CCNA Labs

Hands-on labs from my CCNA 200-301 journey — built in Cisco Packet Tracer, 1 hour a day.

## Project 1 — Small Office LAN

**Scenario:** A 4-person office needs its first network. All PCs share one LAN, and the switch must be manageable securely over SSH — not left open with default settings.

**Topology:** 1 switch (Cisco 2960, SW1), 4 PCs (PC1–PC4). Straight-through cables from PC1–PC4 to Fa0/1–Fa0/4. Network 192.168.1.0/24.

**IP plan:**

| Device | Address | Notes |
|---|---|---|
| SW1 (2960) — SVI VLAN 1 | 192.168.1.2 /24 | Management address for SSH |
| PC1 | 192.168.1.11 /24 | Gateway: 192.168.1.1 (reserved for a future router) |
| PC2 | 192.168.1.12 /24 | Gateway: 192.168.1.1 |
| PC3 | 192.168.1.13 /24 | Gateway: 192.168.1.1 |
| PC4 | 192.168.1.14 /24 | Gateway: 192.168.1.1 |

**What I configured:**
- Hostname, encrypted passwords and banner on SW1
- SVI VLAN 1 management address (192.168.1.2) and default gateway
- SSH only: domain name, RSA key (1024 bits), local user, VTY lines set to SSH only

**Commands (on SW1):**

```
enable
configure terminal
hostname SW1
enable secret class123
service password-encryption
banner motd # Authorised access only #
interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1.1
ip domain-name office.local
username admin secret admin123
crypto key generate rsa
! When prompted, choose 1024 bits
line vty 0 4
 login local
 transport input ssh
exit
end
copy running-config startup-config
```

**Tests:**
- [x] PC-to-PC ping tested in Packet Tracer
- [ ] From PC1, ping the switch: `ping 192.168.1.2`
- [ ] SSH login from PC1: `ssh -l admin 192.168.1.2` (troubleshooting IP conflict, see below)
- [ ] On SW1 run `show ip interface brief`, `show running-config` and `show ip ssh`
- [ ] Negative test: try Telnet — it must fail, because VTY is SSH only

**Screenshots to capture:**
- Full topology with labels visible
- Successful PC-to-PC ping
- Successful SSH login from a PC
- Output of `show ip interface brief` and `show ip ssh`

**What I learned:**
- [Write 2-3 lines in your own words after you build it]

**Files:** `01-small-office-lan/small-office-lan.pkt`

**Done when:** I can rebuild this network from a blank Packet Tracer file in under 30 minutes without looking at the commands.

---

*Source: Networking Portfolio Roadmap PDF, Project 1 (pp. 3–4) — 1 switch, 4 PCs, 192.168.1.0/24, switch management + SSH. VLANs and router-on-a-stick are Project 3 in this sequence, not Project 1. This README replaces the earlier VLAN-heavy draft (1 router, 2 switches, 6 PCs, VLANs 10/20/30, DHCP/DNS) that was pasted into the repo on 9 Dec 2026.*


**Troubleshooting:**
- SSH first gave `Invalid Command` because I typed `ssh -1` with number one instead of `ssh -l` with lowercase L.
- PCs were first given 192.168.1.2 to 192.168.1.5, which conflicts with SW1 at 192.168.1.2. Correct plan is PCs 192.168.1.11 to 192.168.1.14, gateway 192.168.1.1, switch 192.168.1.2.
- Telnet to 192.168.1.2 is blocked (connection closed), which confirms VTY is SSH only.
- `show ip ssh` confirms SSH is enabled, and Vlan1 192.168.1.2 is up/up.
