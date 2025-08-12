# Lab 2 - VLAN Trunking and Native VLAN Configuration

### Goal  
To configure VLAN trunking between switches and understand the concept and security implications of the native VLAN.

### Setup  
- Two or more switches connected via trunk links.  
- Configuration of trunk ports using 802.1Q encapsulation.  
- Changing the native VLAN from default VLAN 1 to VLAN 99.  
- Verification using `show vlan brief` and ping tests between PCs in different VLANs.

### What Worked  
- Trunk links were configured using the default 802.1Q encapsulation.  
- Native VLAN was changed successfully to VLAN 99.  
- Communication was established after correcting trunk misconfigurations.

### What Didn’t Work / Challenges  
- Initial ping tests from PC2 to PC0 and PC1 failed due to incorrect trunk configuration.  
- Native VLAN mismatch message appeared when switches had different native VLANs.

### Observations / Notes  
- The command `show vlan brief` does not list the native VLAN explicitly (e.g., VLAN 99), which can be confusing during verification.  
- Changing the native VLAN from VLAN 1 is recommended for security reasons, as VLAN 1 is the default and can be a security risk.  
- The native VLAN mismatch warning indicates inconsistent native VLANs on trunk ports between switches and must be resolved to avoid communication issues.  
- By default, 802.1Q encapsulation tags frames with VLAN IDs across trunk links to segregate traffic properly.

### Conclusion  
This lab emphasized the importance of correct trunk configuration and native VLAN settings to maintain secure and functional VLAN communications across switches.
