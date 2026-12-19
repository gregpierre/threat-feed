# threat-feed

A daily digest of vulnerabilities newly added to CISA's
[Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog),
ranked by [EPSS](https://www.first.org/epss/) exploit-probability score.

A GitHub Action runs `digest.py` every morning. When CISA has added
entries since the last run, it writes a digest to `digests/YYYY/` and
updates the table below. Days with nothing new produce no commit.

## Latest

<!-- latest:start -->
**2026-12-19**: 10 new, full digest in [`digests/2026/2026-12-19.md`](digests/2026/2026-12-19.md)

| CVE | Vendor / product | EPSS |
|---|---|---|
| CVE-2026-152079 | Acronis Acronis Backup | 3.5% (p90) |
| CVE-2026-146859 | Mitel MiCollab | 3.4% (p89) |
| CVE-2026-155112 | Mitel MiCollab | 3.2% (p89) |
| CVE-2026-146888 | Mitel MiCollab | 3.1% (p88) |
| CVE-2026-146868 | Mitel MiCollab and MiVoice | 2.1% (p83) |
| CVE-2026-146857 | Mitel MiCollab | 1.6% (p78) |
| CVE-2026-155111 | Mitel MiCollab | 1.6% (p78) |
| CVE-2026-146879 | Mitel MiCollab | 1.6% (p77) |
| CVE-2026-152070 | Acronis Acronis Backup | 0.8% (p58) |
| CVE-2026-155117 | Mitel MiCollab | 0.6% (p50) |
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
