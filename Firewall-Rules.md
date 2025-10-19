# Kubernetes
Refer to [Cluster Onboarding](https://github.com/espresso-software/homelab-cluster-setup/wiki/Cluster-Onboarding#firewall-rules) for the neccessary firewall rules

# Proxies
|Usage|Ports|Protocol|Source|Destination|
|---|---|---|---|---|
|Inbound requests|80,443|TCP|*Homelab*|*Proxies*|

# Hypervisors
|Usage|Ports|Protocol|Source|Destination|
|---|---|---|---|---|
|Proxmox UI|8006|TCP|*Internal*|*Hypervisors*|
|SSH|22|TCP|*Internal*|*Hypervisors*|

# Bastions
|Usage|Ports|Protocol|Source|Destination|
|---|---|---|---|---|
|SSH|22|TCP|*Internal*|*Bastions*|
|SSH|22|TCP|*Bastions*|*Homelab*|