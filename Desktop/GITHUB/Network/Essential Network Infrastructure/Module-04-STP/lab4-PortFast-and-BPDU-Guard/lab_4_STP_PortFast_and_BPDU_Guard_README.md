# Lab 4 – STP PortFast & BPDU Guard

## Labs Performed

### Lab 4 – PortFast and BPDU Guard on Access Ports

**Goal:**  
Configure PortFast on edge ports to allow faster transition to forwarding state, and attempt to enable BPDU Guard to shut down the port if a BPDU is received.

**Setup:**  
- SW1 with a PC connected to port Fa0/4  
- PortFast configuration applied  
- Tests performed to observe BPDU Guard behavior in Packet Tracer

**What worked:**  
- PortFast allowed immediate transition to the forwarding state – verified with `show spanning-tree vlan 1`  
- Warning message was shown on PortFast activation (see below)  
- PC traffic flowed instantly without STP delay  

**What didn’t work:**  
- Command `spanning-tree bpduguard enable` **was not accepted** by the Packet Tracer CLI on the interface  
- Global command `spanning-tree bpduguard default` **also did not take effect** in this environment  
- No BPDU Guard behavior observed – ports did not shut down when connected to other switches  
- No err-disable status triggered despite BPDUs being received  
- These limitations are specific to Packet Tracer and do not reflect real Cisco switch behavior

**Note:**  
When running `spanning-tree portfast` on an interface, the following warning is expected:

%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION


This is an expected and important warning. PortFast should **only** be used on access ports connected to hosts (e.g., PCs, printers).

---

## Port Role & State Summary (Fa0/4 – SW1)

| Switch | Interface | Port Role | Port State | Description                     |
|--------|-----------|-----------|------------|---------------------------------|
| SW1    | Fa0/4     | Designated | Forwarding | Connected to PC; PortFast active |

---

## Commands Used

interface fa0/4
spanning-tree portfast // Enables PortFast to skip STP delay

BPDU Guard attempts (not supported in Packet Tracer):

interface fa0/4
spanning-tree bpduguard enable // Command not accepted in PT
spanning-tree bpduguard default // No effect in PT environment


In real hardware or emulators like Cisco VIRL, GNS3, or EVE-NG, these commands are fully functional and will shut down ports that receive BPDUs while in PortFast mode.






