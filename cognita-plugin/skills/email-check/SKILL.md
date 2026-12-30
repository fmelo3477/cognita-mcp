---
name: email-check
description: Use when the user asks about SPF, DKIM, DMARC, email spoofing or mail deliverability.
---

1. Run spf_check, spf_expand, dmarc_check, spoofability, mx_lookup and blacklist_check.
2. Run dkim_lookup only with a known selector. Ask for it if needed.
3. If the user pastes raw headers, run email_header_analyzer.
4. A result with an "error" field is unknown, not clean.
5. Answer first whether mail can be spoofed, then give the DNS records to change.
