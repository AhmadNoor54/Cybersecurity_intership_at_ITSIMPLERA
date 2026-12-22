# 02 — Network Interface Configuration

## Objective
Configure the pfSense WAN and LAN interfaces and establish network connectivity between the firewall and Windows 11 client.

## Network Architecture

| Component | Configuration |
|---|---|
| WAN Network | `WAN_NET` |
| WAN Interface | `em0` |
| WAN IP | DHCP (`10.0.3.3/24`) |
| LAN Network | `PF_LAN` |
| LAN Interface | `em1` |
| LAN IP | `10.0.2.254/24` |
| DHCP Range | `10.0.2.100–10.0.2.200` |
| Windows 11 IP | `10.0.2.100` |
| Default Gateway | `10.0.2.254` |
| DNS Server | `10.0.2.254` |

## Configuration Steps

1. Configured Adapter 1 of pfSense to use the `WAN_NET` NAT Network.
2. Configured Adapter 2 to use the `PF_LAN` Internal Network.
3. Assigned `em0` as WAN and `em1` as LAN.
4. Configured the LAN address as `10.0.2.254/24`.
5. Enabled the LAN DHCP server with the range `10.0.2.100–10.0.2.200`.
6. Connected the Windows 11 virtual machine to `PF_LAN`.
7. Verified that Windows 11 received its network configuration automatically.

## Connectivity Validation

The following tests were successful from Windows 11:

- Ping to the pfSense LAN gateway (`10.0.2.254`).
- Ping to the external IP address (`1.1.1.1`).
- Ping to the domain `google.com`.

These tests confirmed LAN connectivity, external network connectivity, and DNS resolution.

## Result
The WAN and LAN interfaces were configured successfully. The Windows 11 client obtained an IP address through DHCP and communicated through the pfSense firewall.

## Evidence

![VirtualBox Network](screenshots/03-virtualbox-network.png)
![DHCP Configuration](screenshots/04-dhcp-configuration.png)
![Windows IP Configuration](screenshots/05-windows-ip-configuration.png)
![Connectivity Tests](screenshots/06-connectivity-tests.png)

