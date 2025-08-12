# Lab 5: Troubleshoot Inter-VLAN Routing

## Purpose

This lab uses the Router-on-a-Stick topology from **Lab 2** to practice troubleshooting common issues in Inter-VLAN routing setups.

Since the topology is reused, ping tests between PCs and gateways were already verified in Lab 2.

The main focus here is using troubleshooting commands to identify and fix misconfigurations.


## Step-by-Step Procedure

### 1. Verify VLAN Configuration on Switch

do show vlan brief - Ensure VLANs 10 and 20 exist.

Check that switch ports connected to PCs are assigned to correct VLANs.

2. Check Trunk Link Status Between Router and Switch

show interfaces trunk -  Confirm trunk is active and confirm VLANs 10 and 20 are allowed on the trunk.

3. Inspect Router Subinterfaces

Note: The command show run interface g0/0.10 may not be supported in Packet Tracer. Instead, use:

show running-config | section interface g0/0

or
s
how ip interface brief - Verify subinterfaces have correct IP addresses and encapsulation (encapsulation dot1q 10, encapsulation dot1q 20) and Confirm interfaces are administratively up.

4. Troubleshooting Tips

-If pings fail (from Lab 2 or real tests), check VLAN assignments and trunk configurations.
-Verify PC IP settings and default gateways.
-Use the above commands to pinpoint configuration mistakes.

## Notes

This lab is focused on using diagnostic commands and methodology rather than new configuration.
