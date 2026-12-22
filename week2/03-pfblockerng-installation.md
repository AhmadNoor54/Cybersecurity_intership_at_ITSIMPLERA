# 03 — pfBlockerNG Installation and Configuration

## Objective
Install and configure pfBlockerNG on pfSense to provide IP-based filtering, GeoIP country blocking, and DNS-based website blocking.

## Installation Steps

1. Opened the pfSense WebGUI.
2. Navigated to **System → Package Manager → Available Packages**.
3. Searched for `pfBlockerNG`.
4. Selected the standard pfBlockerNG package.
5. Completed the package installation.
6. Verified the installation under **System → Package Manager → Installed Packages**.

## Configuration Overview

After installation, the pfBlockerNG menu became available under **Firewall**.

The package was used to configure:

- MaxMind GeoIP database integration.
- Country-based IP blocking.
- DNSBL website and domain blocking.
- DNSBL update and database validation.
- Security event monitoring through Reports → Alerts.

## Result
pfBlockerNG was successfully installed and verified. The package was ready for GeoIP and DNSBL security configuration.

## Evidence

![pfBlockerNG Installation](screenshots/07-pfblockerng-package-installation.png)

