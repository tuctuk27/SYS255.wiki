This week's lab was to set up an environment, which involved configuring a **firewall** to allow for connections.

1. The first step on the firewall was to properly connect both the WAN network and the LAN network so they can communicate through the firewall
1. After that, we reassigned the network interfaces, with WAN at em0 and LAN at em1
1. Configuring the IP Addresses, the WAN upstream gateway was 10.0.17.2, and the WAN IP was 10.0.17.119
1. For the LAN interface, the IP was 10.0.5.2, and there was no upstream gateway, because the LAN is solely responsible for acting as the upstream gateway
1. On the Workstation, we connected it to the LAN network
1. Following that, we set the IP Address to 10.0.5.100, the Subnet Mask to 255.255.255.0, and the Default Gateway/DNS Server to 10.0.5.2
1. Going into our firewall now (10.0.5.2 online), we changed the password and configured the WAN interface