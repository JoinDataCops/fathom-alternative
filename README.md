# DataCops vs Fathom: stack-with comparison (2026)

This README is the technical companion to the DataCops vs Fathom long-form post. It documents what each tool does, what each tool intentionally does not do, and how the two slot together when paid acquisition is part of the picture.

## What each tool actually is

### Fathom Analytics

- Privacy-pure web analytics. Cookieless, no banner needed for the analytics layer, EU servers.
- Single-founder operation since Dec 1, 2024 (Jack Ellis acquired, Paul Jarvis exited day-to-day, retained part-time for design).
- Roadmap (per acquisition post): incremental shipping, privacy-pure traffic counting.
- Pricing 2026: $15/mo for 100K pageviews up to $470/mo for 25M.
- Ecommerce/event tracking and API included on every tier.
- No CAPI. No Meta/Google Ads server-side integration. No IVT or bot scoring beyond basic exclusion lists.

### DataCops

First-party trust infrastructure with five products under one roof:

1. First-Party Analytics: CNAME on customer's own subdomain (`datacops.yourdomain.com`), ad-blocker immune (uBlock, Brave Shields, Pi-hole), survives iOS Safari ITP and Consent Mode v2, recovers 15 to 25% of lost session data.
2. Conversion API: server-side delivery to Meta, Google Ads, TikTok, LinkedIn with deduplication and EMQ optimization. Unlimited CAPI events on all paid tiers.
3. SignUp Cops: signup fraud detection at the form (IP intelligence, browser fingerprinting, email validation).
4. Fraud Traffic Validation: 350+ continuous monitoring points filtering bots, datacenter IPs, VPNs, proxies, Tor before they hit analytics or CAPI.
5. First-Party Consent Manager: TCF 2.2 certified CMP, fraud-filtered consent signals.

## IP reputation database

- 361,873,948,495+ IPs and network ranges tracked
- 202B+ residential, mobile, carrier IPs
- 146.4B+ datacenter & cloud IPs
- 11.9B+ VPN endpoints
- 620M+ proxy & anonymizer IPs
- 160K+ fraud email domains
- 350+ continuous monitoring points

## Stack-with topology

```
Marketing pages -> Fathom script (privacy-pure dashboard)
Marketing + funnel pages -> DataCops CNAME (first-party event spine)
  |
  +-> Filter (IVT, datacenter, VPN, proxy, Tor)
  +-> Consent state (TCF 2.2)
  +-> Server-side CAPI dispatch:
       - Meta CAPI
       - Google Ads CAPI
       - TikTok Events API
       - LinkedIn Insight CAPI
```

Fathom keeps the marketing-page dashboard. DataCops handles the events that need to talk to ad networks, get filtered for IVT, and propagate consent state correctly across the June 15, 2026 Google Signals cutover.

## Pricing reference

### Fathom Analytics

$15/mo (100K pv) up to $470/mo (25M pv). Ecommerce/events/API on every tier.

### DataCops

- Basic: free, 2,000 sessions, unlimited bot detection, 500 signup verifications, 25 HubSpot leads, free CMP
- Growth: $7.99/mo, 5,000 sessions, unlimited Meta + Google CAPI
- Business: $49/mo, 50,000 sessions, full CRM sync
- Organization: $299/mo, 300,000 sessions
- Enterprise: Talk to Sales (single-tenant runtime, dedicated IP reputation DB, custom DPA, EU/US residency, HubSpot integration, migration engineer, 99.9% uptime SLA)

Overages: $2 per 1,000 sessions, $0.16 per 100 HubSpot leads, $0.019 per 500 signup verifications. Billed annually per website.

## Compliance posture (DataCops, verbatim)

'We do not gate features behind certifications we do not hold yet.'

Active: GDPR, CCPA, custom DPA on Enterprise, EU/US residency, first-party consent (TCF 2.2).

In progress: SOC 2 Type II, Google Consent Mode v2.

Planned: DSAR API + downstream deletion (Meta, Google), SSO and SAML, ISO 27001.

## 2026 environment (cited)

- $63B in ad spend wasted on invalid traffic (MediaPost / DoubleVerify, Jan 2026)
- 8.51% of all paid ad traffic invalid (Fraudlogix 2026)
- Bots = 37% of all web traffic (Imperva via TrafficGuard 2026)
- 31% global cookie acceptance (Cookie-Script benchmarks 2026)
- Server-side adoption: 89% in financial services, 78% in e-commerce by 2026 (Bounteous)
- Standard detection catches less than 40% of advanced bot traffic (ClickFortify 2026)
- Plausible test: 18x more pageviews under server-side vs client-side (bomb.ca 2026)
- June 15, 2026: Google Signals loses authority over ad data; Consent Mode `ad_storage` becomes sole gate (PPC Land)
- July 21, 2025: 90% overnight Google Ads conversion drop documented from Consent Mode V2 misconfiguration (PPC Land)

## Decision tree

- Cleanest privacy-pure traffic dashboard, no banner, no cookies: Fathom.
- Same posture, cheaper or self-hosted: Plausible.
- Smallest possible footprint, tiny site: Simple Analytics or Umami.
- Funnels, session recordings, product analytics depth: PostHog.
- Keep Fathom and add server-side CAPI + IVT filtering + TCF 2.2 consent + first-party event spine on a CNAME: DataCops.

## References

- Fathom acquisition announcement (Dec 2024): https://usefathom.com/blog/acquired
- Fathom pricing: https://usefathom.com/pricing
- Pretty Insights Fathom Review 2026: https://prettyinsights.com/fathom-analytics-review/
- PostHog vs Fathom: https://posthog.com/blog/posthog-vs-fathom
- MediaPost / DoubleVerify on $63B IVT 2026
- Fraudlogix Ad Fraud Statistics 2026: https://www.fraudlogix.com/stats/ad-fraud-statistics-2026
- TrafficGuard Click Fraud Report 2026 (Imperva data)
- PPC Land on Consent Mode V2 enforcement and the June 15 2026 cutover
- Bounteous Server-Side Analytics 2026: https://www.bounteous.com/insights/2026/03/02/server-side-analytics-2026-and-beyond/

---

Research by [DataCops](https://www.joindatacops.com) · First-party tracking, consent infrastructure & fraud prevention.
