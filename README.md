# threat-feed

A daily digest of vulnerabilities newly added to CISA's
[Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog),
ranked by [EPSS](https://www.first.org/epss/) exploit-probability score.

A GitHub Action runs `digest.py` every morning. When CISA has added
entries since the last run, it writes a digest to `digests/YYYY/` and
updates the table below. Days with nothing new produce no commit.

## Latest

<!-- latest:start -->
**2026-12-10**: 6 new, full digest in [`digests/2026/2026-12-10.md`](digests/2026/2026-12-10.md)

| CVE | Vendor / product | EPSS |
|---|---|---|
| CVE-2026-142748 | Microsoft .NET Framework | 9.2% (p96) |
| CVE-2026-23871 | Meta Platforms WhatsApp | 0.5% (p43) |
| CVE-2026-52910 | Linux Kernel | 0.2% (p5) |
| CVE-2026-131530 | Cisco Secure Email Gateway | n/a |
| CVE-2026-144435 | F5 AI Guardrails and Red Team | n/a |
| CVE-2026-145717 | F5 BIG-IP APM | n/a |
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
