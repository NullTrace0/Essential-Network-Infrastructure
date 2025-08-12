# Lab 5 – Per-VLAN Spanning Tree (PVST+)

## Labs Performed

### Lab 5 – Different Root Bridges per VLAN using PVST+

**Goal:**  
Demonstrate that Spanning Tree Protocol runs independently per VLAN (PVST+), allowing each VLAN to have its own Root Bridge and topology.

**Setup:**  
- Topology with three switches (SW0, SW1, SW2) connected in a triangle  
- VLANs created: VLAN 10 and VLAN 20  
- SW1 configured as the Root Bridge for VLAN 10  
- SW2 configured as the Root Bridge for VLAN 20  
- Port Fa0/3 on SW0 set to access VLAN 10 to force STP activity  
- PCs connected to VLAN 10 and VLAN 20 with configured IPs to generate traffic  
- Trunk links configured between switches

**What worked:**  
- After VLAN creation and trunk configuration, `show spanning-tree vlan 10` and `vlan 20` displayed correct STP info across all switches  
- SW1 correctly elected as Root for VLAN 10  
- SW2 correctly elected as Root for VLAN 20  
- Ports showed different STP states per VLAN (e.g., Forwarding for VLAN 10, Blocking for VLAN 20)

**What didn’t work:**  
- Initially, `show spanning-tree vlan X` returned nothing even though VLANs were created and assigned to access ports  
- STP instances only became visible after:
  - Assigning an interface to the VLAN (e.g., `switchport access vlan 10`)
  - Generating traffic (ping) between PCs in the same VLAN
  - Configuring trunk ports between switches with the VLANs allowed

> This behavior reflects a Packet Tracer limitation: STP instances per VLAN only become active when the VLAN is in use — either by being assigned to active interfaces or by generating network traffic.


## Root Bridge per VLAN

| VLAN | Root Bridge Priority | Switch |
|------|----------------------|--------|
| 10   | 4096                 | SW1    |
| 20   | 4096                 | SW2    |


## Commands Used


vlan 10 // Create VLAN 10
vlan 20 // Create VLAN 20

interface fa0/3
switchport mode access
switchport access vlan 10 // Forces VLAN 10 to become active on SW0

interface range fa0/1 - 2
switchport mode trunk
switchport trunk allowed vlan 10,20 // Allows VLANs 10 and 20 between switches

spanning-tree vlan 10 priority 4096 // Set SW1 as Root Bridge for VLAN 10
spanning-tree vlan 20 priority 4096 // Set SW2 as Root Bridge for VLAN 20
