# threat-feed

A daily digest of vulnerabilities newly added to CISA's
[Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog),
ranked by [EPSS](https://www.first.org/epss/) exploit-probability score.

A GitHub Action runs `digest.py` every morning. When CISA has added
entries since the last run, it writes a digest to `digests/YYYY/` and
updates the table below. Days with nothing new produce no commit.

## Latest

<!-- latest:start -->
**2026-12-04**: 4 new, full digest in [`digests/2026/2026-12-04.md`](digests/2026/2026-12-04.md)

| CVE | Vendor / product | EPSS |
|---|---|---|
| CVE-2026-87887 | Acronis Acronis Backup | 1.8% (p80) |
| CVE-2026-139934 | Microsoft Azure API Management (APIM) | 1.5% (p75) |
| CVE-2026-80325 | Ping Identity PingIDM | 0.7% (p54) |
| CVE-2026-80326 | Ping Identity PingIDM | 0.6% (p50) |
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
