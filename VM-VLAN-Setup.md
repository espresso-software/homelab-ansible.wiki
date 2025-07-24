1. Proxmox server should have a VLAN aware bridge
2. VM should use the VM aware bridge with a tag for each VLAN needed
    > **Example**
    > - VM host main network is VLAN 1
    > - VM performs SSH into hosts on VLAN 2