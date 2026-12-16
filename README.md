# threat-feed

A daily digest of vulnerabilities newly added to CISA's
[Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog),
ranked by [EPSS](https://www.first.org/epss/) exploit-probability score.

A GitHub Action runs `digest.py` every morning. When CISA has added
entries since the last run, it writes a digest to `digests/YYYY/` and
updates the table below. Days with nothing new produce no commit.

## Latest

<!-- latest:start -->
**2026-12-16**: 22 new, full digest in [`digests/2026/2026-12-16.md`](digests/2026/2026-12-16.md)

| CVE | Vendor / product | EPSS |
|---|---|---|
| CVE-2025-29927 | Vercel Next.js | 99.2% (p100) |
| CVE-2025-4123 | Grafana Grafana | 97.4% (p100) |
| CVE-2022-0342 | Zyxel Multiple Firewalls | 94.9% (p100) |
| CVE-2026-145705 | Microsoft Windows | 76.9% (p100) |
| CVE-2023-45648 | Apache Tomcat | 5.9% (p94) |
| CVE-2025-4388 | Liferay Portal and DXP | 3.9% (p91) |
| CVE-2026-142383 | Fortinet FortiWeb | 2.5% (p85) |
| CVE-2024-38474 | Apache HTTP Server | 2.5% (p85) |
| CVE-2024-37152 | Argo Project Argo CD | 2.3% (p85) |
| CVE-2025-54249 | Adobe Experience Manager | 2.2% (p84) |
<!-- latest:end -->

## How it works

- **Source:** CISA KEV JSON feed: vendor, product, required action, remediation due date, ransomware use
- **Enrichment:** FIRST EPSS API: probability of exploitation in the next 30 days, plus percentile
- **State:** `state/seen.json` tracks CVE IDs already reported, so each entry appears once
- **No dependencies:** Python standard library only

Run it locally:

```sh
python3 digest.py
```
