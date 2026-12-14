# Freki public threat reports

Threat intelligence reports on current vulnerabilities and incidents, written
for SOC analysts, detection engineers and the executives they brief. Each
report is built with [Report Builder](https://github.com/hmoodie-gif/report-builder)
and [Freki](https://github.com/torin-cyber-group/freki-public), and every point
in it can be traced to its source.

## Reports

| Report | What it covers |
|---|---|
| [CVE-2026-142748 (NemesIIS)](cve-2026-142748/README.md) | Pre-authentication remote code execution in ASP.NET on .NET Framework, exploited at scale ([executive summary](cve-2026-142748/executive-summary.md)) |
| [CVE-2026-145705 (iis2bleed)](cve-2026-145705/README.md) | http.sys memory disclosure over HTTP/2 and HTTP/3 that can leak the ASP.NET machine key ([executive summary](cve-2026-145705/executive-summary.md)) |
| [CVE-2026-105519](cve-2026-105519/README.md) | IIS access-restriction bypass, out-of-band fix ([executive summary](cve-2026-105519/executive-summary.md)) |
| [AGD Family Dispute Resolution Register incident](agd-fdr-register-incident/README.md) | Unauthorised access to the Attorney-General's Department's FDR Register, and how it was reported |
| [TeamPCP and the GitHub breach](teampcp-2026/README.md) | The 2026 developer supply chain campaign that poisoned Trivy, Checkmarx, LiteLLM, TanStack and Nx Console and reached GitHub's internal repositories ([executive summary](teampcp-2026/executive-summary.md)) |
| [Woolworths Group cyber incidents](woolworths-cyber-incident-2026/README.md) | The December 2026 customer database breach, the second incident that took online services down, the data offered for sale, and what it means for Australian organisations ([executive summary](woolworths-cyber-incident-2026/executive-summary.md)) |
| [Threats to Australian healthcare providers in 2026](au-healthcare-threats-2026/README.md) | Phishing, business email compromise, ransomware and the December 2027 Dataleaks extortion campaign against Australian health and aged care providers, with hunts and indicators ([executive summary](au-healthcare-threats-2026/executive-summary.md)) |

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

### Report Builder

Every report is written in [Report Builder](https://github.com/hmoodie-gif/report-builder),
a free, open-source (Apache 2.0) workspace for writing threat intelligence
reports where every claim can be traced to its source. It runs inside Claude
(we use Claude Code) and saves each report as plain files in a folder.

Report Builder provides:

- **Evidence cards.** Each source is broken into cards: one point, the exact
  quote and where it sits in the source. When a card is added, the quote is
  checked word for word against the source's full text, and the card records
  whether it matched.
- **Drafts built from cards.** Each paragraph lists the cards it uses, so
  every claim links back to its evidence. A report can have several drafts;
  ours have a tactical version and an executive summary.
- **Recorded edits.** Every change to a paragraph is made as a single edit
  with a stated reason, and the draft is snapshotted before each one, so
  every revision can be traced and undone.

We use Report Builder as released, without changes.

### What Freki adds around it

Freki is the workflow we built on top of Report Builder to research, review
and publish these reports:

- **A review runbook.** Reports are re-checked on a schedule against vendor
  advisories, CISA's KEV feed (read directly) and new researcher and media
  reporting. New evidence goes in only as cards, and paragraphs change only
  through recorded edits. A source that can't be read is logged as not
  checked rather than filled in from memory or a search summary.
- **Reporting rules.** Conflicts between sources are set out side by side
  and never resolved by picking one. Every indicator is kept, and network
  indicators are defanged. Absence of reporting is not treated as absence of
  activity. Reports use Australian English.
- **An export script.** It turns a draft into the Markdown published here,
  adding the header, contents list, Sources list and evidence appendix.
- **An export check.** Before publication, it confirms that every contents
  link resolves, every cited card is in the evidence appendix, and no live
  IP address, domain or URL appears outside the Sources list.
- **Indicator extraction.** Atomic indicators are pulled from the exported
  report into a validated CSV and the Google SecOps hunting files described
  below.
- **Analyst approval.** Nothing is published until an analyst has reviewed
  it. Each report keeps a private review log of what was checked and
  changed.

### The steps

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
