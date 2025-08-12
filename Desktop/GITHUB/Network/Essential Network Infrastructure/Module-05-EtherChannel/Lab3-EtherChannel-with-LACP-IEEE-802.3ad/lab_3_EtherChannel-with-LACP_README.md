# Lab 3 – Dynamic EtherChannel with LACP (IEEE 802.3ad)

## Goal
Set up a dynamic Layer 2 EtherChannel between two switches using **LACP (Link Aggregation Control Protocol)**. Understand how negotiation works, test mode compatibility, and explore common warnings such as Native VLAN mismatches.

## Setup
- 2 switches (SW0 and SW1)
- Interfaces used: Fa0/1 and Fa0/2
- VLAN 10 assigned to access ports
- LACP mode: `active` on both sides

## What worked
We configured both ends with `channel-group 1 mode active`, which caused LACP to successfully negotiate and form the EtherChannel. The bundle appeared as `Po1(SU)` in `show etherchannel summary`.

## What didn’t work
The command `show pagp neighbor` was tested (out of curiosity), but—as expected—LACP doesn’t support it (used in PAgP only). No other unexpected issues occurred.

## Observations

### Native VLAN mismatch warning
When interfaces had different native VLANs (e.g., one side using VLAN 10, the other defaulting to VLAN 1), we received this warning:

%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on FastEthernet0/3 (10), with NullTrace_Switch1 FastEthernet0/3 (1).

#### What does it mean?
- This indicates that the **native VLAN on trunk ports is different** across the link.
- Native VLAN is used for **untagged traffic**. If mismatched, switches may forward untagged frames to the wrong VLAN, causing misbehavior or even loops.

#### How to fix:
Make sure the native VLAN is identical on both ends of the EtherChannel:
```bash
interface port-channel 1
 switchport trunk native vlan 10

## Interpreting show etherchannel summary
This command is your main tool for confirming EtherChannel status.

Example output:

Group  Port-channel  Protocol    Ports
------+--------------+----------+------------------------
1      Po1(SU)         LACP      Fa0/1(P) Fa0/2(P)


SU: Port-channel is Layer 2 and Up

P: Interface is actively part of the channel

I: Interface is Individual (not part of bundle)

D: Down

### 🔁 LACP Mode Compatibility Table

| SW0 Mode | SW1 Mode | Channel Forms? |
|----------|----------|----------------|
| active   | active   | ✅ Yes         |
| active   | passive  | ✅ Yes         |
| passive  | passive  | ❌ No          |
| on       | active   | ❌ No          |

At least one side must be active for LACP to initiate and form a bundle. on is static and incompatible with negotiation.

## What wasn’t tested
We didn’t validate load balancing or test failure recovery. This lab focused on initial formation and verifying successful dynamic negotiation.

