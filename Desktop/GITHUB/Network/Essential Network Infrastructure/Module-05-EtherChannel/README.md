# Module 05 – EtherChannel

## Topics Covered

### Introduction to EtherChannel
EtherChannel is a link aggregation technology that allows multiple physical Ethernet links to be combined into one logical link. This technique increases bandwidth and provides redundancy between switches, improving overall network reliability and efficiency. EtherChannel is commonly used in enterprise campus environments to prevent bottlenecks and single points of failure.

### Static vs. Dynamic EtherChannel
There are two main categories of EtherChannel:

  - **Static EtherChannel:** Configured manually using `mode on`. It does not use negotiation protocols and requires careful configuration to avoid mismatches.
  - **Dynamic EtherChannel:** Uses negotiation protocols to automate bundle formation:
  - **PAgP (Port Aggregation Protocol):** Cisco proprietary protocol that negotiates link bundling.
  - **LACP (Link Aggregation Control Protocol):** Industry standard protocol defined in IEEE 802.3ad.

### LACP and PAgP Modes
Understanding compatibility between negotiation modes is crucial:

   - **LACP:** Requires at least one side set to `active`.
   - **PAgP:** Requires at least one side set to `desirable`.

Using `auto + auto` (PAgP) or `passive + passive` (LACP) results in no channel being formed.

### Trunking with EtherChannel
EtherChannel can carry multiple VLANs across bundled links by using **trunk mode**. In trunking scenarios, the port-channel interface must be configured explicitly, including allowed VLANs and native VLAN settings. Trunking enables consistent VLAN communication across switches while maintaining the benefits of EtherChannel.

### Common Troubleshooting Issues
- Mismatched EtherChannel mode (e.g., one side on, other side active)
- Native VLAN mismatches between trunk ports
- Forgetting to configure the logical `port-channel` interface
- Misconfigured access/trunk modes on edge ports (e.g., to end devices)

## Labs Included

| Lab # | Title | Key Concepts |
|------|-------|---------------|
| **Lab 1** | Static EtherChannel | Manual configuration, no negotiation |
| **Lab 2** | PAgP-based EtherChannel | Cisco protocol, mode compatibility |
| **Lab 3** | LACP-based EtherChannel | IEEE standard, dynamic negotiation |
| **Lab 4** | EtherChannel + Trunking | VLAN trunking, native VLAN setup, Port-Channel interface configuration |

Each lab includes a practical setup using Packet Tracer, troubleshooting examples, and key takeaways.

## Learning Outcomes

By the end of this module, the learner will be able to:

- Understand and configure different EtherChannel modes
- Analyze and resolve common misconfigurations
- Configure trunking over EtherChannel
- Use Cisco CLI tools like `show etherchannel summary`, `show interfaces trunk`, and `show spanning-tree` for verification


## Tools and Environment

- Cisco Packet Tracer (Simulation)
- Cisco IOS Commands
- CLI-based switch and VLAN configurations
- PC-to-PC connectivity tests (e.g., `ping`)

## Notes

This module is part of a larger personal documentation project intended to reinforce knowledge, track learning, and serve as professional reference material. All labs are documented with transparency — including challenges and limitations encountered during execution in Packet Tracer. - NullTrace 
