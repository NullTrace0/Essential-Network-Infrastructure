# Lab 3: Inter-VLAN Routing using Layer 3 Switch with SVIs

## Goal

Demonstrate Inter-VLAN Routing using a Layer 3 switch by creating Switched Virtual Interfaces (SVIs) — eliminating the need for an external router. This is a modern and efficient method for VLAN routing within enterprise networks.

## Setup

- One Layer 3 switch (e.g., "Multilayer Switch" in Packet Tracer)
- Two end devices: PC0 and PC1
- VLANs: 10 and 20
- Interfaces `f0/1` and `f0/2` assigned to the respective VLANs

## Labs Performed

### Lab: Routing Between VLANs Using SVIs on a Layer 3 Switch

**Goal:**  
Enable inter-VLAN routing using a Layer 3 switch without a router, leveraging SVIs for VLAN gateway functionality.

**Setup:**
- VLANs created and ports assigned
- SVIs configured with IP addresses
- `ip routing` enabled on the switch
- PCs configured with appropriate IPs and gateways

**What worked:**
- Inter-VLAN communication worked immediately once SVIs were up
- Gateway IPs responded correctly
- No need for router or trunking

**What didn’t work:**  
- No issues observed during testing

## Notes

> Layer 3 switches support routing capabilities internally through SVIs.  
> SVIs must be in VLANs that have at least one **active port** assigned and in use — otherwise, the SVI interface will stay **"line protocol down"**.


## Summary

This lab demonstrates how SVIs simplify Inter-VLAN routing by eliminating the need for external routing hardware. It's a high-performance solution used in enterprise core/distribution layers.


