<p align="center">
  <img src="icon.png" alt="Cognita" width="96" height="96">
</p>

<h1 align="center">Cognita</h1>

<p align="center">
  A remote <a href="https://modelcontextprotocol.io">MCP</a> server with 54 read-only, keyless tools that AI agents use to research a website, domain or IP: web security, DNS, TLS, email, OSINT and threat intel.
</p>

<p align="center">
  <a href="https://cognita.fmelo.net">Live demo</a> ·
  <a href="https://fmelo.net">fmelo.net</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=net.fmelo/cognita">MCP Registry</a> ·
  <code>https://cognita.fmelo.net/mcp</code>
</p>

---

## What it is

Cognita gives an AI assistant the reconnaissance toolkit a security analyst would reach for, so you can investigate a domain, IP or certificate in plain language without leaving your chat.

- **Remote and hosted** — nothing to install or run locally.
- **No API key, no sign-in** — connect and use it.
- **Read-only** — the tools look things up; none of them changes anything on your side.
- **54 tools** — from a single DNS lookup to a one-shot `investigate` that combines several checks.

## Connect

The endpoint is `https://cognita.fmelo.net/mcp` (streamable HTTP, no authentication).

**Claude Code**

```bash
claude mcp add --transport http cognita https://cognita.fmelo.net/mcp
```

**Claude (web / desktop)** — add a custom connector and paste the URL above.

**Cursor** — `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "cognita": { "url": "https://cognita.fmelo.net/mcp" }
  }
}
```

**VS Code** — `.vscode/mcp.json`

```json
{
  "servers": {
    "cognita": { "type": "http", "url": "https://cognita.fmelo.net/mcp" }
  }
}
```

**Any other MCP client** that supports remote (streamable HTTP) servers: point it at the URL.

Client configuration formats change between versions; if one of the snippets above does not work, check your client's documentation for adding a remote MCP server.

## Try it

Once connected, ask your assistant things like:

- *"Investigate example.com and summarise the security posture."*
- *"Check SPF, DKIM and DMARC for example.com. Could someone spoof this domain?"*
- *"Is the TLS certificate on example.com healthy? When does it expire?"*
- *"Is 45.83.66.10 on any blocklist, and what network does it belong to?"*
- *"Where does http://example.com redirect, and is its mail protected by DANE?"*
- *"Is CVE-2024-3094 in CISA's KEV catalog? What's its EPSS score?"*
- *"Find look-alike domains for example.com."*

## Tools

| Area | Tools |
|---|---|
| **One-shot** | `investigate`, `host_exposure`, `scan_site` |
| **DNS** | `dns_lookup`, `dns_propagation`, `reverse_dns`, `passive_dns`, `caa_dnssec`, `mx_lookup`, `zone_transfer_check` |
| **TLS and certificates** | `tls_certificate`, `tls_posture`, `cert_transparency`, `ct_org_search`, `cert_revocation`, `hsts_preload_check` |
| **Email security** | `email_posture`, `dane_tlsa`, `spf_check`, `spf_expand`, `dkim_lookup`, `dmarc_check`, `spoofability`, `email_header_analyzer` |
| **IP and domain reputation** | `ip_reputation`, `ip_reputation_aggregate`, `ip_blocklist_check`, `blacklist_check`, `dshield_ip_check`, `feodo_c2_check`, `sslbl_check`, `tor_exit_check`, `tranco_rank` |
| **Network** | `asn_geoip`, `asn_prefixes`, `asn_relations`, `rpki_validation`, `geo_route` |
| **Registration and contacts** | `rdap`, `abuse_contact`, `disclosure_contacts`, `security_txt` |
| **Vulnerability intelligence** | `cve_lookup`, `cve_triage`, `kev_check`, `epss_score` |
| **Web and history** | `redirect_chain`, `robots_sitemap`, `wayback_snapshot`, `wayback_urls`, `urlscan_lookup` |
| **Related assets and abuse** | `related_domains`, `subdomain_takeover_check`, `typosquat_scan` |

