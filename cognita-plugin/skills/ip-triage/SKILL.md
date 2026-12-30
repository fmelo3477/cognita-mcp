---
name: ip-triage
description: Use when the user wants to know whether an IP address is suspicious or malicious.
---

1. Run ip_reputation_aggregate, asn_geoip, reverse_dns and abuse_contact.
2. Run host_exposure, then cve_triage, only if open services matter to the question.
3. A source that did not answer is unknown, not clean.
4. Give a verdict (clean, suspicious or malicious), the sources behind it and the next step.
