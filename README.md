# ccna-labs-
# CCNA Labs

Hands-on labs from my CCNA 200-301 journey — built in Cisco Packet Tracer, 1 hour a day.

## Project 1 — Small-office network

**Problem:** Design a small office LAN for Sales, HR and Guest users, with separate VLANs, DHCP, DNS and internet access.

**Topology:** 1 router, 2 switches, 6 PCs, 1 server, 1 wireless access point.

**IP plan — fill in yours:**
| VLAN | Network | Gateway | Purpose |
|---|---|---|---|
| 10 Sales | 192.168.10.0/24 | 192.168.10.1 | Sales PCs |
| 20 HR | 192.168.20.0/24 | 192.168.20.1 | HR PCs |
| 30 Guest | 192.168.30.0/24 | 192.168.30.1 | Guest Wi-Fi |

**What I configured:**
- VLANs and trunk links between switches
- DHCP pools and DNS on the server
- Default gateway and router-on-a-stick / subinterfaces
- WPA2 on the access point

**Tests:**
- PC in Sales can ping its gateway and the server — Pass / Fail
- PC in Guest cannot ping HR — Pass / Fail
- `tracert` from Sales PC to server shows the expected hops

**What I learned:**
- [Write 2-3 lines in your own words after you build it]

**Files:** `01-small-office-network/small-office.pkt`