Your client lists each tool with its description and parameters when it connects.

## Notes on use

Most tools query public data sources (DNS, certificate logs, public blocklists, vulnerability feeds). A few, such as `scan_site`, `redirect_chain`, `zone_transfer_check` and `typosquat_scan`, make requests towards the target you name. Private, reserved and documentation addresses are refused, and malformed host names are rejected before any lookup. Use Cognita only on domains, hosts and networks you own or are authorised to assess.

## Data sources

Cognita queries public data sources and services, including:

- **DNS resolvers and RDAP:** DNS-over-HTTPS services from [Google](https://developers.google.com/speed/public-dns), [Cloudflare](https://www.cloudflare.com/application-services/products/dns/), [DNS.SB](https://dns.sb) and [NextDNS](https://nextdns.io); RDAP registries via [rdap.org](https://rdap.org)
- **Certificate Transparency logs:** [crt.sh](https://crt.sh) and [Cert Spotter](https://sslmate.com/certspotter/)
- **Network, geolocation and passive DNS:** [RIPEstat](https://stat.ripe.net), [MaxMind GeoLite2](https://www.maxmind.com) with [KeyCDN](https://tools.keycdn.com/geo) as fallback, and [mnemonic](https://www.mnemonic.io)
- **Vulnerability data:** [NVD](https://nvd.nist.gov), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) and [FIRST EPSS](https://www.first.org/epss/)
- **Threat intelligence:** [abuse.ch Feodo Tracker](https://feodotracker.abuse.ch) and [SSL Blacklist](https://sslbl.abuse.ch), [SANS ISC DShield](https://isc.sans.edu), [Shodan](https://www.shodan.io) and the [Tor Project](https://www.torproject.org) exit list
- **Scanner and attacker reputation:** [IPsum](https://github.com/stamparm/ipsum), [blocklist.de](https://www.blocklist.de), [CINS Army](https://cinsscore.com), [Emerging Threats](https://rules.emergingthreats.net), the [SANS ISC](https://isc.sans.edu) research-scanner list and the published crawler ranges of Google, Bing and OpenAI
- **Blocklists:** [Spamhaus](https://www.spamhaus.org) (DROP and ZEN), [FireHOL](https://iplists.firehol.org), [SpamCop](https://www.spamcop.net) and [Barracuda](https://www.barracudacentral.org)
- **Web and URL data:** [urlscan.io](https://urlscan.io), the [Wayback Machine](https://archive.org/web/), the [Tranco](https://tranco-list.eu) ranking and the [HSTS preload list](https://hstspreload.org)
- **Web security scans:** [Astur](https://astur.fmelo.net)
- **Maps and routing:** [OpenStreetMap](https://www.openstreetmap.org) tiles and route data, drawn with [Leaflet](https://leafletjs.com)
- **Language model:** the chat agent runs on a model served through [Ollama](https://ollama.com)

Maps © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.

This product includes GeoLite2 data created by MaxMind, available from https://www.maxmind.com.

This product uses data from the NVD API but is not endorsed or certified by the NVD.

All trademarks and data belong to their respective owners. Cognita is not affiliated with or endorsed by any of the services listed.

## Listing

Listed in the Claude directory as a connector and as a [plugin](cognita-plugin) with three skills (`audit-domain`, `email-check`, `ip-triage`), and published in the official MCP Registry as `net.fmelo/cognita`.

## About this repository

Cognita is a hosted service; its source code is not published. This repository contains documentation only.

## Contact

Built by [Fernando Melo](https://fmelo.net) · [fmelo.net](https://fmelo.net)

Security contact: see [`security.txt`](https://cognita.fmelo.net/.well-known/security.txt).

## Credits

The brain symbol in the Cognita logo is the [Lucide](https://lucide.dev) "brain" icon, used under the ISC licence. Copyright (c) Lucide Contributors. The full notice is on the [credits page](https://cognita.fmelo.net/credits).

Map labels use the DejaVu Sans font under the Bitstream Vera and Arev font licences.

Cognita is a project by Fernando Melo.
