### Lab 2 – DHCPv4 with Layer 2 Switch

**Goal:**  
Demonstrate DHCPv4 operation in a flat network where end devices are connected to a Layer 2 switch and the DHCP server is configured on a Cisco router.

**Setup:**  
- 1 Cisco Router (`NullTrace_Router0`)
- 1 Cisco Layer 2 Switch (`NullTrace_Switch0`)
- 1 PC
- Connections:
  - PC0 ↔ Switch (Fa0/1)
  - Switch (Gig0/1) ↔ Router (Gig0/0/1)
- All connections use straight-through cables.
- `Gig0/0/1` interface on the router is configured with IP `192.168.10.1/24`.

**What worked:**  
- DHCP server configured correctly on the router using the pool `SWITCH_LAN`.
- PCs successfully received IP addresses automatically via DHCP.
- Verification commands (`show ip dhcp binding`, `ipconfig`) worked as expected.
- Connectivity tested using `ping` between PCs and the router.

**What didn’t work:**  
- No issues were encountered during this lab.