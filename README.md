# threat-feed

A daily digest of vulnerabilities newly added to CISA's
[Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog),
ranked by [EPSS](https://www.first.org/epss/) exploit-probability score.

A GitHub Action runs `digest.py` every morning. When CISA has added
entries since the last run, it writes a digest to `digests/YYYY/` and
updates the table below. Days with nothing new produce no commit.

## Latest

<!-- latest:start -->
**2026-12-30**: 8 new, full digest in [`digests/2026/2026-12-30.md`](digests/2026/2026-12-30.md)

| CVE | Vendor / product | EPSS |
|---|---|---|
| CVE-2026-160619 | PaperCut MF | 1.5% (p76) |
| CVE-2026-149566 | Broadcom VMware vCenter | 1.3% (p71) |
| CVE-2026-107101 | Trellix Trellix HX Console | 0.8% (p59) |
| CVE-2026-107105 | Trellix Trellix HX Console | 0.8% (p58) |
| CVE-2026-94182 | PaperCut PaperCut NG/MF | 0.8% (p57) |
| CVE-2026-13403 | Trellix Trellix HX Console | 0.7% (p54) |
| CVE-2026-160618 | PaperCut NG/MF | 0.6% (p51) |
| CVE-2026-160616 | PaperCut PaperCut NG/MF | 0.5% (p47) |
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
