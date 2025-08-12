
# Lab 3 – STP Port Roles & States

## Labs Performed

### Lab 3 – Port Roles and States

**Goal:**  
Observe how STP assigns roles to ports (Root, Designated, Alternate) and how it transitions port states (Blocking, Listening, Learning, Forwarding) during convergence.

**Setup:**  
- 3 Cisco 2960 switches in triangle topology  
- SW0 configured as Root Bridge (priority 4096)  
- VLAN 1 used with default STP timers  
- STP roles and states verified with `show spanning-tree vlan 1`  
- No IP addressing – focus is strictly Layer 2/STP behavior

**What worked:**  
- SW0 became Root as expected after priority configuration  
- Port roles correctly assigned: SW1 and SW2 elected their Root Ports, and one redundant link was blocked  
- Port states visible: Forwarding for active paths, Blocking on the redundant one  
- Simulation mode helped visualize BPDU propagation and STP decision-making

**What didn’t work:**  
- STP state transitions (Listening/Learning) were too fast to catch in Simulation Mode  
- Root re-election did not occur when disconnecting/reconnecting links, as Root Bridge was manually set

---

## Port Role & State Summary (Real Output)

| Switch | Interface      | Port Role   | Port State | Description                              |
|--------|----------------|-------------|------------|------------------------------------------|
| SW0    | Fa0/1          | Designated  | Forwarding | Root switch – all ports in forwarding    |
| SW0    | Fa0/2          | Designated  | Forwarding |                                          |
| SW0    | Fa0/6          | Designated  | Forwarding |                                          |
| SW1    | Fa0/3          | Root        | Forwarding | Path to Root (SW0)                       |
| SW1    | Fa0/4          | Designated  | Forwarding | Connected to PC or end device            |
| SW2    | Fa0/13         | Root        | Forwarding | Path to Root (SW0)                       |
| SW2    | Fa0/8          | Designated  | Forwarding | Connected to PC or end device            |
| SW2    | Fa0/5          | Alternate   | Blocking   | Redundant path, blocked by STP           |

Note: Port state transitions like Listening and Learning may only be visible during active topology changes. Since SW0 was manually configured as the Root Bridge, re-elections did not occur, but STP recalculated paths properly and maintained a loop-free structure.

