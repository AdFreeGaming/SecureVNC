# Security Policy

## Supported Versions

Static Code Analysis test was performed on the 12th Dec 2026 using https://www.aikido.dev/.

| Product | Version | Supported          |
| --------------------- | ------- | ------------------ |
| SecureVNC Share Proxy | 1.7.2   | :white_check_mark: |
| SecureVNC             | 1.7.1   | :white_check_mark: |

## Reporting a Vulnerability

To report a vulnerability, raise an issued with this project. 

As this product is not recommended to be directly exposed to the internet,
issues are reviewed once a month and can be remediated in the following month.

Reminder SecureVNC should only be exposed behind to the internet behind services
like Cloudflare, Microsoft's enterprise application proxy, or require the use of
a company VPN to gain access to SecureVNC services. 

SecureVNCs is only secure by name, in a world where Microsoft, Google, Government and banks 
are being hacked everyday it is up to organizations to ensure services and applications
governed by that organization are secured appropriately. SecureVNC addresses fundamental
limitations of the community source version of TightVNC, focusing on password hardening, 
session encryption and removal of java for web access. Features added to provide a gateway 
(SecureVNC share proxy) to further protect hosts, allowing them to prevent all inbound 
connections while secure threat levels are acceptable in the organisation. If a threat 
level exceeds the organisation risk threshold for safe access to hosts running SecureVNC.
Simply shutdown the "SecureVNC Share Proxy" until threat levels return to an acceptable
level.
