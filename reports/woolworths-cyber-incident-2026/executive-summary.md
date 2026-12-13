# Woolworths Group cyber incidents, December 2026 – executive summary

**DRAFT** · **TLP:CLEAR** · Audience: executives and board members · Information current as of 02:30 UTC on 13 December 2026

This is a draft. It may change as reporting develops and after review.

Built with [Report Builder](https://github.com/hmoodie-gif/report-builder) and [Freki](https://github.com/torin-cyber-group/freki-public).

## Contents

- [Product control](#product-control)
- [Current assessment](#current-assessment)
- [Key judgements](#key-judgements)
- [Why it matters to the organisation](#why-it-matters-to-the-organisation)
- [Decisions required](#decisions-required)
- [Actions underway](#actions-underway)
- [Confidence and outstanding questions](#confidence-and-outstanding-questions)
- [Next update](#next-update)
- [Sources and detailed report](#sources-and-detailed-report)
- [Release check](#release-check)
- [Sources](#sources)

## Product control

<!-- table: wide -->
| Field | Entry |
|---|---|
| Product ID / version | TI-2026-002 / v1.0 |
| Product | Executive companion |
| Companion to | Full assessment (README.md), version 0.3 |
| Status | DRAFT: not for operational reliance until approved |
| Classification / TLP | TLP:CLEAR |
| Issued / information current as of | 13 December 2026 / 2026-12-13T02:30:00Z (review 2) |
| Author / reviewer / approval | Claude (drafting analyst) / reviewer not recorded / not approved |
| Audience / distribution | Executives and senior decision-makers / Not recorded |
| PIR / intelligence question / trigger | PIR-WOW-2026-001 · What is the verified nature, scope, progression and likely continuing impact of the December 2026 Woolworths Group cyber incidents, and what defensive measures should Australian organisations implement? |
| Next update / review trigger | On any material change listed in the outlook, or by 18 December 2026 if none (subject to PIR owner approval) |
| Reporting template | executive-companion 1.0 · csoc-ti-reporting 1.0 · revision 6854426be884 |

## Current assessment

Criminals accessed Woolworths Group's customer database, which holds about 14 million Australian member and customer records, and the company says data was stolen.

- **For sale:** a seller called KrimCo advertised the data on the Exploit forum from 7 December.
- **Second incident:** on 8 December Woolworths found potential unauthorised activity across additional systems and shut its online shopping and Everyday Rewards services in Australia and New Zealand, with knock-on effects on distribution and on Endeavour Group's shared systems.
- **Status on 13 December (unchanged since 12 December):** Everyday Rewards dollars and discounts can be used in store again, but online shopping and home delivery are still down, some stores have had supply gaps, and no restoration date has been given (F-73).
- **Regulators:** the Privacy Commissioner calls it one of the largest breaches ever to affect Australian consumers (F-72). CHOICE reports a former customer whose data Woolworths said in 2024 it had deleted, and who was notified as affected (F-71).
- **Unknowns:** no root cause, indicator or attribution is public.

Organisational applicability not yet confirmed.

## Key judgements

1. **Criminals got into Woolworths' customer database and, by the company's own account, took data.** (High confidence).
2. **The data for sale is probably real, but nobody independent has confirmed it.** (Moderate confidence).
3. **An unverified file list suggests more kinds of data were taken than Woolworths has said, including pet insurance and staff records.** (Low confidence).
4. **We do not yet know whether the second shutdown came from the same attackers; we think it probably did.** (Low confidence).
5. **Expect convincing scams using Woolworths' name for months.** (High confidence).
6. **The shutdown of systems hurt Woolworths and its partners more than the data loss so far.** (High confidence).
7. **We do not know who did it. A forum seller claims the data, which is not the same thing.** (Low confidence).

## Why it matters to the organisation

**Organisational applicability not yet confirmed.** Organisational applicability not yet confirmed. No internal asset, dependency, telemetry or control evidence was available. See the conditional applicability table.

## Decisions required

<!-- table: wide -->
| Decision | Decision owner | Required by | Consequence or trade-off |
|---|---|---|---|
| Approve the customer and staff scam-awareness notice | To be assigned (PIR owner) | Within 24 hours | Without it, customers meet breach-themed scams unwarned. |
| Commission a dependency check against Woolworths, Endeavour and the providers named in the listing | To be assigned | Within 72 hours | Direct exposure stays unknown. |
| Fund a 30-day hunt and a containment-decision exercise | To be assigned | Within 7 days | A comparable collection path could go unseen. |

## Actions underway

<!-- table: wide -->
| Action or decision | Owner | Verified status | Due or next check |
|---|---|---|---|
| Issue scam awareness to customers and staff | Communications; Customer care | Proposed | 0-24 hours |
| Brief the contact centre and fraud team on breach-themed social engineering | Customer care; Fraud | Proposed | 0-24 hours |
| Identify shared platforms, suppliers, service accounts or data feeds with Woolworths, Endeavour or providers named in the listing | Third-party risk; IT | Proposed | 24-72 hours |
| Confirm read-query audit logging on customer databases and data platforms | Data platform; SOC | Proposed | 24-72 hours |
| Patch CVE-2026-142748 where applicable | IT operations | Proposed | 24-72 hours |
| Run behavioural hunts C1 to C4 over the past 30 days | SOC | Proposed | 7-30 days |
| Enforce phishing-resistant MFA on privileged and integration accounts; rotate long-lived service credentials | Identity | Proposed | 7-30 days |
| Exercise the online-shutdown decision | Executive; Incident response | Proposed | 30-90 days |
| Review loyalty data minimisation and retention of former staff | Privacy; Data | Proposed | 30-90 days |

## Confidence and outstanding questions

| Judgement | Confidence | Why |
|---|---|---|
| Criminals got into Woolworths' customer database and, by the company's own account, took data. | High | Three company statements in four days, consistent in substance. |
| The data for sale is probably real, but nobody independent has confirmed it. | Moderate | Several consistent but individually weak signals; no verification by Woolworths or a regulator. |
| An unverified file list suggests more kinds of data were taken than Woolworths has said, including pet insurance and staff records. | Low | One unverified listing of unknown origin, partly matching one seller claim. Verification of the listing would raise confidence. |
| We do not yet know whether the second shutdown came from the same attackers; we think it probably did. | Low | Rests on timing and one outside opinion; Woolworths calls it a further incident. A root-cause statement would change it. |
| Expect convincing scams using Woolworths' name for months. | High | The data types, company warning and early customer reports agree. |
| The shutdown of systems hurt Woolworths and its partners more than the data loss so far. | High | Company, partner and media reporting agree on breadth. |
| We do not know who did it. A forum seller claims the data, which is not the same thing. | Low | Only a seller claim; no technical or official attribution. Official attribution would change it. |

**Limitations:** Public sources only, collected in one pass on 11 December 2026. Reddit not collected. The Guardian's internal documents not seen. The file listing is unverified and was analysed in aggregate only. No internal organisational evidence.

Reporting conflicts on 8 point(s); see the technical product.

## Next update

On any material change listed in the outlook, or by 18 December 2026 if none (subject to PIR owner approval)

## Sources and detailed report

**Detailed report:** the full assessment, with its evidence appendix, is in the [tactical version of this report](README.md). This summary's sources are listed under Sources below.

## Release check

- [ ] Judgements and confidence match the technical version.
- [ ] Organisational exposure and action status are validated.
- [ ] Decision ownership and handling approved.

**Review outcome:** Not yet reviewed · **Approval record:** publication approved by the analyst, 13 December 2026

## Sources

- **ABC News**, *Critical vulnerability in Microsoft framework, Australia's cyber intelligence agency says (live blog)*. https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302
- **ABC News**, *David Jones customer data breached in cyber attack, Woolworths shoppers confronted with empty shelves (live blog, 11 December 2026)*. https://www.abc.net.au/news/2026-12-11/cyber-attacks-woolworths-bunnings-latest/107487496
- **ABC News**, *Hackers advertising data of 10.3 million Woolworths customers on dark web*. https://www.abc.net.au/news/2026-12-07/woolworths-hack-customer-data-on-dark-web/107468870
- **ABC News**, *No timeframe for restoration of Woolworths online services: as it happened (live blog)*. https://www.abc.net.au/news/2026-12-09/woolworths-australia-post-data-breach-asx-markets-live-updates/107477420
- **ABC News**, *Woolworths shoppers hit by scam emails as experts call for stronger penalties*. https://www.abc.net.au/news/2026-12-10/woolworths-shoppers-get-scam-emails-after-cyber-attack/107473208
- **ABC News**, *Woolworths to refund online orders as company scrambles to respond to hack*. https://www.abc.net.au/news/2026-12-09/woolworths-outage-continues-online-orders-refunded-after-hack/107477406
- **BleepingComputer**, *Woolworths shuts down website, online shopping after new breach*. https://www.bleepingcomputer.com/news/security/woolworths-shuts-down-website-online-shopping-after-new-breach/
- **CHOICE**, *Woolworths promised to delete Gail’s data. Now hackers have it (8 December 2026)*. https://www.choice.com.au/data-protection-and-privacy/data-collection-and-use/who-has-your-data/articles/woolworths-promised-to-delete-gails-data-now-hackers-have-it
- **Capital Brief**, *Russian hacker claims responsibility for Woolworths data breach*. https://www.capitalbrief.com/briefing/russian-hacker-claims-responsibility-for-woolworths-data-breach-6eafcdab-fca4-4c9f-a971-fbe59c2857b9/
- **Cyber Daily**, *Exclusive: Woolworths customer data already for sale on a Russian hacking forum, 10m+ Aussies allegedly impacted*. https://www.cyberdaily.au/security/14540-exclusive-woolworths-customer-data-already-for-sale-on-a-russian-hacking-forum-10m-aussies-allegedly-impacted
- **Endeavour Group**, *ASX announcement: Third Party Service Provider Cyber Incident*. https://announcements.asx.com.au/asxpdf/20261210/pdf/077phyf9nbjsc8.pdf
- **SmartCompany**, *One week, 18 businesses, millions of records: Australia's cyber breach crisis deepens*. https://www.smartcompany.com.au/information-technology/one-week-18-businesses-customer-records-list-of-australia-cyber-breach-attack/
- **Sulat**, *ASD backs emergency cyber briefing for Australian finance firms*. https://news.sulat.com/2026/12/10/asd-emergency-briefing/
- **The Guardian**, *Revealed: Woolworths cyber-attack far greater than reported, hitting CCTV and hot food systems*. https://www.theguardian.com/technology/2026/dec/11/woolworths-cyber-attack-greater-than-reported-internal-documents-staff
- **Unknown poster (paste site)**, *File listing at paste[.]c-net[.]org/FreightCrops, supplied by the analyst*. 
- **Woolworths Group**, *ASX announcement: Woolworths Group investigating cyber security incident*. https://announcements.asx.com.au/asxpdf/20261204/pdf/077gx3xp5414tp.pdf
- **Woolworths Group**, *ASX announcement: Woolworths Group investigating further cyber security incident*. https://announcements.asx.com.au/asxpdf/20261208/pdf/077ly3k78h6261.pdf
- **Woolworths Group**, *An update on our online services (failover page, undated)*. https://www.woolworthsgroup.com.au/
- **Woolworths Group**, *An update on our online services (incident page, retrieved 12 December 2026)*. https://www.woolworthsgroup.com.au/
- **Yahoo News Australia**, *Woolworths customers get first good news in days as key service returns online*. https://au.news.yahoo.com/woolworths-customers-get-first-good-news-in-days-as-key-service-returns-online-030615150.html
- **iTWire**, *Woolworths, the fresh hacks people, has issued a new statement as stolen customer data surfaces on the dark web*. https://itwire.com/business-it-news/security/woolworths-the-fresh-hacks-people-has-issued-a-new-statement-as-stolen-customer-data-surfaces-on-the-dark-web

Source list as of 02:30 UTC on 13 December 2026. Not every source is re-read at each review.
