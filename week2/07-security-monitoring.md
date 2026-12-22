# 07 — Security Monitoring and Event Validation

## Objective
Monitor pfBlockerNG security events and verify that DNSBL blocking activity is recorded in the firewall reports.

## Monitoring Steps

1. Opened **Firewall → pfBlockerNG → Reports → Alerts**.
2. Reviewed the recorded DNSBL security events.
3. Located entries for `facebook.com` and `chat.com`.
4. Checked the source IP address and DNSBL list responsible for each event.

## Security Event Verification

The alerts report showed:

| Domain | Source IP | DNSBL List |
|---|---|---|
| `facebook.com` | `10.0.2.100` | `ADs_Basic_custom` |
| `chat.com` | `10.0.2.100` | `ADs_Basic_custom` |

The events were associated with the `DNSBL_ADs_Basic` group.

## Validation Results

- DNSBL returned the configured sinkhole IP for both test domains.
- Both domain-blocking events appeared in the Alerts report.
- The Windows 11 client was identified as the source.
- The DNSBL update and database sanity checks passed.

**GeoIP validation note:** The Netherlands GeoIP alias and WAN rules were verified, but a live GeoIP blocking event was not captured.

## Result
pfBlockerNG successfully recorded DNSBL blocking activity. The custom domain filtering configuration was validated through DNS lookup results and security alerts.

## Evidence

`15-dnsbl-security-alerts.png`

