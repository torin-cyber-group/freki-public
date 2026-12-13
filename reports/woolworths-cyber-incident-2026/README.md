# Woolworths Group cyber incidents, December 2026

**DRAFT** · **TLP:CLEAR** · Audience: executives, SOC analysts, threat hunters, detection engineers and incident responders · Information current as of 02:30 UTC on 13 December 2026

This is a draft. It may change as reporting develops and after review.

Built with [Report Builder](https://github.com/hmoodie-gif/report-builder) and [Freki](https://github.com/torin-cyber-group/freki-public).

Every network indicator in this report is defanged. Card numbers such as F-09 refer to the evidence appendix at the end, which gives the source of each point.

## Contents

- [Document control](#document-control)
- [Executive decision brief](#executive-decision-brief)
- [Key judgements](#key-judgements)
- [Current status](#current-status)
- [Background and chronology](#background-and-chronology)
- [Data exposure and criminal exploitation](#data-exposure-and-criminal-exploitation)
- [Threat actor and technical assessment](#threat-actor-and-technical-assessment)
- [Operational and sector impacts](#operational-and-sector-impacts)
- [SOC analyst guidance](#soc-analyst-guidance)
- [IOC and observable register](#ioc-and-observable-register)
- [Australian regulatory and strategic context](#australian-regulatory-and-strategic-context)
- [Recommendations](#recommendations)
- [Outlook, gaps and collection](#outlook-gaps-and-collection)
- [Annex A: Evidence register](#annex-a-evidence-register)
- [Annex B: IOC and observable register](#annex-b-ioc-and-observable-register)
- [Annex C: Detection and hunting](#annex-c-detection-and-hunting)
- [Annex D: File listing inventory (withheld)](#annex-d-file-listing-inventory-withheld)
- [Annex E: Diagrams](#annex-e-diagrams)
- [Annex F: Method, sources and uncertainty](#annex-f-method-sources-and-uncertainty)
- [Sources](#sources)
- [Appendix: evidence](#appendix-evidence)

## Document control

<!-- table: wide -->
| Field | Value |
|---|---|
| Title | Woolworths Group cyber incidents, December 2026: PIR-led strategic and technical assessment |
| Product | Situational report (template situational-report 1.0, CSOC TI reporting standard 1.0) with executive companion (executive-companion 1.0) |
| Requirement | PIR-WOW-2026-001 (Proposed); commissioned by GitHub issue torin-cyber-group/Freki#73 |
| Status | Draft. Published with the analyst's approval on 13 December 2026; not peer reviewed |
| Version | 0.3 (review 2, 13 December 2026: status re-check, wave count, regulators' comments, deleted-data report) |
| Reporting period | 3 December 2026 (first reported unusual activity) to 13 December 2026 02:30 UTC (13:30 AEDT) |
| Information cut-off | 13 December 2026 02:30 UTC (first issue: 11 December 2026 04:30 UTC) |
| Handling | TLP:CLEAR, confirmed by the analyst on 11 December 2026. All sources are public, including the file listing, which is publicly posted |
| Author | Drafted by Claude (AI) for the intelligence lead; analyst review required |
| Audience | Executives, SOC analysts, threat hunters, detection engineers and incident responders |
| Previous product | Version 0.2, 12 December 2026 |
| Next update | On any material change listed under "What would change this assessment", or by 18 December 2026 if none, subject to the PIR owner's approval |

Times are UTC unless marked AEDT (UTC+11). Evidence IDs F-01 to F-62 resolve to the evidence register in Annex A; F-63 onward, added at reviews 1 and 2 (12 and 13 December 2026), are in the evidence appendix at the end. Every card's quote was checked word for word against a saved copy of its source by Report Builder.

## Executive decision brief

*Key judgement: Woolworths lost a large customer data set before 4 December and then lost much of its own operations from 8 December. The data is for sale. We assess with moderate confidence that Australians are now more likely to receive convincing Woolworths- and Everyday Rewards-themed scams than to suffer direct financial loss from the data itself.*

<!-- table: wide -->
| EIR | Question | Answer | Confidence | Evidence | Detail |
|---|---|---|---|---|---|
| EIR-01 | Will it hit us? | Directly, only if we share Woolworths' systems, suppliers or data flows. Indirectly, yes: our customers and staff are in the exposed population and will be targeted by scams that use our brand or Woolworths'. Nothing public shows retailers being chosen as a sector; the wave of at least 17 Australian incidents in a week involves more than one actor. Our own exposure is **not confirmed**: see Conditional applicability | Moderate | F-02, F-27, F-46, F-47 | Operational and sector impacts; Conditional applicability |
| EIR-02 | How will we know? | Not from indicators: no validated technical IOC has been published. Watch for impersonation of our brand, unusual bulk export from customer data platforms, privileged database sessions, new connections from shared-service or supplier accounts, and reports from customers. A quiet SIEM is not assurance | Moderate | F-41, F-42, F-27 | SOC analyst guidance; Annex C |
| EIR-03 | What is the motivation? | Financial. The data is advertised at US$100,000 to US$200,000 (one report says up to US$300,000). No ransom demand had been received as of 4 December. The 8 December disruption fits containment as well as it fits sabotage | Moderate | F-09, F-10, F-18, F-23 | Threat actor and technical assessment |
| EIR-04 | Is there attribution? | No. KrimCo is a forum seller who claims the breach; that is a claim, not attribution. No technical, infrastructure or official attribution is public. The government says more than one actor is behind this month's wave and that ASD holds information it has not released | Low | F-10, F-15, F-47, F-48 | Threat actor and technical assessment |
| EIR-05 | What are we doing about it? | Nothing is recorded as done: every action under Recommendations is **proposed**. First steps: confirm shared dependencies, brief the contact centre, hunt for bulk data export and privileged database access, and warn customers about impersonation | Not applicable | | Recommendations |
| EIR-06 | What would change our assessment? | Verification of the sample by Woolworths or a regulator; a technical root cause; any IOC release; restoration or relapse of Woolworths' online services; a ransom or leak; another victim naming KrimCo or the same data; official attribution | Not applicable | | Outlook, gaps and collection |

**Decisions for executives** (none has an owner yet; the PIR owner is to be assigned):

1. Approve the customer and staff scam-awareness notice (0–24 hours).
2. Commission a dependency check: do we share any platform, supplier, service account or data feed with Woolworths Group, Endeavour Group or the providers named in the listing (0–72 hours)?
3. Fund a 30-day hunt for bulk export from customer data platforms and privileged database use, with an exercise of our own containment decision ('would we shut online sales, and who decides?').

## Key judgements

<!-- table: wide -->
| ID | Judgement | Confidence | Basis | Evidence |
|---|---|---|---|---|
| KJ-1 | Woolworths' customer database was accessed by criminals no later than 4 December, and Woolworths' own chief executive described the data as stolen. Exfiltration is reported by the company, not observed by us | High | reported | F-01, F-08, F-20 |
| KJ-2 | The data advertised by KrimCo is likely to be genuine Woolworths data. The seller's fields match Woolworths' disclosure, an incident responder judged the post legitimate, Woolworths acknowledged a published sample, and the separate file listing is consistent in size and structure. None of these is verification | Moderate | assessed | F-03, F-12, F-13, F-19, F-44 |
| KJ-3 | If the file listing reflects the stolen archive, the exposure is wider than Woolworths has disclosed: pet insurance claims, veterinary chat data, Salesforce account exports, identity data, staff and competition records. We cannot verify the listing | Low | assessed | F-16, F-42, F-43, F-62 |
| KJ-4 | We have not determined whether the 8 December activity was the same intrusion. It is likely that it was a continuation or earlier undiscovered activity rather than a separate actor, because the listing's timestamps and the first disclosure fit one campaign and an outside specialist says the same | Low | assessed | F-23, F-31, F-41 |
| KJ-5 | The main harm to the public over the next 90 days is targeted scams. It is highly likely that Woolworths- and Everyday Rewards-themed phishing, smishing and calls will continue, and some will quote real names, birth dates and addresses | High | assessed | F-27, F-52, F-57 |
| KJ-6 | The operational outage, not the data, is the larger cost to Woolworths and its dependants. It reached distribution, cash handling, gift cards and Endeavour Group's shared systems | High | reported | F-29, F-34, F-36, F-39, F-40 |
| KJ-7 | Attribution is unresolved. KrimCo's role as intruder, broker or reseller is unknown | Low | assessed | F-10, F-15, F-47, F-48 |

Likelihood terms follow the FIRST CTI SIG scale; confidence follows the CSOC standard (High, Moderate, Low). See Annex F.

## Current status

*Key judgement: At 13 December (unchanged since 12 December), Woolworths stores trade and Everyday Rewards dollars and discounts can be used in store again, but online shopping, home delivery, the Everyday Rewards app and site, gift cards and parts of the supply chain remain degraded, and no restoration date has been given.*

- **Stores:** open; cash, card and EFTPOS work (F-24, F-33).
- **Online:** Woolworths and BIG W websites and apps offline in Australia; Woolworths New Zealand online and Everyday Rewards disrupted; orders refunded (F-24, F-28, F-59).
  - Still offline on 12 December, including home delivery and direct to boot (F-63, F-66).
- **Everyday Rewards:** from 12 December, Rewards dollars including Bank for Christmas, and 10% discounts across Everyday Insurance, Mobile and Extra, can be used in store again.
  - Woolworths says members could keep scanning to earn points; The Nightly says they couldn't (F-63, F-65).
- **Supply chain:** distribution centres open on manual workarounds; some local systems restored by 10 and 11 December (F-35, F-38, F-59).
  - On 11 December Woolworths reported temporary gaps in supply at some stores in Queensland, South Australia and the Northern Territory, and the ABC saw empty shelves in regional NSW and Victoria (F-67).
  - By 12 December it had made 1,500 deliveries to more than 1,000 stores and was redirecting trucks to match demand (F-66, F-64).
- **Data:** a sample is published and a data set is for sale; Woolworths has not verified either (F-10, F-19).
- **Investigation:** criminal investigation under NSW Police (named differently by two sources); ASD and the National Office of Cyber Security engaged (F-21, F-22, F-25).
  - The National Cyber Security Coordinator describes a whole-of-nation response (F-68).
  - Woolworths says its investigation is ongoing and has made no ASX announcement since 8 December (F-64, F-69).
- **Review 2 (13 December):** Woolworths' incident page, re-read about 02:30 UTC, was substantively unchanged; we found no new ASX announcement and no report of online services being restored (F-73).

## Background and chronology

*Key judgement: The record supports one confirmed data breach disclosed on 4 December and a second, broader disruption from 8 December. What happened before 3 December is unknown except for timestamps in an unverified listing.*

### Context

- **The group:** Woolworths Group runs Woolworths Supermarkets in Australia and New Zealand, BIG W, Milkrun and the Everyday Rewards loyalty program, and it operates shared technology for Endeavour Group's BWS and Dan Murphy's (F-24, F-40).
- **Staff in the loyalty data:** Everyday Rewards is also how staff receive their discount, so the loyalty database is likely to include current and former staff (F-61).
- **Earlier breach:** its MyDeal subsidiary lost data on 2.2 million customers in 2022 (F-54).
- **Other recent incidents:** rival Coles disclosed an incident on 16 November, and Dan Murphy's had a separate loyalty platform incident on 2 December. No link to Woolworths is established (F-53).

### Timeline

Event rows say when something happened; publication rows say when a source reported it. The first row comes from the unverified listing.

<!-- table: wide -->
| When (UTC) | When (AEDT) | Kind | What | Status | Evidence |
|---|---|---|---|---|---|
| 1 Dec 03:43 to 3 Dec 16:34 | 1 Dec 14:43 to 4 Dec 03:34 | Event (inferred) | File-name timestamps in the listing span about 61 hours, starting with object storage, Salesforce and shopper-profile exports and ending with offers and segments data | Unverified | F-41 |
| 3 Dec (night AEDT) | 3 Dec (night) | Event | Woolworths technology teams spot "unusual activity" | Reported | F-06 |
| 3 Dec (night) to 4 Dec | 4 Dec (morning) | Event | Woolworths establishes that customer data has been stolen | Reported | F-08 |
| 4 Dec 03:06 or 04:24 | 4 Dec 14:06 or 15:24 | Publication | ASX disclosure (time differs between the ASX feed and iTWire; see Discrepancies): unauthorised access to the customer database (about 14 million records); Everyday Rewards app and site restricted | Confirmed | F-01, F-02, F-07, F-69 |
| 4 Dec 10:00 to 10:30 | 4 Dec 21:00 to 21:30 | Publication | Chief executive emails customers: data "stolen" | Reported | F-08 |
| 6 Dec (late) to 7 Dec | 7 Dec (early morning) | Event | KrimCo lists the data on the Exploit forum: 10.3 million records with email and phone, 93 GB archive, US$100,000 to US$200,000 | Reported | F-10, F-13, F-15, F-17 |
| 6 Dec 23:17 | 7 Dec 10:17 | Publication | Cyber Daily reports the listing; ABC follows at 23:49 UTC | Reported | F-10, F-13 |
| 7 Dec | 7 Dec | Publication | Woolworths acknowledges a published sample, not verified; incident page says data "has been exposed"; Bank for Christmas restored at checkout | Reported | F-19, F-20, F-58 |
| 8 Dec | 8 Dec (afternoon) | Event and publication | Further incident: potential unauthorised activity across additional systems; systems isolated; online shopping and Everyday Rewards shut in Australia and New Zealand, plus BIG W and Milkrun | Confirmed | F-23, F-24 |
| 8 Dec (late) | 8 Dec (late Tuesday) | Event | Staff notification lists more than 20 internal systems as not operating; staff logged out of email | Reported | F-30, F-36 |
| 9 Dec 05:30 | 9 Dec 16:30 | Publication | Chief executive: no restoration timeframe, investigation "very early"; distribution on manual procedures | Reported | F-33, F-35 |
| 10 Dec | 10 Dec | Publication | Endeavour Group: some systems affected by the Woolworths incident | Confirmed | F-39 |
| 10 Dec 01:00 | 10 Dec 12:00 | Publication | ASD alert: active exploitation of Australian organisations via CVE-2026-142748 (.NET); no victims named | Reported | F-49 |
| 11 Dec | 11 Dec (Friday morning) | Publication | Woolworths: distribution centres open, further local supply chain systems being restored | Reported | F-38 |
| 11 Dec 01:26 | 11 Dec 12:26 | Publication | National Cyber Security Coordinator: whole-of-nation response; already working closely with Woolworths | Reported | F-68 |
| 11 Dec (afternoon AEDT) | 11 Dec (afternoon) | Publication | Woolworths: temporary supply gaps at some stores in Queensland, South Australia and the Northern Territory; online services still down | Reported | F-67 |
| 11 Dec 23:01 | 12 Dec 10:01 | Publication | The Guardian updates its 11 December article: at least 20 attacks on Australian businesses in the past week | Reported | F-70 |
| 12 Dec (by 03:06) | 12 Dec (Saturday afternoon) | Publication | Woolworths emails Everyday Rewards members: Rewards dollars, Bank for Christmas and 10% discounts usable in store again; incident page updated; online shopping and home delivery still offline | Confirmed | F-63, F-64, F-65, F-66 |
| 13 Dec 02:30 | 13 Dec 13:30 | Review | Incident page re-read: substantively unchanged; no new ASX announcement found; no restoration reported | Reported | F-73 |

### Discrepancies

<!-- table: wide -->
| Question | Positions | Evidence |
|---|---|---|
| Was data accessed or stolen? | ASX: "accessed". Chief executive's email: "stolen". Incident page, 7 December: "has been exposed" | F-03, F-08, F-20 |
| When was the breach? | Seller: "breached on the 4th". Woolworths: unusual activity on the night of 3 December. Listing timestamps: 1 to 4 December (AEDT) | F-06, F-14, F-41 |
| How many people? | Database: about 14 million records. Seller: 10.3 million records with both email and phone. Listing row ranges: about 1.9 million for the largest customer and card tables, up to 7.6 million for preference tables. CHOICE (8 December): "up to 14 million accounts that have likely been accessed" | F-02, F-13, F-45, F-71 |
| Asking price | US$100,000 to US$200,000 (ABC, Cyber Daily, BleepingComputer). US$100,000 to US$300,000 (Yahoo Finance) | F-10, F-18 |
| Archive size | 93 GB (seller, via the Guardian). Listing totals about 104.8 GB (97.6 GiB) | F-17, F-44 |
| Systems affected on 8 December | 11 key IT systems (ABC). More than 20 internal systems (Guardian, from a staff notice) | F-34, F-36 |
| New Zealand | 4 December: "New Zealand customers are not affected". 8 December: New Zealand online services shut; whether New Zealand data was affected is unanswered | F-04, F-28, F-55 |
| Investigating body | NSW Police Cybercrime Squad (IBTimes). "New South Wales Cyber Force" (ABC) | F-21, F-22 |
| Time of the first ASX disclosure | ASX announcements feed: 03:06 UTC (14:06 AEDT), 4 December. iTWire: 3:24pm AEDT (04:24 UTC) | F-07, F-69 |
| Earning points during the shutdown | Woolworths: members could keep scanning cards to earn points. The Nightly: members couldn't scan cards to redeem discounts or earn points | F-24, F-63, F-65 |
| Attacks in the national wave | The Guardian, 11 December: at least 17 in a week. The same article, modified 12 December: at least 20 in the past week | F-46, F-70 |

These positions are listed side by side and not resolved.

## Data exposure and criminal exploitation

*Key judgement: Confirmed exposure is the contact and identity data in Woolworths' disclosure. The criminal offer and the file listing claim much more; until verified, treat the larger set as possible, not established.*

### Confirmed, claimed and listed data

<!-- table: wide -->
| Category | Woolworths (confirmed) | Seller (claimed) | File listing (labels only) | Evidence |
|---|---|---|---|---|
| Name, date of birth, address, email, phone | Yes | Yes, plus age and postal address | lcdm account, address, email, phone tables | F-03, F-62, F-42 |
| Everyday Rewards card number | Yes | Not stated | lcard, lcardmain, cardpool tables | F-03, F-45 |
| Passwords, card and bank data | Not affected | Not claimed | kyc folder includes tables named cpr, ccre, tbcards, edx, shoc; meaning unknown | F-04, F-42 |
| Pet insurance | Not mentioned | Yes | petsure-claim-documents (586 files), petsure-additional (claims metadata, PII extract), nib-wn-pii (485 files) | F-16, F-43 |
| Veterinary chat | Not mentioned | Not stated | vetchat-database, vetchat-db-live, vetchat-additional (403 MB SQL "pii-extract") | F-43 |
| CRM and marketing | Not mentioned | Not stated | salesforce-accounts (120,658-row export), Tealium and SFMC tables, preferences | F-42 |
| Identity platform | Not mentioned | Not stated | wxid-api, wxid-graph, wxid-identity, cdp-wxid | F-42 |
| Staff | Not mentioned | Not stated | employee-records (5 files), woolworths-sdc cards and employees, staff discount cards | F-42, F-61 |
| Other | Not mentioned | Not stated | Parcel tracking (AfterShip: BIG W, Everyday Market, Everyday Rewards), delivery addresses and orders, competition winners, invoices, delivery routes and drivers | F-42 |

**How the listing was handled.** The intelligence lead supplied the listing on 11 December.

- **Collected once:** downloaded as plain text (13,542,283 bytes, SHA-256 a0a4bfb8…8964f), analysed in code, raw copy kept outside the report store.
- **Not done:** we fetched no file named in it, read no record, contacted no one, and reproduce no personal name.
- **Withheld:** the complete folder inventory and derived row ranges are not published (Annex D).

**What the listing shows** (F-41 to F-45):

- 154,057 files under a root folder named "woolsworth" (sic), 104.8 GB in total.
- Almost all are compressed tab-separated exports named by row range: paginated extraction from a relational database, one table of which is PostGIS's spatial_ref_sys.
- Two thirds by size sits in a folder named lcdm-superuser. If the names mean what they say, the extraction used a privileged database role; we have not determined that.

**What it does not show.** Names that match real companies (nib, PetSure, VetChat, AfterShip, Salesforce, Hollard, Tealium) are folder or table labels. They do not show that those companies' systems were breached. The data could have been held by Woolworths in its own platforms, or the listing could be fabricated or padded.

### Scale

No source gives a count of affected people. The 14 million figure is the database population (F-02), and the 10.3 million figure is a subset of the seller's own parsing (F-13). The listing's row ranges do not reach either figure in any single table (F-45). Comparisons with Latitude, MediSecure and Optus in media reporting compare people with records and should not be repeated.

### Criminal exploitation

- **Sale:** advertised on Exploit, a Russian-language forum, from 7 December (F-15). A sample is public (F-19).
- **Scams:** customers reported Everyday Rewards-themed emails within a day of disclosure (F-52). Woolworths names targeted phishing, texts and calls as the primary risk (F-27).
- **Likely lures:** compensation and gift-card offers, account "reactivation", fake class actions, parcel texts using real addresses, bank "fraud team" calls and paid "dark web removal". These are expected patterns, not observed campaigns.
- **Gift card fraud:** the ABC reports a mid-November episode of drained gift cards with no established link to this breach (ABC, 4 December).

## Threat actor and technical assessment

*Key judgement: Nothing public establishes how the attackers got in. The evidence fits a data-platform compromise followed by bulk export, but that is an inference from an unverified listing.*

### KrimCo

KrimCo is a seller and claimant, not a confirmed intruder.

- **Profile:** KrimCo posted the sale on Exploit. The ABC describes it as "a regular participant in cybercrime marketplaces", and an incident responder says it has made sales before (F-10, F-12).
- **Claim:** Capital Brief and Cyber Daily say KrimCo "claimed responsibility"; the quoted post claims the sale and a breach date, not the intrusion (F-13, F-14).
- **History:** we found no public record of KrimCo's earlier sales, aliases or infrastructure.

### Attribution levels

<!-- table: wide -->
| Level | Status | Evidence |
|---|---|---|
| Claimed responsibility | KrimCo claims the data and a breach date | F-13, F-14 |
| Seller identity | KrimCo on Exploit | F-15 |
| Technical or behavioural attribution | None public | |
| Infrastructure links | None public | |
| Independent corroboration | Data fields match; sample acknowledged but unverified | F-03, F-19 |
| Official attribution | None. Government: more than one actor in the wave; ASD withholding what it knows | F-47, F-48 |

Alternatives not ruled out: KrimCo as the intruder; as a broker for an affiliate or initial access seller; as a reseller of data stolen by another party; or as an opportunist with a padded or recycled set. The "2027 Dataleaks" group's named victims are health and aged-care providers, and no source places Woolworths among them (F-56).

### Motivation

<!-- table: wide -->
| Hypothesis | For | Against | Assessment |
|---|---|---|---|
| Data sale | Listing with price (F-10) | | Supported |
| Extortion | | No ransom demand as of 4 December (F-09) | Unsupported so far |
| Credential acquisition | Folders labelled identity, KYC and Salesforce (F-42) | Passwords not affected per Woolworths (F-04) | Unresolved |
| Disruption | 8 December outage (F-23) | Woolworths isolated systems itself "as a precaution" (F-23) | Unsupported as a motive |
| Secondary fraud | Scam emails (F-52) | Could be other actors using the publicity | Expected downstream use |

### Initial access and progression

Woolworths has disclosed no method. Media speculation about AI agents and agentic frameworks (ABC, 9 December; F-51) is general commentary, and ASD's 3 December advisory is not about Woolworths (F-50). ASD's 10 December alert on CVE-2026-142748 names no victims, and nothing links it to Woolworths (F-49). We do not infer initial access, ransomware or AI assistance from any of this.

### Competing hypotheses for the 8 December activity

<!-- table: wide -->
| Hypothesis | Supporting | Contradicting | Rating |
|---|---|---|---|
| H1: continuation of the first intrusion | Outside specialist view (F-31); listing timestamps run to 4 December (F-41); staff email logouts fit credential revocation (F-30) | Woolworths calls it a "further" incident (F-23) | Most consistent |
| H2: earlier undiscovered activity found during the investigation | Investigation at an early stage (F-33); wider listing scope (F-42) | Chief executive says it was detected "in real time" (F-32) | Consistent |
| H3: separate intrusion by another actor | More than one actor in the national wave (F-47) | No claim or indicator for a second actor | Less consistent |
| H4: opportunistic exploitation of a public flaw | Active exploitation of CVE-2026-142748 in Australia (F-49) | No link to Woolworths | Not assessable |
| H5: precautionary isolation without new attacker activity | "Potential" activity; "as a precaution" (F-23) | "Alerted to this latest attack in real time" (F-32) | Less consistent |

### ATT&CK (Enterprise, accessed 11 December 2026)

<!-- table: wide -->
| Technique | Status | Instance | Evidence |
|---|---|---|---|
| T1213 Data from Information Repositories | Reported (inferred from listing) | Paginated exports from CRM and customer data platforms | F-42 |
| T1005 Data from Local System | Inferred | Database SQL "pii-extract" in the listing | F-43 |
| T1119 Automated Collection | Inferred | 154,057 sequential row-range files | F-41, F-44 |
| T1078 Valid Accounts | Hypothetical | Folder named lcdm-superuser; not evidence of a technique | F-42 |
| T1567 Exfiltration Over Web Service | Hypothetical | Hunting lead only | |
| T1490 / T1489 Inhibit Recovery / Service Stop | Not observed | Outage was self-imposed isolation (F-23) | F-23 |
| T1657 Financial Theft | Not observed | | |

Only T1213, T1005 and T1119 rest on evidence, and that evidence is an unverified listing.

## Operational and sector impacts

*Key judgement: The outage spread through shared technology to partners; downstream outage does not show that those partners were compromised.*

<!-- table: wide -->
| Area | Impact | Restoration | Evidence |
|---|---|---|---|
| Woolworths online (AU) and app | Offline from 8 December, including home delivery and direct to boot; orders refunded | None by 12 December | F-24, F-33, F-66 |
| Woolworths New Zealand online and Everyday Rewards | Disrupted from 8 December | None by 12 December | F-28, F-66 |
| Everyday Rewards | Restricted from 4 December; earning at checkout continues; Bank for Christmas restored at checkout 7 December, then offline again from 8 December | Rewards dollars, Bank for Christmas and 10% discounts usable in store again from 12 December; app and site offline | F-01, F-58, F-63, F-65 |
| BIG W, Milkrun | Online offline | None by 12 December | F-24, F-63 |
| Gift cards (Wish, Essentials, Big W, Dan Murphy's, BWS and others) | Cannot be used or bought | None by 12 December | F-26, F-63 |
| Store systems | CCTV centrally, inventory, markdowns, labelling, hot food records, phones, cash handling, Armaguard | Some restored per sources | F-29, F-37 |
| Distribution centres | Manual processing in Victoria and NSW | Some local systems restored 10 and 11 December | F-35, F-38, F-59 |
| Store stock | Temporary supply gaps at some stores in Queensland, South Australia and the Northern Territory; empty shelves seen in regional NSW and Victoria (11 December) | 1,500 deliveries to more than 1,000 stores; trucks redirected to match demand (12 December) | F-64, F-66, F-67 |
| Endeavour Group (BWS, Dan Murphy's, hotels) | Some systems affected; trading continues; no material financial impact to date | Not stated | F-39, F-40 |

Systemic points: one loyalty program serves several retail brands and the staff discount, so one database concentrates many people (F-57, F-61); shared technology turned one company's containment into another company's outage (F-40).

## SOC analyst guidance

*Key judgement: Without incident IOCs, the practical defence is behavioural: watch bulk export from customer data platforms, privileged database use, and brand impersonation.*

<!-- table: wide -->
| Priority | Telemetry | Lead | What it would establish | Blind spots |
|---|---|---|---|---|
| 1 | Database audit logs (PostgreSQL, cloud data warehouse) | Sessions by superuser or service roles running sequential LIMIT/OFFSET or COPY reads over customer tables | Attempted or actual bulk collection | No audit logging on read queries |
| 2 | Cloud storage and data platform audit (object storage, CDP, Salesforce event monitoring) | Bulk exports, report downloads, API pulls of all fields over many hours | Collection and staging | Licensing tier without event monitoring |
| 3 | Identity provider | New tokens or consent grants for integration accounts; service accounts signing in interactively | Valid-account misuse | Unmanaged third-party identities |
| 4 | Egress (proxy, firewall, NetFlow) | Sustained high-volume uploads from data hosts to unfamiliar destinations | Exfiltration | Encrypted traffic to common cloud services |
| 5 | Email and SMS gateways, brand monitoring | Lookalike domains and messages using "Everyday Rewards", "refund", "compensation" | Impersonation campaigns against our customers | Personal email and SMS outside our view |
| 6 | Contact centre | Callers quoting Woolworths breach details to request account changes | Social engineering | Unlogged calls |

Illustrative queries, untested in any environment and not incident-specific signatures, are in Annex C with prerequisites, false positives and tuning notes.

**Triage and escalation.** Treat confirmed bulk export by a privileged or service account outside a change window as a suspected incident; escalate to incident response and preserve the database and identity logs before rotating credentials. Distinguish attempted intrusion (failed authentication, blocked queries), compromise (successful privileged session) and exfiltration (data leaving).

## IOC and observable register

*Key judgement: There are no validated technical indicators for this incident.*

No source has published an IP address, domain, hash or URL tied to the intrusion, and we have fabricated none. The register (Annex B and the CSV) therefore holds:

- **Contextual observables:** the sale listing (KrimCo, Exploit), the paste listing (hxxps://paste[.]c-net[.]org/FreightCrops; SHA-256 above). These are for monitoring, not blocking.
- **Behavioural indicators:** the hunting leads under SOC analyst guidance.
- **Phishing observables:** none collected; the reported scam emails were not published with sender details.

The SecOps IOC CSV for this report is header-only.

## Australian regulatory and strategic context

*Key judgement: Woolworths has notified the regulators the law expects; whether any statutory duty was breached is for regulators to decide and no finding exists.*

- **Privacy Act 1988 and the Notifiable Data Breaches scheme:** Woolworths notified the OAIC on 4 December and emailed customers the same evening (F-05, F-08). We found no OAIC statement. The Privacy Commissioner, quoted by CHOICE on 8 December, called it one of the largest breaches ever to affect Australian consumers, and the Information Commissioner said companies should centre data minimisation (F-72).
- **ASD's ACSC and the National Office of Cyber Security:** engaged (F-05, F-25). ASD's 3 December advisory sets out the defensive priorities that apply here: attack surface, phishing-resistant MFA, least privilege, rapid response (F-50).
- **Cyber Security Act 2024:** we have not verified whether the ransomware payment reporting duty applies; no ransom demand is reported (F-09).
- **Data retention:** CHOICE reports a former customer whom Woolworths told in early 2024 that her identifying data had been deleted, and who then received the breach notification. Woolworths did not directly answer CHOICE. It is one case and unexplained, but it bears on what the database held (F-71).
- **Policy:** the Privacy Commissioner's "honey pots" remark and the minister's "security above continuity" position frame the debate on loyalty data minimisation and restoration pressure (F-57; Guardian, 11 December). The Guardian's article, last modified on 12 December, now counts at least 20 attacks on Australian businesses in the past week (F-70).

### Conditional applicability to our organisation

We hold no internal asset, dependency or control evidence. Our applicability is **not yet confirmed**.

<!-- table: wide -->
| If we… | Then… | Collection requirement |
|---|---|---|
| Share platforms, service accounts or data feeds with Woolworths or Endeavour | Direct exposure is possible; review access now | Supplier and integration register |
| Run customer data platforms, CRM or loyalty data in a relational warehouse | The same collection path applies to us | Data store inventory and audit log coverage |
| Have customers or staff in the exposed population (likely for any Australian business) | Expect impersonation and account takeover attempts | Contact centre and fraud team reporting |
| Use .NET-based internet-facing services | Patch status for CVE-2026-142748 is a separate, urgent question | Vulnerability scan results |

## Recommendations

<!-- table: wide -->
| When | Action | Function | Priority | Prerequisite | Outcome and evidence of completion | Status |
|---|---|---|---|---|---|---|
| 0–24 h | Issue scam awareness to customers and staff: we will never ask for passwords, codes or bank details | Communications, Customer care | High | Approval | Notice published; contact centre scripted | Proposed |
| 0–24 h | Brief the contact centre and fraud team on breach-themed social engineering | Customer care, Fraud | High | None | Briefing recorded | Proposed |
| 24–72 h | Identify any shared platform, supplier, service account or data feed with Woolworths, Endeavour or providers named in the listing | Third-party risk, IT | High | Supplier register | Register reviewed; exceptions listed | Proposed |
| 24–72 h | Confirm read-query audit logging on customer databases and data platforms | Data platform, SOC | High | Log access | Coverage map | Proposed |
| 24–72 h | Patch CVE-2026-142748 where applicable | IT operations | High | Asset list | Scan shows patched | Proposed |
| 7–30 d | Run hunts 1–4 from SOC analyst guidance over the past 30 days | SOC | Medium | Logging | Hunt records with negative and positive results | Proposed |
| 7–30 d | Enforce phishing-resistant MFA on privileged and integration accounts; rotate long-lived service credentials | Identity | High | Inventory | Coverage report | Proposed |
| 30–90 d | Exercise the online-shutdown decision: who decides, how fast, which dependants are told | Executive, IR | Medium | Exercise plan | After-action report | Proposed |
| 30–90 d | Review loyalty data minimisation (full birth dates, retention of former staff) | Privacy, Data | Medium | Data inventory | Retention decisions | Proposed |

## Outlook, gaps and collection

*Key judgement: The next 90 days will be decided by whether the data is verified and resold, and by how Woolworths restores online services; we would revise KJ-2 and KJ-4 first.*

**What would change this assessment.** Verification of the sample or the listing; Woolworths' root cause; release of IOCs; a leak of the full set; a ransom demand; KrimCo selling further Woolworths data; official attribution; a relapse after restoration; a second partner disclosing compromise rather than outage.

**Escalation triggers.** Our brand used in a breach-themed campaign; a hit in hunts 1–4; a supplier notification; Woolworths or Endeavour notifying us as a counterparty.

### Gaps and collection

<!-- table: wide -->
| Gap | Why it matters | Collection | Status |
|---|---|---|---|
| Initial access and dwell time | Defines our exposure to the same path | Woolworths, ASD and OAIC updates | Open |
| Whether the 8 December activity is the same intrusion | Drives KJ-4 | Woolworths ASX updates; reporting | Open |
| Verification of the sample and listing | Drives KJ-2 and KJ-3 | Woolworths, regulators, reputable researchers | Open |
| Number of people affected | Scale of scams | Woolworths notifications | Open |
| New Zealand data | Applicability to NZ operations | Woolworths New Zealand, NZ Privacy Commissioner | Open |
| KrimCo history | Attribution | Threat intelligence vendors (no forum access) | Open |
| Reddit community reporting | Early scam observables | r/australia, r/AusFinance, r/woolworths, r/cybersecurity, r/netsec: blocked to scripted collection on 11 December | Not collected |
| OAIC, Scamwatch, IDCARE statements | Official customer advice | Direct checks | No OAIC statement found; Privacy and Information Commissioners quoted by CHOICE (F-72) |
| Internal assets, dependencies, telemetry | Our applicability | Internal registers | Not available |

### PIR, SIR and EIR coverage

<!-- table: wide -->
| Requirement | Coverage |
|---|---|
| SIR-1 Chronology and status | Answered (to 13 December 2026 02:30 UTC) |
| SIR-2 Confirmed versus claimed data | Answered |
| SIR-3 Credibility of sale and claims | Partial |
| SIR-4 Intrusion lifecycle | Partial (collection inferred only) |
| SIR-5 Same or separate activity | Partial |
| SIR-6 Impacts | Answered |
| SIR-7 Indicators and detections | Partial (behavioural only) |
| SIR-8 Sector applicability | Partial (conditional) |
| SIR-9 Secondary fraud | Partial |
| SIR-10 Gaps | Answered |
| SIR-11 / EIR-01 to EIR-06 | Answered at moderate or low confidence; internal evidence unavailable |

## Annex A: Evidence register

Every quote below was checked word for word against a saved copy of its source.

<!-- table: wide -->
| ID | Finding | Basis | Source | Published (UTC) | Quote | Limitations |
|---|---|---|---|---|---|---|
| F-01 | Woolworths confirmed unauthorised access to its customer database on 4 December. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating cyber security incident (Announcement, para 2) | 2026-12-04 04:24 | We have identified unauthorised access by cyber criminals to Woolworths Group's customer database. |  |
| F-02 | 14 million is the database population, not a count of people affected. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating cyber security incident (Announcement, para 3) | 2026-12-04 04:24 | The relevant database contains approximately 14 million Australian member and customer records. The number of impacted members and customers is being assessed. | Records and people are not the same: one person can have several records. |
| F-03 | Woolworths' confirmed data categories. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating cyber security incident (Announcement, para 4) | 2026-12-04 04:24 | The data that was accessed included first name and surname, date of birth, address, email, phone number and Everyday Rewards card number. | Initial investigation; categories may grow. |
| F-04 | Woolworths excluded payment data, passwords and New Zealand customers on 4 December. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating cyber security incident (Announcement, para 3) | 2026-12-04 04:24 | Credit card information, bank details and passwords are not affected. New Zealand customers are not affected. | Made before the 8 December incident; not restated for it. |
| F-05 | ACSC and OAIC were notified. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating cyber security incident (Announcement, para 7) | 2026-12-04 04:24 | We have notified the Australian Cyber Security Centre and the Office of the Australian Information Commissioner of this incident |  |
| F-06 | Woolworths' chief executive said unusual activity was spotted on Thursday night, 3 December (AEDT). | reported | iTWire, Woolworths, the fresh hacks people, has issued a new statement as stolen customer data surfaces on the dark web (Para 4) | 2026-12-07 04:50 | technology teams spotted "unusual activity" on Thursday night | Secondary report of a press conference, citing the ABC live coverage. |
| F-07 | Time of the first ASX disclosure: 15:24 AEDT (04:24 UTC), 4 December. | reported | iTWire, Woolworths, the fresh hacks people, has issued a new statement as stolen customer data surfaces on the dark web (Para 5) | 2026-12-07 04:50 | At 3:24pm AEDT, Woolworths told the ASX that cyber criminals had got into a customer database |  |
| F-08 | The chief executive's email to customers on the evening of 4 December said data was stolen. | reported | Cyber Daily, Exclusive: Woolworths customer data already for sale on a Russian hacking forum, 10m+ Aussies allegedly impacted (Para 4) | 2026-12-06 23:17 | This morning we established that certain customer data has been stolen following unauthorised external access | Quoted email; the ASX text says 'accessed'. |
| F-09 | No ransom demand as of 4 December. | reported | ABC News, Woolworths data breach has the potential to be largest in Australian history (Para 9) | 2026-12-04 04:20 | Ms Bardwell said at this stage no ransom demand had been received by Woolworths Group, and the company had a policy of not paying ransoms in any case. | Not restated after 4 December in the sources collected. |
| F-10 | KrimCo advertised a Woolworths data set for US$100,000 to US$200,000. | reported | ABC News, Hackers advertising data of 10.3 million Woolworths customers on dark web (Para 5) | 2026-12-06 23:49 | It was listed for sale early this morning by a user called KrimCo, a regular participant in cybercrime marketplaces, who is offering the entire data set for a price between $US100,000 ($152,000) and $US200,000. | ABC describes the post; the post itself was not collected. |
| F-11 | Woolworths learned of the listing from the ABC. | reported | ABC News, Hackers advertising data of 10.3 million Woolworths customers on dark web (Para 10) | 2026-12-06 23:49 | was not aware the hacker had listed them for sale until the ABC got in contact |  |
| F-12 | An incident responder (NSB Cyber) judged the post legitimate at face value; only a buyer or Woolworths can verify it. | reported | ABC News, Hackers advertising data of 10.3 million Woolworths customers on dark web (Para 17) | 2026-12-06 23:49 | it does appear to be a legitimate sale of the Woolworths data | Expert opinion on the post's form, not on the data. |
| F-13 | 10.3 million is the seller's count of records holding both an email address and a phone number. | reported | Cyber Daily, Exclusive: Woolworths customer data already for sale on a Russian hacking forum, 10m+ Aussies allegedly impacted (Para 8) | 2026-12-06 23:17 | Records containing both an email address and a phone number total 10.3 million. | Seller claim. |
| F-14 | The seller dates the breach to 4 December. | reported | Cyber Daily, Exclusive: Woolworths customer data already for sale on a Russian hacking forum, 10m+ Aussies allegedly impacted (Para 7) | 2026-12-06 23:17 | Here it is for sale; it was breached on the 4th | Seller claim; conflicts with the listing timestamps (F-41). |
| F-15 | The listing was posted on the Exploit forum on Monday 7 December. | reported | BleepingComputer, Woolworths shuts down website, online shopping after new breach (Para 7) | 2026-12-08 | a cybercriminal using the KrimCo handle claimed the cyberattack on Monday in a post on the Exploit Russian cybercrime forum |  |
| F-16 | The seller says the original archive includes pet insurance records. | reported | BleepingComputer, Woolworths shuts down website, online shopping after new breach (Para 9) | 2026-12-08 | The original also contains records for pet insurance users and similar. | Seller claim. |
| F-17 | The seller claims 93 GB. | reported | Help Net Security, Woolworths halts online shopping after second cyberattack, customer data offered on dark web (Para 7) | 2026-12-09 14:42 | Screenshots seen by Guardian Australia show KrimCo claiming to hold 93 gigabytes of Woolworths customer data | Secondary, citing the Guardian. |
| F-18 | One outlet gives an upper price of US$300,000. | reported | Yahoo Finance Australia, Woolworths customer data hits dark web as hackers demand up to US$300,000 (Para 2) | undated | advertised the stolen information on Russian-language cybercrime forum Exploit for between US$100,000 and US$300,000 | Conflicts with F-10. |
| F-19 | Woolworths' 7 December statement acknowledged a published sample. | reported | iTWire, Woolworths, the fresh hacks people, has issued a new statement as stolen customer data surfaces on the dark web (Para 1) | 2026-12-07 04:50 | a sample of data claimed to relate to its customers has now been published online | Woolworths has not verified the sample. |
| F-20 | Woolworths' incident page said data 'has been exposed' on 7 December. | reported | iTWire, Woolworths, the fresh hacks people, has issued a new statement as stolen customer data surfaces on the dark web (Para 7) | 2026-12-07 04:50 | carried an update dated 7 December saying customer data "has been exposed" | Quoted by iTWire; the page is no longer served. |
| F-21 | IBTimes reports that the NSW Police Cybercrime Squad is investigating. | reported | IBTimes UK, Woolworths Cyberattack: Retailer Confirms Purported Customer Data Sample Online and Warns of Scams (Final para) | 2026-12-07 13:43 | Cybercrime Squad is conducting a criminal investigation | Secondary. |
| F-22 | ABC names the investigating body as the 'New South Wales Cyber Force'. | reported | ABC News, No timeframe for restoration of Woolworths online services: as it happened (live blog) (Live post) | 2026-12-08 20:09 | the investigation into Woolworths' cyber attack is managed by the New South Wales Cyber Force | Conflicts with F-21 on the unit's name. |
| F-23 | Woolworths identified potential unauthorised activity across additional systems on 8 December and isolated them. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating further cyber security incident (Announcement, para 2) | 2026-12-08 | We have identified potential unauthorised activity by cyber criminals across additional systems and as a precaution we have isolated the impacted systems. | 'Potential': not confirmed in this disclosure. |
| F-24 | Online shopping and Everyday Rewards shut in Australia and New Zealand, plus BIG W and Milkrun. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating further cyber security incident (Announcement, para 3) | 2026-12-08 | we have taken the necessary but difficult decision to temporarily shut down our online shopping and Everyday Rewards services for Woolworths Supermarkets in Australia and New Zealand, BIG W and Milkrun |  |
| F-25 | ASD and the National Office of Cyber Security are engaged. | reported | Woolworths Group, ASX announcement: Woolworths Group investigating further cyber security incident (Announcement, para 4) | 2026-12-08 | We continue to work closely with the Australian Signals Directorate, National Office of Cyber Security, Government agencies and external cyber experts |  |
| F-26 | Group gift cards, including Dan Murphy's and BWS cards, could not be used or bought. | reported | Woolworths Group, An update on our online services (failover page, undated) (Q&A, gift cards) | undated; retrieved 2026-12-11 04:05 | Gift cards are unable to be used or purchased at this time | Undated page. |
| F-27 | Woolworths names targeted phishing and impersonation as the primary customer risk. | reported | Woolworths Group, An update on our online services (failover page, undated) (Q&A, protect my data) | undated; retrieved 2026-12-11 04:05 | The primary risk is targeted phishing emails, texts or scam calls impersonating Woolworths or Everyday Rewards. |  |
| F-28 | New Zealand online services disrupted. | reported | Woolworths Group, An update on our online services (failover page, undated) (Q&A, New Zealand) | undated; retrieved 2026-12-11 04:05 | New Zealand customers are currently experiencing service disruptions across the Woolworths New Zealand website, mobile app, and Everyday Rewards services |  |
| F-29 | Internal systems affected included cash handling, Armaguard cash management, gift cards, labelling and staff communications. | reported | ABC News, Woolworths to refund online orders as company scrambles to respond to hack (Para 6) | 2026-12-08 17:11 | This disruption has spread to many of the company's internal systems, including those responsible for its cash handling, its Armaguard cash management service, gift cards, its hot chicken labelling system and its employee communications. | Based on staff messages. |
| F-30 | Staff were logged out of email. | reported | ABC News, Woolworths to refund online orders as company scrambles to respond to hack (Para 7) | 2026-12-08 17:11 | before staff were forcibly logged out of their email accounts, too | Consistent with credential or session revocation; the reason is not stated. |
| F-31 | An external specialist (Scyne) thinks the 8 December activity is more likely the same intrusion. | reported | ABC News, Woolworths to refund online orders as company scrambles to respond to hack (Expert section) | 2026-12-08 17:11 | So the more likely scenario is, it is the same attack. | Opinion without access to the investigation. |
| F-32 | The chief executive says the 8 December activity was detected in real time. | reported | ABC News, Woolworths CEO says cyber investigation in 'very early stages' (Para 9) | 2026-12-09 05:49 | I was alerted to this latest attack in real time |  |
| F-33 | No restoration timeframe on 9 December; investigation at a very early stage. | reported | ABC News, Woolworths CEO says cyber investigation in 'very early stages' (Para 8) | 2026-12-09 05:49 | did not yet have a timeframe for online services to be restored and said the investigation was in its "very early stages" |  |
| F-34 | ABC reports 11 key IT systems taken offline. | reported | ABC News, No timeframe for restoration of Woolworths online services: as it happened (live blog) (Live post (headline)) | 2026-12-08 20:09 | Hack to cost Woolworths dearly as 11 key IT systems taken offline | Attributed to an analyst note and an internal update. |
| F-35 | The Transport Workers Union reports manual processing at major distribution centres. | reported | ABC News, No timeframe for restoration of Woolworths online services: as it happened (live blog) (Live post (TWU)) | 2026-12-08 20:09 | orders at Woolworths's major distribution centres in Victoria and NSW are being processed manually after automated systems were shut down due to the cyber attack |  |
| F-36 | A staff notification late on Tuesday 8 December listed more than 20 internal systems as not operating or unavailable. | reported | The Guardian, Revealed: Woolworths cyber-attack far greater than reported, hitting CCTV and hot food systems (Para 6) | 2026-12-11 01:56 | more than 20 internal systems were listed as | Internal document seen by the Guardian; conflicts with F-34. |
| F-37 | Central CCTV, inventory, markdowns, fleet delivery, scan and go and hot food production were affected. | reported | The Guardian, Revealed: Woolworths cyber-attack far greater than reported, hitting CCTV and hot food systems (Para 7) | 2026-12-11 01:56 | CCTV not being available centrally |  |
| F-38 | Woolworths said on 11 December that supply chain systems were being restored. | reported | The Guardian, Revealed: Woolworths cyber-attack far greater than reported, hitting CCTV and hot food systems (Para 14) | 2026-12-11 01:56 | Further local systems within the supply chain are being restored |  |
| F-39 | Endeavour Group systems were affected through the Woolworths incident. | reported | Endeavour Group, ASX announcement: Third Party Service Provider Cyber Incident (Announcement) | 2026-12-10 | advises that some of its systems are impacted as a result of the Woolworths Group Limited (ASX: WOW) cyber security incident | Endeavour does not say which systems or how. |
| F-40 | BWS and Dan Murphy's were affected through shared technology systems operated by Woolworths. | reported | SmartCompany, One week, 18 businesses, millions of records: Australia's cyber breach crisis deepens (Woolworths section) | 2026-12-11 01:06 | were also affected through shared technology systems operated by Woolworths | Secondary. |
| F-41 | Timestamps in the listing's file names run from 1 to 4 December (AEDT), before Woolworths' disclosure. | observed | Unknown poster (paste site), File listing at paste[.]c-net[.]org/FreightCrops, supplied by the analyst (Embedded Unix-time values) | unknown; retrieved 2026-12-11 04:12 | Earliest 2026-12-01 03:43 UTC (14:43 AEDT); latest 2026-12-03 16:34 UTC (2026-12-04 03:34 AEDT). | We observed the values in the listing; whether they are access, export or archive times is unknown, and the listing is unverified. |
| F-42 | Two thirds of the listing by size sits in one folder named lcdm-superuser. | observed | Unknown poster (paste site), File listing at paste[.]c-net[.]org/FreightCrops, supplied by the analyst (Top-level folders) | unknown; retrieved 2026-12-11 04:12 | lcdm-superuser (92,808 files, 65.52 GB) | Folder names are chosen by whoever made the listing. |
| F-43 | The listing contains folders labelled as pet insurance claim documents and veterinary chat data. | observed | Unknown poster (paste site), File listing at paste[.]c-net[.]org/FreightCrops, supplied by the analyst (Top-level folders) | unknown; retrieved 2026-12-11 04:12 | petsure-claim-documents (586: 212 PDF, 211 TXT, 82 JPG, 0.28 GB) | Labels only; contents not seen. |
| F-44 | The listing totals about 104.8 GB, near the seller's 93 GB claim. | observed | Unknown poster (paste site), File listing at paste[.]c-net[.]org/FreightCrops, supplied by the analyst (Structure) | unknown; retrieved 2026-12-11 04:12 | Sizes total 104,752,496,360 (about 104.8 GB, or 97.6 GiB, if bytes) |  |
| F-45 | Customer and card tables in the listing reach row offsets of about 1.9 million; preference and matching tables reach 6.9 to 7.6 million. | assessed | Derived (this assessment), Per-table row ranges derived from the file listing (lcdm-superuser rows) | 2026-12-11 | lcdm-super-lcardmain-lcardmain | Row offsets are inferred from file names; they are not record counts. |
| F-46 | The Woolworths incident sits within a wave of at least 17 attacks on Australian businesses in a week. | reported | The Guardian, Revealed: Woolworths cyber-attack far greater than reported, hitting CCTV and hot food systems (Para 22) | 2026-12-11 01:56 | In total, there have been at least 17 on Australian businesses in the past week. |  |
| F-47 | The minister says no single source is behind the Woolworths, Australia Post and NAB incidents. | reported | ABC News, Critical vulnerability in Microsoft framework, Australia's cyber intelligence agency says (live blog) (Live post) | 2026-12-09 20:45 | Home Affairs Minister Tony Burke earlier confirmed there was no single source responsible for the cyber attacks on Woolworths, Australia Post and NAB. |  |
| F-48 | ASD reportedly holds attribution information it has not released. | reported | Sulat, ASD backs emergency cyber briefing for Australian finance firms (Para 11) | 2026-12-10 02:43 | ABC reports Burke has since said ASD holds significant information about who is behind the Woolworths, Australia Post and NAB incidents, and is keeping it back for strategic reasons. | Secondary, citing the ABC. |
| F-49 | ASD alerted on 10 December to active exploitation of CVE-2026-142748 against Australian organisations. | reported | ABC News, Critical vulnerability in Microsoft framework, Australia's cyber intelligence agency says (live blog) (ASD alert) | 2026-12-09 20:45 | is aware of active exploitation of Australian organisations through a newly disclosed vulnerability in Microsoft's .NET Framework | ASD does not name the organisations; no source links it to Woolworths. |
| F-50 | ASD advisory of 3 December on AI-enabled offensive security tools. | reported | Australian Signals Directorate, Recent experiences of AI-enabled offensive security tools (At a glance) | 2026-12-03 | ASD is increasingly observing nation-state and financially motivated cyber actors leveraging AI-enabled offensive security tools (OSTs) | General advisory; not about Woolworths. |
| F-51 | The minister named AI tools such as Artex among criminals' tools, without linking them to Woolworths. | reported | The Guardian, Revealed: Woolworths cyber-attack far greater than reported, hitting CCTV and hot food systems (Para 24) | 2026-12-11 01:56 | AI tools such as Artex are among | General remark; no method has been disclosed. |
| F-52 | Customers reported Everyday Rewards-themed scam emails within a day of disclosure. | reported | ABC News, Woolworths shoppers hit by scam emails as experts call for stronger penalties (Scam email section) | 2026-12-09 18:00 | She received an email purporting to be from Everyday Rewards that had some telltale signs of a scam | A link to the breach is not established. |
| F-53 | Dan Murphy's (Endeavour) had a separate loyalty platform incident on 2 December. | reported | iTWire, Woolworths, the fresh hacks people, has issued a new statement as stolen customer data surfaces on the dark web (Para 16) | 2026-12-07 04:50 | detected unauthorised access to its My Dan's loyalty platform on 2 December | Separate incident; no link established. |
| F-54 | Woolworths' MyDeal subsidiary had a 2022 breach. | reported | BleepingComputer, Woolworths discloses data breach affecting up to 14 million Australians (Para 10) | 2026-12-04 | its MyDeal subsidiary (an Australian retail marketplace that connects online shoppers with local retailers) was hit by a data breach affecting 2.2 million customers four years ago |  |
| F-55 | Whether New Zealand customer data was affected in the second incident is unanswered. | reported | 1News (TVNZ), Woolworths website, app remain offline after being shut over cyber threat (Final para) | 2026-12-09 | Woolworths has been contacted for comment on whether any New Zealand customer data had been affected in the latest incident. |  |
| F-56 | The 2027 Dataleaks group's named victims are health and aged-care providers; no source places Woolworths on that list. | reported | Bush Letter, Hackers threaten to publish Monash IVF patient data on Sunday (Para 4) | 2026-12-10 10:15 | at least ten Australian health and aged-care providers named by the attacker | Absence from a secondary report does not prove absence from the group's list. |
| F-57 | The Privacy Commissioner describes loyalty programs as honey pots. | reported | ABC News, Hackers advertising data of 10.3 million Woolworths customers on dark web (Loyalty section) | 2026-12-06 23:49 | such programs take on the appearance of honey pots for cyber criminals |  |
| F-58 | Bank for Christmas redemption restored at checkout on 7 December. | reported | SmartCompany, Woolworths hack: Christmas dollars scheme revived as Everyday Rewards stays offline (Para 5) | 2026-12-07 00:26 | Woolworths confirmed on Monday that shoppers can now redeem and view their Bank for Christmas dollars at the checkout |  |
| F-59 | Partial supply chain restoration by 10 December. | reported | ABC News, Critical vulnerability in Microsoft framework, Australia's cyber intelligence agency says (live blog) (Live post (supply chain)) | 2026-12-09 20:45 | Our supply chain teams have restored a number of local systems, put manual workarounds in place where needed and made temporary adjustments to delivery schedules |  |
| F-60 | Internal screenshots circulated on social media. | reported | iTnews, Woolworths shuts off web properties as second cyber incident detected (Para 11) | 2026-12-08 | Screenshots that appear to be from a Woolworths' internal communications platform show a range of store support IT systems | Unverified screenshots. |
| F-61 | A former employee says staff were enrolled in Everyday Rewards for the staff discount and received the breach email. | reported | ABC News, Woolworths shoppers hit by scam emails as experts call for stronger penalties (Ex-employee section) | 2026-12-09 18:00 | the only way to access the employee discount was to accept their Everyday Rewards program | Single account. |
| F-62 | Seller-claimed fields include ages, postal addresses and pet insurance details. | reported | Capital Brief, Russian hacker claims responsibility for Woolworths data breach (Context) | 2026-12-07 03:11 | including full names, emails, phone numbers, dates of birth, ages, residential and postal addresses and Woolworths pet insurance details | Secondary, citing Cyber Daily. |

## Annex B: IOC and observable register

No validated technical IOC exists for this incident. Values are defanged. Nothing here is a blocking candidate.

<!-- table: wide -->
| id | type | value | source | first_observed | last_observed | collected | association | confidence | validation | action | false_positives | review_by |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| OBS-01 | forum_alias | KrimCo (Exploit forum) | F-10 F-15 | 2026-12-07 | 2026-12-07 | 2026-12-11 | Seller and claimant of the Woolworths data set | Moderate | Reported by several outlets; post not collected | Monitor via threat intelligence vendors; do not visit or contact | Alias reuse by others | 2027-01-11 |
| OBS-02 | url | hxxps://paste[.]c-net[.]org/FreightCrops | F-41 F-42 | unknown | 2026-12-11 | 2026-12-11 | Public file listing claimed to describe the stolen archive | Low | Retrieved once; SHA-256 a0a4bfb844d151574d0dc8a14210335ede0f1fe1636698fa4fa6f29f06e8964f | Context only; not malicious infrastructure; do not block | Paste service is a legitimate shared service | 2027-01-11 |
| OBS-03 | behaviour | Sequential paginated or COPY reads of customer tables by privileged or service roles | F-41 F-42 | 2026-12-01 (inferred) | 2026-12-03 (inferred) | 2026-12-11 | Collection pattern inferred from the listing | Low | Inferred only | Hunt (Annex C1) | ETL and backup jobs | 2027-03-11 |
| OBS-04 | behaviour | Bulk CRM or data platform export of all account fields | F-42 | 2026-12-01 (inferred) | 2026-12-03 (inferred) | 2026-12-11 | Salesforce and CDP exports named in the listing | Low | Inferred only | Hunt (Annex C3) | Integrations, migrations | 2027-03-11 |
| OBS-05 | phishing_theme | Everyday Rewards, Woolworths refund, compensation, reactivation lures | F-27 F-52 | 2026-12-05 | 2026-12-10 | 2026-12-11 | Breach-themed scams | Moderate | Customer reports via the ABC; no sender details published | Gateway rule and customer warning (Annex C4) | Legitimate Woolworths mail | 2027-03-11 |

## Annex C: Detection and hunting

*These are illustrative. None has been run against Woolworths data, the incident or any production environment. They are not incident-specific signatures. Adapt field names, thresholds and baselines before use, and test against known-good activity.*

### C1. Bulk paginated reads by privileged database roles (PostgreSQL)

Prerequisites: `pgaudit` with `pgaudit.log = 'read'` for customer schemas, or equivalent cloud warehouse query history; logs shipped to the SIEM with user, database, statement and timestamp.

```sql
-- PostgreSQL log table or SIEM extract; illustrative
SELECT user_name, database_name, date_trunc('hour', log_time) AS hour,
       count(*) AS statements,
       count(*) FILTER (WHERE statement ~* '\boffset\s+\d+' OR statement ~* '^\s*copy\b') AS paged_or_copy
FROM   pg_audit_read
WHERE  log_time > now() - interval '30 days'
  AND  (user_name IN (SELECT rolname FROM pg_roles WHERE rolsuper) OR user_name ~* 'svc|etl|integration')
GROUP  BY 1, 2, 3
HAVING count(*) FILTER (WHERE statement ~* '\boffset\s+\d+' OR statement ~* '^\s*copy\b') > 200
ORDER  BY paged_or_copy DESC;
```

False positives: ETL jobs, backups, analytics refreshes. Tuning: baseline per role and hour; allow-list scheduled jobs by host and schedule, not by role alone. Validation: replay a scheduled export in test and confirm it is allow-listed while an ad hoc one fires.

### C2. Sustained egress from data hosts (Microsoft Sentinel KQL)

Prerequisites: firewall or proxy logs in `CommonSecurityLog`; a watchlist `DataHosts` of database and data platform IPs.

```kusto
// Illustrative; untested
let data_hosts = _GetWatchlist('DataHosts') | project SrcIp = tostring(SearchKey);
CommonSecurityLog
| where TimeGenerated > ago(30d)
| where SourceIP in (data_hosts)
| summarize SentGB = sum(SentBytes) / 1e9, Sessions = count() by SourceIP, DestinationIP, bin(TimeGenerated, 1h)
| where SentGB > 2
| join kind=leftanti (CommonSecurityLog
    | where TimeGenerated between (ago(60d) .. ago(30d))
    | distinct SourceIP, DestinationIP) on SourceIP, DestinationIP
| order by SentGB desc
```

False positives: new backup targets, cloud migrations. Tuning: set the threshold from each host's own baseline.

### C3. Bulk export from a CRM (Sigma, Salesforce event monitoring)

```yaml
title: Large report or API export of Account records (illustrative)
status: experimental
logsource:
  product: salesforce
  service: eventmonitoring
detection:
  selection:
    EVENT_TYPE:
      - ReportExport
      - BulkApi
      - API
    ENTITY_NAME|contains: Account
  filter_known:
    USER_NAME|endswith: '@integration.example'
  condition: selection and not filter_known
fields:
  - USER_NAME
  - ROWS_PROCESSED
  - CLIENT_IP
falsepositives:
  - Scheduled integrations and data migrations
level: medium
```

Tuning: alert on `ROWS_PROCESSED` above the user's 30-day maximum. Prerequisite: Event Monitoring licence.

### C4. Breach-themed impersonation (email gateway, illustrative logic)

Flag inbound mail whose display name or subject contains "Everyday Rewards", "Woolworths", "refund", "compensation" or "reactivate", where the sender domain is not on the organisation's verified sender list and the domain is under 30 days old. Expect false positives from legitimate Woolworths mail; tune with DMARC alignment.

## Annex D: File listing inventory (withheld)

Withheld. The complete folder inventory and the derived row ranges are not part of the public version of this report, at the analyst's decision on 12 December 2026. What this assessment takes from the listing is summarised under Data exposure and criminal exploitation; the listing remains unverified.

## Annex E: Diagrams

Solid arrows (`──▶`) are confirmed by a primary source; dashed arrows (`┄┄▶`) are reported or assessed; `?` is unknown. Diagrams drawn at the 11 December 2026 04:30 UTC cut-off; not changed by review 1.

### Figure 1. Chronology, confirmed against reported

```
1 Dec      2 Dec      3 Dec        4 Dec          7 Dec         8 Dec          10 Dec       11 Dec
  ┆┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┆            │              ┆             │              │            ┆
  listing timestamps    "unusual      ASX: DB        KrimCo sale   ASX: further   Endeavour    Supply chain
  (unverified, F-41)    activity"     accessed       (F-10, F-15)  incident;      affected     partly
                        (F-06)        (F-01) ────────────────────▶ online shut    (F-39)       restored
                                                                   (F-23, F-24)                (F-38)
```

### Figure 2. Organisational and service dependencies

```
                       Woolworths Group shared technology
        ┌─────────────────┬──────────┼──────────┬───────────────┐
        ▼                 ▼          ▼          ▼               ┆
 Woolworths AU      Woolworths NZ   BIG W     Milkrun     Endeavour Group
 online, stores     online,         online    (F-24)      BWS, Dan Murphy's, hotels
 (F-24)             rewards (F-28)  (F-24)                (F-39 solid; F-40 shared systems)
        │
        ▼
 Everyday Rewards ──▶ customer database (~14 million records, F-02)
        ┆
        ┆┄▶ staff discount enrolment (F-61)
        ┆┄▶ pet insurance, vet chat, CRM, identity data ? (listing labels only, F-42, F-43)
```

### Figure 3. Data exposure (counts are not to scale and are not comparable)

```
Database population (Woolworths)       ~14,000,000 records           F-02
Seller: records with email and phone    10,300,000 records (claim)   F-13
Listing: largest customer/card table      ~1,900,000 row offset      F-45
Listing: largest preference table         ~7,600,000 row offset      F-45
People affected                          ? not determined
```

### Figure 4. Incident progression (public evidence only; no network path is implied)

```
Initial access ?  ┄┄▶  Collection: paginated DB and platform exports (listing, F-41..F-45)
                  ┄┄▶  Exfiltration ? (company says "stolen", F-08)
Detection: 3 Dec night (F-06) ──▶ Containment: DB offline, rewards restricted (F-01)
Sale: 7 Dec (F-10) ──▶ Sample public (F-19)
8 Dec: potential activity in additional systems (F-23) ──▶ Isolation, outage (F-24, F-36)
       relationship to the first intrusion: ? (H1–H5)
```

### Figure 5. Secondary fraud risk model

```
Exposed fields (F-03) ──▶ credible pretext (name, birth date, address, card number)
        ┆┄▶ email/SMS phishing (observed reports, F-52)
        ┆┄▶ voice calls: "bank fraud team", "Woolworths refund" (expected)
        ┆┄▶ account takeover attempts on reused credentials elsewhere (expected)
Controls: customer warnings (F-27), contact-centre scripts, MFA, Scamwatch and IDCARE referral
```

### Figure 6. Executive threat applicability model

```
External                                     Internal (to be collected)
 actor intent: financial, data sale (Mod)     assets: customer data platforms, CRM, loyalty ?
 capability: bulk extraction (Low, listing)   dependencies on Woolworths/Endeavour/providers ?
 victimology: large consumer data holders     preventive controls: MFA, least privilege ?
              in Australia (F-46)             detective controls: DB read audit, egress ?
        └──────────────┬──────────────────────────────┘
                       ▼
          Residual risk: NOT ASSESSED (internal evidence unavailable)
                       ▼
   Executive decisions (brief)  +  SOC actions (hunts C1–C4, recommendations)
```

## Annex F: Method, sources and uncertainty

- **Method.** Collection from public sources between 04:00 and 04:30 UTC on 11 December 2026: ASX announcements, Woolworths' customer page, Endeavour's announcement, national and trade media, ASD's advisory, and the analyst-supplied listing.
  - Each quote was saved with its source and checked word for word by script.
  - No Woolworths or third-party system was probed. No forum was visited and no data was bought or downloaded beyond the public listing text.
  - **Review 1** (08:00 to 08:45 UTC, 12 December 2026) re-read Woolworths' incident page and the ASX announcements feed and added The Nightly, Yahoo News Australia and the ABC's 11 December live blog.
- **Source reliability versus credibility.** Company disclosures are reliable about what the company says, not about the full facts. Media reports are reliable outlets relaying single sources; several repeat one another (Capital Brief, IBTimes, Help Net Security and Yahoo depend on Cyber Daily, the ABC and the Guardian), so repetition is not corroboration. Seller statements are of unknown reliability and possibly deceptive. The listing is of unknown origin.
- **Confidence** follows the CSOC standard: High, Moderate, Low, describing the strength of the assessment, not severity.
- **Likelihood** uses the FIRST CTI SIG terms without numbers: highly unlikely, unlikely, even chance, likely, highly likely.
- **Personal information.** No customer, staff or claimant record was read. Customers quoted by the media are not named. Public officials and company spokespeople are named.
- **Limitations.** Reddit was not collected (blocked to scripted access). The Guardian's internal documents were not seen. Woolworths' incident page updates of 7 December are known only through iTWire. Woolworths' website served a failover page on 11 December. Woolworths' email to Everyday Rewards members on 12 December is known only through The Nightly and Yahoo; the ASX PDFs were not re-read at review 1.

## Sources

- **1News (TVNZ)**, *Woolworths website, app remain offline after being shut over cyber threat*. https://www.1news.co.nz/2026/12/09/woolworths-website-app-remain-offline-after-being-shut-over-cyber-threat/
- **ABC News**, *Critical vulnerability in Microsoft framework, Australia's cyber intelligence agency says (live blog)*. https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302
- **ABC News**, *David Jones customer data breached in cyber attack, Woolworths shoppers confronted with empty shelves (live blog, 11 December 2026)*. https://www.abc.net.au/news/2026-12-11/cyber-attacks-woolworths-bunnings-latest/107487496
- **ABC News**, *Hackers advertising data of 10.3 million Woolworths customers on dark web*. https://www.abc.net.au/news/2026-12-07/woolworths-hack-customer-data-on-dark-web/107468870
- **ABC News**, *No timeframe for restoration of Woolworths online services: as it happened (live blog)*. https://www.abc.net.au/news/2026-12-09/woolworths-australia-post-data-breach-asx-markets-live-updates/107477420
- **ABC News**, *Woolworths CEO says cyber investigation in 'very early stages'*. https://www.abc.net.au/news/2026-12-09/woolworths-ceo-amanda-bardwell-fronts-media-on-cyber-incidents/107480740
- **ABC News**, *Woolworths data breach has the potential to be largest in Australian history*. https://www.abc.net.au/news/2026-12-04/woolworths-database-hacked-cyber-criminals/107463078
- **ABC News**, *Woolworths shoppers hit by scam emails as experts call for stronger penalties*. https://www.abc.net.au/news/2026-12-10/woolworths-shoppers-get-scam-emails-after-cyber-attack/107473208
- **ABC News**, *Woolworths to refund online orders as company scrambles to respond to hack*. https://www.abc.net.au/news/2026-12-09/woolworths-outage-continues-online-orders-refunded-after-hack/107477406
- **ASX**, *Woolworths Group (WOW) announcements feed (read 12 December 2026)*. https://www.asx.com.au/markets/trade-our-cash-market/announcements.wow
- **Australian Signals Directorate**, *Recent experiences of AI-enabled offensive security tools*. https://www.cyber.gov.au/advisory/recent-experiences-of-ai-enabled-offensive-security-tools
- **BleepingComputer**, *Woolworths discloses data breach affecting up to 14 million Australians*. https://www.bleepingcomputer.com/news/security/woolworths-discloses-data-breach-affecting-14-million-australians/
- **BleepingComputer**, *Woolworths shuts down website, online shopping after new breach*. https://www.bleepingcomputer.com/news/security/woolworths-shuts-down-website-online-shopping-after-new-breach/
- **Bush Letter**, *Hackers threaten to publish Monash IVF patient data on Sunday*. https://www.bushletter.com/monash-ivf-hackers-threaten-patient-data-release-sunday/
- **CHOICE**, *Woolworths promised to delete Gail’s data. Now hackers have it (8 December 2026)*. https://www.choice.com.au/data-protection-and-privacy/data-collection-and-use/who-has-your-data/articles/woolworths-promised-to-delete-gails-data-now-hackers-have-it
- **Capital Brief**, *Russian hacker claims responsibility for Woolworths data breach*. https://www.capitalbrief.com/briefing/russian-hacker-claims-responsibility-for-woolworths-data-breach-6eafcdab-fca4-4c9f-a971-fbe59c2857b9/
- **Cyber Daily**, *Exclusive: Woolworths customer data already for sale on a Russian hacking forum, 10m+ Aussies allegedly impacted*. https://www.cyberdaily.au/security/14540-exclusive-woolworths-customer-data-already-for-sale-on-a-russian-hacking-forum-10m-aussies-allegedly-impacted
- **Derived (this assessment)**, *Per-table row ranges derived from the file listing*. 
- **Endeavour Group**, *ASX announcement: Third Party Service Provider Cyber Incident*. https://announcements.asx.com.au/asxpdf/20261210/pdf/077phyf9nbjsc8.pdf
- **Help Net Security**, *Woolworths halts online shopping after second cyberattack, customer data offered on dark web*. https://www.helpnetsecurity.com/2026/12/09/woolworths-data-breach-online-shopping/
- **IBTimes UK**, *Woolworths Cyberattack: Retailer Confirms Purported Customer Data Sample Online and Warns of Scams*. https://www.ibtimes.co.uk/woolworths-customer-data-dark-web-listing-1837201
- **SmartCompany**, *One week, 18 businesses, millions of records: Australia's cyber breach crisis deepens*. https://www.smartcompany.com.au/information-technology/one-week-18-businesses-customer-records-list-of-australia-cyber-breach-attack/
- **SmartCompany**, *Woolworths hack: Christmas dollars scheme revived as Everyday Rewards stays offline*. https://www.smartcompany.com.au/retail/woolworths-restores-christmas-dollars-everyday-rewards-still-down/
- **Sulat**, *ASD backs emergency cyber briefing for Australian finance firms*. https://news.sulat.com/2026/12/10/asd-emergency-briefing/
- **The Guardian**, *Revealed: Woolworths cyber-attack far greater than reported, hitting CCTV and hot food systems*. https://www.theguardian.com/technology/2026/dec/11/woolworths-cyber-attack-greater-than-reported-internal-documents-staff
- **The Nightly**, *Woolworths cyber attack: Grocery giant issues update and another apology to customers*. https://thenightly.com.au/business/woolworths-cyber-attack-grocery-giant-issues-update-and-another-apology-to-customers-c-23289694
- **Unknown poster (paste site)**, *File listing at paste[.]c-net[.]org/FreightCrops, supplied by the analyst*. 
- **Woolworths Group**, *ASX announcement: Woolworths Group investigating cyber security incident*. https://announcements.asx.com.au/asxpdf/20261204/pdf/077gx3xp5414tp.pdf
- **Woolworths Group**, *ASX announcement: Woolworths Group investigating further cyber security incident*. https://announcements.asx.com.au/asxpdf/20261208/pdf/077ly3k78h6261.pdf
- **Woolworths Group**, *An update on our online services (failover page, undated)*. https://www.woolworthsgroup.com.au/
- **Woolworths Group**, *An update on our online services (incident page, retrieved 12 December 2026)*. https://www.woolworthsgroup.com.au/
- **Yahoo Finance Australia**, *Woolworths customer data hits dark web as hackers demand up to US$300,000*. https://au.finance.yahoo.com/news/woolworths-customer-data-hits-dark-235900925.html
- **Yahoo News Australia**, *Woolworths customers get first good news in days as key service returns online*. https://au.news.yahoo.com/woolworths-customers-get-first-good-news-in-days-as-key-service-returns-online-030615150.html
- **iTWire**, *Woolworths, the fresh hacks people, has issued a new statement as stolen customer data surfaces on the dark web*. https://itwire.com/business-it-news/security/woolworths-the-fresh-hacks-people-has-issued-a-new-statement-as-stolen-customer-data-surfaces-on-the-dark-web
- **iTnews**, *Woolworths shuts off web properties as second cyber incident detected*. https://www.itnews.com.au/news/woolworths-shuts-off-web-properties-system-access-as-second-cyber-incident-detected-630975

Source list as of 02:30 UTC on 13 December 2026. Not every source is re-read at each review.

## Appendix: evidence

Each point the report rests on, with its source. Points marked *analyst note* are the report authors' own synthesis.

- **F-01**: Woolworths confirmed unauthorised access to its customer database on 4 December. (Woolworths Group, Announcement, para 2)
- **F-02**: 14 million is the database population, not a count of people affected. (Woolworths Group, Announcement, para 3)
- **F-03**: Woolworths' confirmed data categories. (Woolworths Group, Announcement, para 4)
- **F-04**: Woolworths excluded payment data, passwords and New Zealand customers on 4 December. (Woolworths Group, Announcement, para 3)
- **F-05**: ACSC and OAIC were notified. (Woolworths Group, Announcement, para 7)
- **F-06**: Woolworths' chief executive said unusual activity was spotted on Thursday night, 3 December (AEDT). (iTWire, Para 4)
- **F-07**: Time of the first ASX disclosure: 15:24 AEDT (04:24 UTC), 4 December. (iTWire, Para 5)
- **F-08**: The chief executive's email to customers on the evening of 4 December said data was stolen. (Cyber Daily, Para 4)
- **F-09**: No ransom demand as of 4 December. (ABC News, Para 9)
- **F-10**: KrimCo advertised a Woolworths data set for US$100,000 to US$200,000. (ABC News, Para 5)
- **F-11**: Woolworths learned of the listing from the ABC. (ABC News, Para 10)
- **F-12**: An incident responder (NSB Cyber) judged the post legitimate at face value; only a buyer or Woolworths can verify it. (ABC News, Para 17)
- **F-13**: 10.3 million is the seller's count of records holding both an email address and a phone number. (Cyber Daily, Para 8)
- **F-14**: The seller dates the breach to 4 December. (Cyber Daily, Para 7)
- **F-15**: The listing was posted on the Exploit forum on Monday 7 December. (BleepingComputer, Para 7)
- **F-16**: The seller says the original archive includes pet insurance records. (BleepingComputer, Para 9)
- **F-17**: The seller claims 93 GB. (Help Net Security, Para 7)
- **F-18**: One outlet gives an upper price of US$300,000. (Yahoo Finance Australia, Para 2)
- **F-19**: Woolworths' 7 December statement acknowledged a published sample. (iTWire, Para 1)
- **F-20**: Woolworths' incident page said data 'has been exposed' on 7 December. (iTWire, Para 7)
- **F-21**: IBTimes reports that the NSW Police Cybercrime Squad is investigating. (IBTimes UK, Final para)
- **F-22**: ABC names the investigating body as the 'New South Wales Cyber Force'. (ABC News, Live post)
- **F-23**: Woolworths identified potential unauthorised activity across additional systems on 8 December and isolated them. (Woolworths Group, Announcement, para 2)
- **F-24**: Online shopping and Everyday Rewards shut in Australia and New Zealand, plus BIG W and Milkrun. (Woolworths Group, Announcement, para 3)
- **F-25**: ASD and the National Office of Cyber Security are engaged. (Woolworths Group, Announcement, para 4)
- **F-26**: Group gift cards, including Dan Murphy's and BWS cards, could not be used or bought. (Woolworths Group, Q&A, gift cards)
- **F-27**: Woolworths names targeted phishing and impersonation as the primary customer risk. (Woolworths Group, Q&A, protect my data)
- **F-28**: New Zealand online services disrupted. (Woolworths Group, Q&A, New Zealand)
- **F-29**: Internal systems affected included cash handling, Armaguard cash management, gift cards, labelling and staff communications. (ABC News, Para 6)
- **F-30**: Staff were logged out of email. (ABC News, Para 7)
- **F-31**: An external specialist (Scyne) thinks the 8 December activity is more likely the same intrusion. (ABC News, Expert section)
- **F-32**: The chief executive says the 8 December activity was detected in real time. (ABC News, Para 9)
- **F-33**: No restoration timeframe on 9 December; investigation at a very early stage. (ABC News, Para 8)
- **F-34**: ABC reports 11 key IT systems taken offline. (ABC News, Live post (headline))
- **F-35**: The Transport Workers Union reports manual processing at major distribution centres. (ABC News, Live post (TWU))
- **F-36**: A staff notification late on Tuesday 8 December listed more than 20 internal systems as not operating or unavailable. (The Guardian, Para 6)
- **F-37**: Central CCTV, inventory, markdowns, fleet delivery, scan and go and hot food production were affected. (The Guardian, Para 7)
- **F-38**: Woolworths said on 11 December that supply chain systems were being restored. (The Guardian, Para 14)
- **F-39**: Endeavour Group systems were affected through the Woolworths incident. (Endeavour Group, Announcement)
- **F-40**: BWS and Dan Murphy's were affected through shared technology systems operated by Woolworths. (SmartCompany, Woolworths section)
- **F-41**: Timestamps in the listing's file names run from 1 to 4 December (AEDT), before Woolworths' disclosure. (Unknown poster (paste site), Embedded Unix-time values)
- **F-42**: Two thirds of the listing by size sits in one folder named lcdm-superuser. (Unknown poster (paste site), Top-level folders)
- **F-43**: The listing contains folders labelled as pet insurance claim documents and veterinary chat data. (Unknown poster (paste site), Top-level folders)
- **F-44**: The listing totals about 104.8 GB, near the seller's 93 GB claim. (Unknown poster (paste site), Structure)
- **F-45**: Customer and card tables in the listing reach row offsets of about 1.9 million; preference and matching tables reach 6.9 to 7.6 million. (Derived (this assessment), lcdm-superuser rows)
- **F-46**: The Woolworths incident sits within a wave of at least 17 attacks on Australian businesses in a week. (The Guardian, Para 22)
- **F-47**: The minister says no single source is behind the Woolworths, Australia Post and NAB incidents. (ABC News, Live post)
- **F-48**: ASD reportedly holds attribution information it has not released. (Sulat, Para 11)
- **F-49**: ASD alerted on 10 December to active exploitation of CVE-2026-142748 against Australian organisations. (ABC News, ASD alert)
- **F-50**: ASD advisory of 3 December on AI-enabled offensive security tools. (Australian Signals Directorate, At a glance)
- **F-51**: The minister named AI tools such as Artex among criminals' tools, without linking them to Woolworths. (The Guardian, Para 24)
- **F-52**: Customers reported Everyday Rewards-themed scam emails within a day of disclosure. (ABC News, Scam email section)
- **F-53**: Dan Murphy's (Endeavour) had a separate loyalty platform incident on 2 December. (iTWire, Para 16)
- **F-54**: Woolworths' MyDeal subsidiary had a 2022 breach. (BleepingComputer, Para 10)
- **F-55**: Whether New Zealand customer data was affected in the second incident is unanswered. (1News (TVNZ), Final para)
- **F-56**: The 2027 Dataleaks group's named victims are health and aged-care providers; no source places Woolworths on that list. (Bush Letter, Para 4)
- **F-57**: The Privacy Commissioner describes loyalty programs as honey pots. (ABC News, Loyalty section)
- **F-58**: Bank for Christmas redemption restored at checkout on 7 December. (SmartCompany, Para 5)
- **F-59**: Partial supply chain restoration by 10 December. (ABC News, Live post (supply chain))
- **F-60**: Internal screenshots circulated on social media. (iTnews, Para 11)
- **F-61**: A former employee says staff were enrolled in Everyday Rewards for the staff discount and received the breach email. (ABC News, Ex-employee section)
- **F-62**: Seller-claimed fields include ages, postal addresses and pet insurance details. (Capital Brief, Context)
- **F-63**: Woolworths: Everyday Rewards dollars, including Bank for Christmas, and 10% discounts can be used in store again; online shopping stays shut (Woolworths Group, Can I continue to shop online with Woolworths?)
- **F-64**: Woolworths: the investigation is ongoing; thin shelves are being restocked with trucks redirected to match demand; Everyday Mobile services stay connected (Woolworths Group, Questions & Answers)
- **F-65**: The Nightly (12 December, 03:20 UTC): Woolworths emailed Everyday Rewards members restoring in-store rewards; says balances redeemed during the shutdown are excluded, and that members couldn't scan cards to earn points (The Nightly, article)
- **F-66**: Yahoo (12 December): websites, apps, home delivery and direct to boot still offline in Australia and New Zealand; Woolworths completed 1,500 deliveries to more than 1,000 stores; scam emails promise reward points (Yahoo News Australia, What's the latest update on the Woolworths crisis?)
- **F-67**: Woolworths (11 December, afternoon AEDT): temporary supply gaps in some stores in Queensland, South Australia and the Northern Territory; ABC reports empty shelves in regional NSW and Victoria (ABC News, Woolworths 'aware' some stores are experiencing supply disruptions)
- **F-68**: National Cyber Security Coordinator (11 December, 12:26 AEDT): a whole-of-nation response; already working closely with Woolworths through partnerships from its earlier incident (ABC News, Cybersecurity coordinator says attacks are whole-of-nation effort)
- **F-69**: ASX feed (read 12 December): no Woolworths announcement after 8 December; the feed time for the first disclosure is 03:06 UTC (14:06 AEDT) on 4 December, against 3:24pm AEDT in iTWire (F-07) (ASX, announcements list)
- **F-70**: The Guardian (modified 12 December, 10:01 AEDT): the Woolworths attack began a wave of attacks on Australian businesses, with at least 20 in the past week; no method or source has been revealed (The Guardian, Para 22)
- **F-71**: CHOICE: a former customer whom Woolworths told in early 2024 that her identifying data had been deleted received Woolworths' breach notification; Woolworths did not directly answer CHOICE's questions (CHOICE, body)
- **F-72**: The Privacy Commissioner calls the breach one of the largest ever to affect Australian consumers; the Information Commissioner says companies should centre data minimisation (CHOICE, Commissioners raise concerns)
- **F-73**: Analyst note, review 5 (13 December 2026, about 03:00 UTC): Woolworths' incident page re-read, substantively unchanged (online services offline, gift cards unusable, New Zealand disruption); no ASX announcement since 8 December found; no restoration reported (analyst note)
