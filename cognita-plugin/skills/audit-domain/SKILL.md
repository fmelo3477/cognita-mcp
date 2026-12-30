---
name: audit-domain
description: Use when the user asks for a security check or audit of a website or domain.
---

1. Confirm the domain. Ask whether the user owns it or may test it before running zone_transfer_check or scan_site.
2. Run scan_site, tls_posture, email_posture, spoofability and caa_dnssec.
3. Run cert_transparency and subdomain_takeover_check if the user wants subdomains covered.
4. A result with an "error" field is unknown, not clean. Say which checks failed.
5. Report findings by severity, each with the evidence and one fix.
