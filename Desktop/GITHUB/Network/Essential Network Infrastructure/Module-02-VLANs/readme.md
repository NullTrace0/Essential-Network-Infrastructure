# Module 2 – VLANs

## Topics Covered

### VLAN (Virtual Local Area Network)

A VLAN is a logical segmentation of a network, allowing devices across different physical locations to communicate as if they were on the same local network.

- **Security:** Isolates devices by broadcast domains. Communication between VLANs requires a Layer 3 device.
- **Traffic Management:** Reduces broadcast traffic.
- **Improved Administration:** Easier device grouping and policy enforcement.

### VLAN Types
- **Data VLANs:** Used for end-user devices (PCs, printers, etc.)
- **Voice VLANs:** Prioritizes VoIP traffic with Quality of Service (QoS)
- **Management VLANs:** Used for managing switches and other network devices

### VLAN Trunking
Trunks carry multiple VLANs over a single physical link between switches. Key concepts:

- **802.1Q Tagging:** Adds VLAN ID to Ethernet frames to maintain traffic separation
- **Native VLAN:** Frames without a tag are assumed to belong to this VLAN
- **Mismatch Issues:** Different native VLANs on each end of a trunk cause errors

### Collision Domains
- **Hub:** All devices share the same collision domain – causes frequent collisions
- **Switch:** Each port has its own collision domain – reduces collisions, improves performance

---

## Labs Performed

### Lab 1 – VLAN Configuration on Switches  
**Goal:**  
Create and assign VLANs on a single switch to isolate traffic between devices.

**Setup:**  
- VLANs 10 (PC0) and 20 (PC1) configured on Switch 0  
- Access ports assigned to each VLAN  

**What worked:**  
- Successfully created VLANs and assigned switch ports  
- Devices in the same VLAN could ping each other  

**What didn’t work:**  
- Devices in different VLANs could not communicate (expected behavior without routing)

**Key Takeaways:**  
- VLANs create separate broadcast domains  
- Inter-VLAN communication requires a router or Layer 3 switch  

---

### Lab 2 – VLAN Trunking and Native VLAN  
**Goal:**  
Enable communication between VLANs across two switches using trunking.

**Setup:**  
- Switch 0 and Switch 1 connected via trunk link  
- VLANs 10 and 20 created on both switches  
- Native VLAN set to 99  
- PCs in VLANs on different switches  

**What worked:**  
- Trunk links allowed VLANs to pass between switches  
- `show vlan brief` confirmed correct VLAN assignments  
- Native VLAN configured using `switchport trunk native vlan 99`

**What didn’t work:**  
- Ping between PCs failed initially due to trunk misconfiguration  
- Native VLAN mismatch triggered warning in console  

**Key Takeaways:**  
- Native VLANs must match on both trunk ends  
- VLAN 99 (native VLAN) does not appear in `show vlan brief`  
- Proper trunking is essential for cross-switch VLAN communication  

---

### Lab 3 – Hub vs. Switch Collision Domains  
**Goal:**  
Compare how a hub and a switch handle network traffic.

**Setup:**  
- Hub: Three PCs connected; simultaneous traffic generation  
- Switch: Same PC setup; each on its own port  

**What worked:**  
- Observed packet collisions on the hub  
- Switch handled traffic efficiently with no visible collisions  

**What didn’t work:**  
- Screenshots from Packet Tracer could not show collisions directly  
- Had to rely on observed behavior and text explanations  

**Key Takeaways:**  
- Hubs operate at Layer 1: one shared collision domain  
- Switches operate at Layer 2: each port has its own domain  
- Switches greatly reduce collision risk and improve throughput  

---

## File Structure

- `/pt-files`: Detailed step-by-step labs with observations  
- `/img`: Screenshots from Packet Tracer  
- `/commands.txt`: Common switch-related CLI commands  
- `README-pt.md`, `README-fr.md`: Localized versions  

---

## Notes

This module is part of a larger personal documentation project intended to reinforce knowledge, track learning, and serve as professional reference material.  
All labs are documented with transparency — including challenges and limitations encountered during execution in Packet Tracer.  
— **NullTrace**
