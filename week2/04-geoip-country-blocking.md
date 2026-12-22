# 04 — GeoIP Country-Based Blocking

## Objective
Configure pfBlockerNG to identify and block IP addresses associated with a selected country using MaxMind GeoLite2 geolocation data.

## MaxMind Configuration

1. Created a MaxMind GeoLite account.
2. Generated a MaxMind license key.
3. Opened **Firewall → pfBlockerNG → IP → MaxMind GeoIP Configuration**.
4. Entered the required MaxMind account credentials.
5. Saved the configuration.
6. Ran the GeoIP database update to download and process country data.

**Security note:** MaxMind credentials are private and must not be included in screenshots or public documentation.

## Country Blocking Configuration

1. Opened the pfBlockerNG IPv4 country selection settings.
2. Selected the Netherlands country code (`NL`).
3. Set the List Action to **Deny Both**.
4. Enabled logging.
5. Saved the configuration and performed a Force Reload.

## Verification

- Confirmed that the `pfB_Europe_v4` alias was generated.
- Verified that its description included the selected country code `NL`.
- Checked the WAN firewall rules for the generated GeoIP blocking rules.

**Validation limitation:** The GeoIP alias and firewall rules were verified, but a live connection-blocking event from a Netherlands-based source has not yet been demonstrated.

## Result
Netherlands GeoIP blocking was configured with the Deny Both action and logging enabled. The generated alias and associated WAN rules were verified.

## Evidence

![MaxMind Configuration](screenshots/08-maxmind-geolocation-configuration.png)
![Netherlands GeoIP Blocking](screenshots/09-netherlands-geoip-blocking.png)
![GeoIP Alias Verification](screenshots/10-geoip-alias-verification.png)

