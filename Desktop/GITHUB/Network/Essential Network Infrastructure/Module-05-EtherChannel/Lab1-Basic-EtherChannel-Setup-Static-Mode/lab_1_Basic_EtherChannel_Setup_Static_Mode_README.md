# Lab 1 – Static EtherChannel

## Goal
Set up a basic static EtherChannel (mode "on") between two switches using two FastEthernet links. Understand how static bundling works and identify potential misconfigurations.

##  Setup
- 2 switches: SW0 and SW1
- Interfaces used: Fa0/1 and Fa0/4 on both
- No negotiation protocols (LACP or PAgP)

## What worked
We configured both switches with `channel-group 1 mode on` and confirmed the EtherChannel bundle was successfully formed.

`show etherchannel summary` showed:
Po1(SU) - Fa0/1(P) Fa0/4(P)

- `SU` = Layer 2, up
- `P` = participating in bundle

## What didn’t work
We tested a mismatched configuration with:

- SW0: `mode on`
- SW1: `mode active` (LACP)

Result:
- SW1 reported `Po1(D)` (Down)
- Protocol shown as `LACP`
- Interfaces appeared as `I` (Individual), not in a bundle

Although Packet Tracer showed green links, the EtherChannel wasn't formed. This mismatch would cause serious issues in a real environment.

## Observations
- Packet Tracer may visually show "up" links even when EtherChannel is not working.
- Always match the `channel-group` mode and ensure interface settings (speed, duplex, VLAN) are identical.
- `show etherchannel summary` is essential for real-time troubleshooting.

