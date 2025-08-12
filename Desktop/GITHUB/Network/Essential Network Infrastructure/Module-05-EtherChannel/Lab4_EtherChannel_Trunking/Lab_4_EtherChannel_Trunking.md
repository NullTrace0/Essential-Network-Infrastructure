# Lab 4 – EtherChannel + Trunking

## Goal
Configure an EtherChannel between two switches using trunk mode. Enable VLAN 10 to carry traffic across the link, validate trunk behavior, and understand the role of `port-channel` configuration in a multi-VLAN environment.

## Setup
- 2 switches (SW0 and SW1)
- Interfaces used: Fa0/1 and Fa0/2 (EtherChannel)
- PC0 connected to SW0 (Fa0/3), PC1 connected to SW1 (Fa0/3)
- VLAN 10 used for both PCs
- Native VLAN set to 99

##  What worked
- EtherChannel successfully formed with `channel-group 1 mode on`.
- Trunking configured on both physical and logical interfaces.
- VLAN 10 traffic passed through the Port-Channel after correcting access port mode.
- `show etherchannel summary` and `show interfaces trunk` confirmed expected behavior.

## Troubleshooting Moment!
At first, PC-to-PC ping failed. All EtherChannel and trunking configs seemed fine.

### Root Cause:
The interfaces connecting PCs (Fa0/3 on both switches) were **not configured as access ports**, so VLAN 10 was not applied correctly.

### Fix:

interface fa0/3
 switchport mode access
 switchport access vlan 10

Once corrected, ping between PCs worked immediately. Lesson learned: even outside the Port-Channel, access ports must be explicitly configured.

## Observations

### What is port-channel 1?
When an EtherChannel is created, the switch generates a logical interface called port-channel <number>.
It does not inherit settings from physical interfaces. You must configure it directly with the correct trunk parameters.

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10
 switchport trunk native vlan 99

## Common issues to watch for:
- Forgetting to configure the port-channel interface
- Native VLAN mismatch (triggers CDP warning)
- Access ports not properly assigned to VLANs
