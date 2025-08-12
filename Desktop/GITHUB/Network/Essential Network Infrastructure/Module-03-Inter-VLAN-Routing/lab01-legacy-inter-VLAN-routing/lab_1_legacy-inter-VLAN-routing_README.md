# Lab 1: Legacy Inter-VLAN Routing (Classic - Single Switch)

## Goal

Demonstrate routing between VLANs using a router with two physical interfaces — one assigned to each VLAN — connected to a single Layer 2 switch. This lab reinforces the foundational concept of Inter-VLAN Routing without trunking.

## Setup

- One Layer 2 switch
- One router with two active interfaces (G0/1 and G0/2)
- Two end devices (PC0 and PC1)
- VLANs: 10 and 20



## VLAN and IP Configuration

| Device | Interface | IP Address       | VLAN   | Description                  |
|--------|-----------|------------------|--------|------------------------------|
| PC0    | f0        | 192.168.10.10    | VLAN 10| Host in VLAN 10              |
| PC1    | f0        | 192.168.20.10    | VLAN 20| Host in VLAN 20              |
| R1     | g0/1      | 192.168.10.1     | VLAN 10| Default gateway for VLAN 10  |
| R1     | g0/2      | 192.168.20.1     | VLAN 20| Default gateway for VLAN 20  |

## Labs Performed

### Lab: Legacy Inter-VLAN Routing with Physical Interfaces

**Goal:**  
Enable communication between devices in different VLANs using a router with two physical interfaces.

**Setup:**  
- VLAN 10 and 20 created on the switch  
- Access ports assigned to each VLAN  
- Router interfaces configured with appropriate IPs  
- Default gateways assigned to PCs  

**What worked:**  
- Devices in VLAN 10 and VLAN 20 successfully communicated through the router  
- Gateway addresses on each PC routed the traffic correctly  
- Interfaces were up and correctly assigned

**What didn’t work:**  
- The first ping from PC0 to PC1 timed out, but later pings succeeded. This is expected due to ARP resolution or MAC learning.
- PC1 initially had an incorrect gateway configured
- Router interfaces needed `no shutdown` (were down by default)


## Notes

This classic lab represents the original form of Inter-VLAN Routing, using one physical router interface per VLAN. It’s not scalable, but is ideal for learning.  
This experiment is part of a personal study project focused on documenting, validating and practicing networking concepts.

