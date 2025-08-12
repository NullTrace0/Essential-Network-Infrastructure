# Module 3: Inter-VLAN Routing

## Topics Covered

Inter-VLAN Routing is the process of forwarding network traffic between different VLANs (Virtual Local Area Networks). Since VLANs logically segment a LAN into distinct broadcast domains, devices in separate VLANs cannot communicate directly at Layer 2. To enable communication between VLANs, routing at Layer 3 is required.

In this module, we explored three main types of Inter-VLAN routing:

- **Legacy Inter-VLAN Routing:** Using multiple physical router interfaces, each connected to a VLAN.
- **Router-on-a-Stick:** A single router interface configured with subinterfaces, each tagged for a VLAN via 802.1Q encapsulation.
- **Layer 3 Switch with Switched Virtual Interfaces (SVIs):** Using a multilayer switch to route internally between VLANs.

Additionally, we touched on the differences between Layer 2 and Layer 3 switches, and troubleshooting techniques for Inter-VLAN routing issues.



## Key Concepts

### What is a Gateway?

A gateway is the IP address on a router or Layer 3 device that acts as an access point or exit for devices in a VLAN to communicate outside their own network segment. Each PC in a VLAN uses the gateway IP as its default route to reach other VLANs or external networks.

### Why Can PCs in Different VLANs Ping Each Other?

Under normal circumstances, devices in different VLANs are isolated at Layer 2 and cannot communicate directly. However, when Inter-VLAN routing is configured—either via a router or Layer 3 switch—the router forwards traffic between VLANs, allowing PCs to ping each other across VLAN boundaries.



## Labs Performed

### Lab 1: Legacy Inter-VLAN Routing

**Goal:** Understand routing between VLANs using physical router interfaces.

**Outcome:** Successfully routed between VLAN 10 and VLAN 20 via separate router interfaces.  
*Note:* Initial ping failures resolved after ARP and routing tables updated.



### Lab 2: Router-on-a-Stick

**Goal:** Configure Inter-VLAN routing using a single router interface with subinterfaces and 802.1Q encapsulation.

**Outcome:** Successfully routed between VLANs over a trunk link.  
*Note:* Packet Tracer does not support `switchport trunk encapsulation dot1q` command, but trunking worked as expected.



### Lab 3: Layer 3 Switch Using SVIs

**Goal:** Configure Layer 3 switch with SVIs for Inter-VLAN routing without an external router.

**Outcome:** Achieved Inter-VLAN communication directly on the switch using SVIs and enabled IP routing.



### Lab 4: Switch Layer 2 vs Layer 3

**Goal:** Compare the behavior of Layer 2 vs Layer 3 switches regarding VLAN and routing capabilities.

**Outcome:**  
- Layer 2 switch handled VLANs but could not route between them.  
- Layer 3 switch successfully routed between VLANs using SVIs.



### Lab 5: Troubleshoot Inter-VLAN Routing

**Goal:** Practice diagnosing and fixing common issues in Inter-VLAN routing setups using diagnostic commands.

**Outcome:** Applied troubleshooting methodology to verify VLANs, trunk links, router subinterfaces, and connectivity.



## File Structure

- `/pt-files`: packet trace labs with observations.
- `/img`: Screenshots and lab images.
- `/commands.txt`: Common CLI commands used across labs.
- `README-pt.md`, `README-fr.md`: Localized documentation.


## Notes

This module is part of a personal documentation project designed to reinforce knowledge, track learning progress, and provide professional reference material. Labs are documented transparently, including challenges faced and solutions found during practical Packet Tracer exercises.

— *NullTrace*  

