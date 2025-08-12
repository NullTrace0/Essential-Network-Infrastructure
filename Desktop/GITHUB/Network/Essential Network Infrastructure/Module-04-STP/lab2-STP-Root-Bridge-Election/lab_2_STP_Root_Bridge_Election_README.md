# Lab 2 – STP Root Bridge Election

## Labs Performed

### Lab 2 – Root Bridge Election

**Goal:**  
Understand and manipulate the Root Bridge election process in STP. Initially, observe the automatic election based on default priorities, and then manually configure a specific switch to become the Root Bridge.

**Setup:**  
- 3 Cisco 2960 switches (SW0, SW1, SW2) in a triangle topology  
- Default STP settings initially (priority 32768 on all switches)  
- All switches connected in a physical loop  
- VLAN 1 used (no additional VLAN configuration required)  
- No IP addressing needed – focus is on STP behavior

**What worked:**  
- STP performed an automatic election at the start.  
- SW1 was initially selected as the Root Bridge based on the lowest MAC address.  
- After configuring SW0 with a lower priority (4096), it successfully became the new Root Bridge.  
- STP convergence occurred correctly – only one link was blocked to prevent loops.  
- Verified port roles (Root Port, Designated Port, Blocking) using `show spanning-tree vlan 1`.

**What didn’t work:**  
- No major issues encountered in this simulation.  
- Minor delays in convergence were expected due to STP timers.  
- Depending on MAC address assignments in the Packet Tracer environment, Root Bridge election results may vary slightly at first.

