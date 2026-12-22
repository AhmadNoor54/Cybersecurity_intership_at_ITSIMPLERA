# 01 — pfSense Firewall Deployment

## Objective
Deploy pfSense as a virtual firewall using Oracle VirtualBox to provide network security and traffic control for the home security lab.

## Lab Environment
- **Hypervisor:** Oracle VirtualBox
- **Firewall:** pfSense 26.10-BETA
- **WAN Network:** `WAN_NET`
- **LAN Network:** `PF_LAN`
- **LAN IP Address:** `10.0.2.254/24`
- **WAN Interface:** DHCP

## Deployment Steps

1. Created a new virtual machine in Oracle VirtualBox for pfSense.
2. Attached the pfSense installation image and completed the installation.
3. Configured two virtual network adapters:
   - Adapter 1 connected to the `WAN_NET` NAT Network.
   - Adapter 2 connected to the `PF_LAN` Internal Network.
4. Assigned the WAN and LAN interfaces in the pfSense console.
5. Configured the LAN interface with the static IP address `10.0.2.254/24`.
6. Confirmed that the pfSense firewall started successfully.

## Result
The pfSense virtual firewall was successfully deployed with separate WAN and LAN interfaces. It is ready for network configuration and security policy implementation.

## Evidence
![pfSense Interfaces](screenshots/01-pfsense-interfaces.png)
![pfSense Dashboard](screenshots/02-pfsense-dashboard.png)

**Screenshot:** `01-virtual-firewall-deployment.png`

