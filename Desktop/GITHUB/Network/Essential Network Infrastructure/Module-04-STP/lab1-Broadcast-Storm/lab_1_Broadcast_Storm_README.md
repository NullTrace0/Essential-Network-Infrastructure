# Lab 1 – Broadcast Storm Without STP

## Objective

This lab demonstrates the importance of the Spanning Tree Protocol (STP) by simulating a Layer 2 broadcast storm caused by a switching loop. STP is disabled to allow the loop to form, showing how the network behaves when loop protection is not present.

## Key Concepts

- Layer 2 switching loops  
- Broadcast storm behavior  
- Importance of STP in loop prevention  
- Simulation of real-world failure scenarios

## Topology

- 3x Switches (Cisco 2960)  
- 1x PC connected to SW3  
- The switches are interconnected to form a physical loop

## Configuration

By default, STP is enabled on Cisco switches — so we must disable it manually to simulate the broadcast storm.

Run the following command on each switch:
Switch(config)# no spanning-tree vlan 1

Note: Never disable STP in production environments. This is for simulation purposes only.

## Testing the Storm

On PC1, open the Command Prompt and execute:

ping 255.255.255.0

When trying to ping PC1 directly, the simulation returned a "buffer full" error, which indicates a traffic overload due to the loop.

Using the broadcast address (255.255.255.0) is an effective way to simulate flooding traffic that will trigger the storm.

## Observations in Simulation Panel

- Enable Simulation Mode  
- Filter for STP and ICMP  
- Start the ping and observe:  
  - Excessive BPDU exchanges  
  - Looping frames across switches  
  - High LED activity  
  - Packet duplication or congestion

In some cases, the simulation will slow down or freeze temporarily — a typical result of buffer overrun due to the broadcast loop.

## Additional Suggestions


## Notes

- STP protects against exactly this type of problem — loops in Layer 2 topologies.  
- This lab helps visualize what happens before STP converges or when it is misconfigured.  
- In Packet Tracer, the “buffer full” error is a useful indicator of loop-induced congestion.




