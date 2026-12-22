# 05 — DNSBL Website and Domain Blocking

## Objective
Configure pfBlockerNG DNSBL to block selected domains through DNS filtering using the Unbound DNS Resolver.

## DNSBL Configuration

1. Opened **Firewall → pfBlockerNG → DNSBL**.
2. Enabled DNSBL.
3. Selected **Unbound** as the DNSBL mode.
4. Configured the DNSBL IPv4 Virtual IP as `10.10.10.1`.
5. Set the DNSBL Web Server Interface to **Localhost**.
6. Configured the web server ports:
   - HTTP: `8081`
   - HTTPS: `8443`
7. Saved the configuration.

## Custom Domain List

1. Opened **Firewall → pfBlockerNG → DNSBL Groups**.
2. Edited the `ADs_Basic` group.
3. Expanded the Custom_List section.
4. Added the following domains:
   - `facebook.com`
   - `chat.com`
5. Enabled the custom domain entries and saved the settings.

## DNSBL Update

Performed a DNSBL update and verified:

- The custom domain list was downloaded.
- The DNSBL database was assembled successfully.
- The Unbound Resolver restarted successfully.
- DNSBL update status showed **PASSED**.
- Database Sanity Check showed **PASSED**.

## Domain Blocking Validation

From the Windows 11 client, used `nslookup` to test both domains.

| Domain | DNSBL Response |
|---|---|
| `facebook.com` | `10.10.10.1` |
| `chat.com` | `10.10.10.1` |

Both domains resolved to the DNSBL virtual IP instead of their normal public addresses.

## Result
DNSBL successfully blocked the configured domains at the DNS resolution level. Both test results were verified from the Windows 11 client.

## Evidence

![DNSBL Webserver Configuration](screenshots/11-dnsbl-webserver-configuration.png)
![DNSBL Custom Domain List](screenshots/12-dnsbl-custom-domain-list.png)
![DNSBL Update Validation](screenshots/13-dnsbl-update-validation.png)
![Facebook DNS Blocking](screenshots/14-facebook-dns-block-verification.png)
![DNSBL Security Alerts](screenshots/15-dnsbl-security-alerts.png)
