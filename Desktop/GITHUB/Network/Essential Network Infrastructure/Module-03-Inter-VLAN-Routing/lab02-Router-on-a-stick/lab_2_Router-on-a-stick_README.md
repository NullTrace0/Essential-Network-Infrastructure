# Lab 2: Inter-VLAN Routing via Router-on-a-Stick (RoaS)

## Goal

Demonstrate Inter-VLAN Routing using a single physical router interface configured with 802.1Q subinterfaces — known as the Router-on-a-Stick model. This method is scalable and widely used in real-world environments.

## Setup

- One Layer 2 switch
- One router (using interface g0/1 only)
- Two end devices: PC0 and PC1
- VLANs: 10 and 20
- A trunk link between switch and router


## Labs Performed

### Lab: Router-on-a-Stick (RoaS)

**Goal:**  
Enable communication between VLANs using a single physical interface on the router with multiple 802.1Q subinterfaces.

**Setup:**
- VLAN 10 and 20 created on the switch  
- Ports assigned to access VLANs  
- Trunk configured on switch port connected to router  
- Subinterfaces created on the router for each VLAN  
- PCs configured with matching gateways

**What worked:**
- Successful pings between PC0 and PC1 across VLANs  
- Trunk correctly carried both VLANs to router  
- Subinterfaces responded properly as gateways

**What didn’t work:**
- Initial ping failed (expected ARP learning)

## Notes

> The command `switchport trunk encapsulation dot1q` is **not supported** in Cisco Packet Tracer.  
> This command is used in real switches that support multiple trunking protocols (e.g., ISL and 802.1Q) to **explicitly define the trunking encapsulation**.  
> However, in Packet Tracer, the switch **defaults to 802.1Q**, and simply using `switchport mode trunk` is sufficient.


## Summary

This lab highlights a more scalable and modern Inter-VLAN routing approach using only one physical link and router subinterfaces. It's a common model in production environments and excellent practice for VLAN trunking and logical routing.