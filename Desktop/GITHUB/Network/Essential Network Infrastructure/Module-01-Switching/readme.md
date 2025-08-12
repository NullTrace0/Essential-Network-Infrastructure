# Module 1 – Switching Concepts

This module explores the fundamental concepts of switching in computer networks. It also includes lab experiments that were attempted and documented with real observations, including what worked, what didn’t, and why.

---

## Topics Covered

### Frame Forwarding

A switch forwards frames based on their destination MAC address. It reads the frame header and uses its MAC table to decide which port to use.

### MAC Address Table

Also called the CAM table, this internal table keeps track of which MAC address is reachable through which port. It's how the switch "learns" the network layout over time.

### Forwarding Methods

#### Store-and-Forward Switching

This method reads the entire frame before forwarding. It checks for CRC errors, which makes it more reliable, but slightly slower.

#### Cut-Through Switching

Cut-through starts forwarding the frame as soon as the destination MAC address is read. It's faster but may forward corrupted frames since error-checking is skipped.

### Switching Domains

#### Collision Domains

Each port on a switch is its own collision domain, which helps eliminate traffic collisions. In contrast, all devices connected to a hub share a single collision domain.

#### Broadcast Domains

Broadcast messages (e.g., ARP requests) are sent to all devices in the same broadcast domain. Switches forward these unless VLANs are used to segment the network.

#### Reducing Network Congestion

Switches help reduce congestion by forwarding traffic only where it needs to go, instead of flooding the entire network (like hubs).

---

## Labs Performed

### Lab 2 – Broadcast Traffic and Domains

**Goal:** Observe how a switch handles broadcast traffic, using ARP as an example.

**Setup:**  
- 2 PCs connected to a single switch  
- IPs set manually  
- Simulation Mode in Packet Tracer used as an alternative to Wireshark

**What worked:**  
- Successfully visualized the ARP Request and ARP Reply using Simulation Mode  
- Confirmed that the switch floods the ARP request initially  
- Verified that the ARP reply was unicast after MAC learning

**What didn’t work:**  
- Could not use Wireshark on Packet Tracer PCs (not supported)  
	- Simulation Mode was used instead and provided enough visibility

---

### Lab 3 – Store-and-Forward vs Cut-Through Switching

**Goal:** Understand the difference in behavior between store-and-forward and cut-through switching

**Setup:**  
- PC1 → Switch1 → Switch2 → PC2  
- Simulation Mode and timed pings used to observe behavior

**What worked:**  
- Simulated store-and-forward switching using Packet Tracer's default behavior  


**What didn’t work:**  
- Observed forwarding delay using larger pings (`-l 1000`) (Packet Tracer doesn't accept the command)
- Could not change switch mode to cut-through (not supported in Packet Tracer)  
- Could not simulate CRC/frame errors (Packet Tracer resets events when a cable is unplugged)  

**Outcome:**  
The concept was understood and partially demonstrated through simulation.  
Lab was still useful as a comparative exploration, even with limitations.

---

### Lab 4 – Collision Domains: Hubs vs Switches

**Goal:** Compare hub and switch behavior with simultaneous communication, and visualize collision domains

**Setup:**  
- PC1 and PC2 connected to a hub (version A)  
- Same setup repeated using a switch (version B)  
- Simulation Mode used to monitor traffic

**What worked:**  
- Confirmed that the hub forwarded all traffic to all ports  
- Verified that the switch only flooded the first ping, then used MAC table for unicast  
- Demonstrated that switch separates collision domains per port

**What didn’t work:**  
- Packet Tracer doesn't explicitly show collisions, but the traffic pattern still clearly demonstrates domain behavior

**Clarification:**  
Even though the receiving PC wasn’t configured in one case, the switch still flooded the frame (as expected), so the first ping alone was enough to demonstrate the concept.

**Status:** This lab effectively demonstrated the concept.

---

## Files and Structure

- `/lab`: Detailed step-by-step labs with observations
- `/img`: Screnshoots
- `/commands.txt`: Common switch-related CLI commands 
- `README-pt.md`, `README-fr.md`: Localized versions 

---

## Notes

This module is part of a larger personal documentation project intended to reinforce knowledge, track learning, and serve as professional reference material. All labs are documented with transparency — including challenges and limitations encountered during execution in Packet Tracer. - NullTrace

