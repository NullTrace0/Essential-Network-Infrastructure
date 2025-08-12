# Module 4: STP Concepts – Spanning Tree Protocol

## Topics Covered

### Purpose of STP

Spanning Tree Protocol (STP) is essential in Layer 2 networks to prevent loops that can cause broadcast storms and network instability. When redundant links exist between switches, STP selectively disables one or more to ensure a loop-free logical topology.

### The Spanning Tree Algorithm

- **Selecting a Root Bridge**: The switch with the lowest Bridge ID (BID) becomes the Root Bridge. The BID is composed of bridge priority and MAC address.
- **Blocking Redundant Paths**: STP disables links that could cause loops by placing ports into a blocking state.
- **Recalculation in Case of Link Failure**: If the network topology changes (e.g., a link fails), STP recalculates and converges to a new tree structure.

### STP Operations

1. **Elect the Root Bridge**: Lowest BID wins.
2. **Elect Root Ports**: Each non-root switch selects one port with the lowest cost path to the Root Bridge.
3. **Elect Designated Ports**: For each segment, the port with the lowest path cost to the Root becomes the Designated Port.
4. **Elect Alternate (Blocked) Ports**: Redundant paths are placed in a blocking state to prevent loops.

### Bridge ID (BID)

Each switch has a Bridge ID, composed of:
- **Bridge Priority** (default: 32768)
- **MAC Address**
- **Extended System ID** (adds VLAN info, resulting in values like 32769, 4097, etc.)

### Per-VLAN Spanning Tree (PVST+)

STP runs independently per VLAN. This allows each VLAN to have a different Root Bridge and forwarding path, which optimizes performance and load balancing in multi-VLAN environments.

### PortFast

PortFast immediately transitions a port to the forwarding state, skipping the usual STP listening/learning stages. It should be enabled only on access ports connected to end devices to reduce startup delays.

### BPDU Guard

BPDU Guard disables a PortFast-enabled interface if any BPDU is received, protecting against potential loops caused by accidental switch connections.

> **Note:** In Packet Tracer, BPDU Guard commands may not function as expected due to simulator limitations.

---

## Labs

This module includes five labs with complete CLI configuration, observations, and realistic troubleshooting based on the Packet Tracer simulator:

1. **Lab 1** – Basic STP in action (loop prevention)
2. **Lab 2** – Manual Root Bridge election
3. **Lab 3** – Analyzing port roles and states
4. **Lab 4** – PortFast and BPDU Guard testing
5. **Lab 5** – PVST+ with multiple Root Bridges per VLAN

---

## File Structure

/pt-files : Detailed step-by-step labs with observations
/img : Screenshots
/commands.txt : Common switch-related CLI commands
README-pt.md : Portuguese version
README-fr.md : French version (optional placeholder)

## Notes

This module is part of a larger personal documentation project intended to reinforce knowledge, track learning, and serve as professional reference material. All labs are documented with transparency — including challenges and limitations encountered during execution in Packet Tracer. – **NullTrace**