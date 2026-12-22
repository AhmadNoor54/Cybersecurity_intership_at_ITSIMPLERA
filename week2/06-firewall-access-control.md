# 06 — Firewall Access Control and Administrator Security

## Objective
Verify administrator access to the pfSense WebGUI and review the firewall rules that protect management access.

## Administrator Access

1. Accessed the pfSense WebGUI through the LAN interface.
2. Logged in using the configured administrator account.
3. Confirmed that the pfSense dashboard loaded successfully.
4. Verified that the WebGUI was accessible through the LAN network.

## LAN Firewall Rules

Reviewed **Firewall → Rules → LAN**.

The default rules included:

- **Anti-Lockout Rule:** Allows access to the pfSense WebGUI from the LAN.
- **Default LAN Allow Rule:** Allows LAN clients to access permitted networks.

These rules provide the basic management access required for administering the firewall.

## Security Considerations

- Keep administrator credentials private.
- Use the WebGUI through the trusted LAN network.
- Avoid exposing the management interface directly to the public internet.
- Review firewall rules before making changes to avoid losing administrative access.

## Result
Administrator login and WebGUI access were verified. The default LAN anti-lockout and LAN access rules were reviewed.

## Evidence

`03-pfsense-security-dashboard.png`

