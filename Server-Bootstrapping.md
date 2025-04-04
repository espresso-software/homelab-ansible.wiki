# General instructions
1. Install Ubuntu LTS with bootstrap user
    
    a. If Raspberry Pi, determine IP from DHCP server then modify netplan config to use proper VLAN and IP
    
    b. Else, assign IP to proper VLAN for server
2. Run bootstrap playbook from ansible tower
3. Validate machine
4. Run postrap playbook from ansible tower