# Lab 4: Switch Layer 2 vs Switch Layer 3 – Inter-VLAN Routing Comparison

## Purpose

This lab explores the functional differences between **Layer 2** and **Layer 3** switches regarding **Inter-VLAN Routing**.

By creating identical VLAN configurations on both switch types, we test their behavior when handling traffic between devices in different VLANs — observing which devices allow communication and which require external routing assistance.


## Topology Overview

This lab uses two isolated topologies:

### 🔹 Layer 2 Switch

[PC0] ← f0/1
   |
[Switch L2] (e.g. 2960)
   |
[PC1] ← f0/2

### 🔸 Layer 3 Switch

[PC0] ← f0/1
   |
[Multilayer Switch]
   |
[PC1] ← f0/2

Both topologies:

- PC0: VLAN 10 – IP: `192.168.10.10`
- PC1: VLAN 20 – IP: `192.168.20.10`
- Subnet mask: `/24`

## Test Results

### Ping Tests – Layer 2 Switch

| Test                           | Result    |
|--------------------------------|-----------|
| PC0 to PC1                     |  Failed |
| PC0 to VLAN 10 Gateway (N/A)   |  Failed (no gateway) |

**Observation:**  
Layer 2 switches cannot perform Inter-VLAN Routing. No gateway configuration possible without an external router or trunk setup.

### Ping Tests – Layer 3 Switch

| Test                           | Result    |
|--------------------------------|-----------|
| PC0 to PC1                     |  Success  |
| PC0 to Gateway (192.168.10.1)  |  Success  |
| PC1 to Gateway (192.168.20.1)  | Success   |


## Analysis

| Feature                        | Layer 2 Switch | Layer 3 Switch |
|-------------------------------|----------------|----------------|
| VLAN support                  | Y              | Y              |
| SVI support                   | N              | Y              |
| IP Routing capability         | N              | Y              |
| Inter-VLAN communication      | N              | Y              |
| Suitable for Core routing     | N              | Y              |



## Notes
This lab is crucial for understanding why Layer 3 switches are used in enterprise networks: they allow routing and segmentation without relying on external routers.

Layer 2 switches are sufficient for access layers but limited in multi-VLAN environments.

All screenshots are included under /img for reference and validation.



