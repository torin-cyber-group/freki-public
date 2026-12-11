# Freki public threat reports

Threat intelligence reports on current vulnerabilities and incidents, written
for SOC analysts, detection engineers and the executives they brief. Each
report is built with [Report Builder](https://github.com/hmoodie-gif/report-builder)
and [Freki](https://github.com/torin-cyber-group/freki-public), and every point
in it can be traced to its source.

## Reports

| Report | What it covers |
|---|---|
| [CVE-2026-142748 (NemesIIS)](reports/cve-2026-142748/README.md) | Pre-authentication remote code execution in ASP.NET on .NET Framework, exploited at scale ([executive summary](reports/cve-2026-142748/executive-summary.md)) |
| [CVE-2026-145705 (iis2bleed)](reports/cve-2026-145705/README.md) | http.sys memory disclosure over HTTP/2 and HTTP/3 that can leak the ASP.NET machine key ([executive summary](reports/cve-2026-145705/executive-summary.md)) |
| [CVE-2026-105519](reports/cve-2026-105519/README.md) | IIS access-restriction bypass, out-of-band fix ([executive summary](reports/cve-2026-105519/executive-summary.md)) |
| [AGD Family Dispute Resolution Register incident](reports/agd-fdr-register-incident/README.md) | Unauthorised access to the Attorney-General's Department's FDR Register, and how it was reported |

## How to read a report

Each report folder holds:

- `README.md`: the tactical report, for SOC analysts and detection engineers.
- `executive-summary.md`: a short version for executives and board members, where there is one.
- `SecOps-hunting/`: Google SecOps hunting files, where the report has atomic indicators.

Every report follows the same layout:

- **Header.** Draft status, TLP marking, audience, and the UTC time the information is current to. Reports marked DRAFT may change as reporting develops.
- **Contents.** Links to every section, the Sources list and the evidence appendix.
- **Key judgements** first, with confidence levels, then the detail: exposure, exploitation, a timeline of who reported what and when, how to hunt, how to fix, what to do on a hit, conflicts in reporting and what we don't know.
- **Card numbers** such as F-09. Each one points to the evidence appendix at the end, which names the source and section behind that point. Points marked *analyst note* are the authors' own synthesis.
- **Conflicts in reporting** are recorded side by side, without picking a side.
- **Indicators are defanged** (`example[.]com`, `hxxps://`). Restore them only in a tool that needs the live value.

## How the reports are made

1. Sources (vendor advisories, researcher write-ups, government catalogues such as CISA's KEV, media reports) are read in full.
2. Each point becomes an evidence card in Report Builder: one point, the exact quote, and where it is in the source. Quotes are checked word for word against the source text.
3. The report is written section by section from the cards, and every paragraph and table row cites the cards it rests on.
4. A script exports the draft to Markdown with the contents list, the Sources list and the evidence appendix, then checks that every link resolves, every cited card is in the appendix and no live indicator appears outside the Sources list.
5. Indicators are extracted from the exported report into the SecOps hunting files.
6. Reports are reviewed on a schedule and republished when there is a material development: exploitation status, indicators, techniques, detections, affected versions, fixes or a new conflict in reporting. Each review updates the timeline and the "information current as of" time.

## Using the SecOps hunting files

`SecOps-hunting/<TABLE>.csv` holds the report's atomic indicators, refanged
(live values), with the header `indicator_type,indicator`. Import it into Google
SecOps as a data table: keep the table name the file gives it, and set both
columns to String. `<TABLE>.yaral` is a YARA-L 2.0 rule that matches events
against that table. Test it in the Rules Editor before you turn on alerting.
Data-table rules run on a schedule, not in real time.

The indicators are a point-in-time list from public reporting. Addresses
rotate, and some belong to shared infrastructure, so use them to search and
alert, and read each report's indicator notes before blocking anything.
