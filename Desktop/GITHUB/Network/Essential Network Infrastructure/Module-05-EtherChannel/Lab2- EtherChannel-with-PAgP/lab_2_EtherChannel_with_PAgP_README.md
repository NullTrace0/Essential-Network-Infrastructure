# Lab 2 – Dynamic EtherChannel with PAgP

## Goal
Establish a dynamic EtherChannel between two switches using Cisco’s proprietary Port Aggregation Protocol (PAgP). Test different combinations of negotiation modes and observe bundle formation behavior.

## Setup
- 2 switches (SW0 and SW1)
- Interfaces: Fa0/1 and Fa0/2 on both
- VLAN 10 on all EtherChannel interfaces
- PAgP mode: `desirable` used on both ends

## What worked
We configured both switches with `channel-group 1 mode desirable`, which actively initiates PAgP negotiation. The EtherChannel bundle formed successfully.

##  What wasn’t tested
Although configuration was completed, some expected verifications were skipped (e.g., load balancing, STP behavior). These can be explored in a future lab iteration.

## What didn’t work
Attempted to use `show pagp neighbor` to view negotiation details, but Packet Tracer does not support this command. This limitation is important when diagnosing dynamic EtherChannels in the simulator.

## Mode Compatibility Table

| SW0 Mode   | SW1 Mode   | Result         |
|------------|------------|----------------|
| desirable  | desirable  | ✅ Channel forms |
| desirable  | auto       | ✅ Channel forms |
| auto       | auto       | ❌ No channel    |
| on         | desirable  | ❌ No channel    |

PAgP requires at least one side to be in `desirable` mode to actively form a channel. `auto + auto` will never initiate negotiation.

## Observations
- Packet Tracer forms the EtherChannel correctly with valid PAgP modes.
- `show pagp neighbor` is **not implemented** in PT, limiting visibility into negotiation details.
- Even though this lab had minimal issues, understanding the mode compatibility matrix is key for real deployments.


