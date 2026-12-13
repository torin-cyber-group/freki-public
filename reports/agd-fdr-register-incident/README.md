# Attorney-General's Department: Family Dispute Resolution Register cyber incident

**DRAFT** · **TLP:CLEAR** · Audience: threat intelligence analysts and stakeholders · Information current as of 02:30 UTC on 13 December 2026

This is a draft. It may change as reporting develops and after review.

Built with [Report Builder](https://github.com/hmoodie-gif/report-builder) and [Freki](https://github.com/torin-cyber-group/freki-public).

Card numbers such as F-09 refer to the evidence appendix at the end, which gives the source of each point.

## Contents

- [Key judgements](#key-judgements)
- [What the department has said](#what-the-department-has-said)
- [Who is saying what](#who-is-saying-what)
- [Timeline](#timeline)
- [Conflicts in reporting](#conflicts-in-reporting)
- [What we don't know](#what-we-dont-know)
- [What to do](#what-to-do)
- [Sources](#sources)
- [Appendix: evidence](#appendix-evidence)

## Key judgements

- **The department's statement of 10 December is the only primary source.** Every outlet repeats it. Only three add new facts about the incident from their own reporting, and the Sydney Morning Herald has since added a court statement; others add context or commentary (see Who is saying what):
  - the Sydney Morning Herald quotes the department's email to practitioners and says the few directly affected were phoned (F-10, F-11);
  - the Guardian cites an unnamed source who puts the number affected in the single digits (F-18);
  - ABC News quotes more of the email, including its apology (F-34).
  - The Sydney Morning Herald's updated article quotes a Federal Circuit and Family Court spokesperson: the names and personal details of parties to family law cases, and case details, were not accessed or disclosed (F-42). It doesn't say when this was added.
- **The main risk is to practitioners' physical safety, not their finances.** The data that may have been accessed includes the residential addresses and dates of birth of people who work on family law matters, many involving family violence.
  - The department's own email says this "may give rise to particular privacy and safety concerns" (F-04, F-11), and, as ABC quotes it, asks practitioners to consider physical safety "particularly if you have experienced family violence, stalking or harassment" (F-34).
  - We assess this with moderate confidence: nothing public says whether the data has been used or published.
- **Nothing public explains how it happened or who did it.** The department says only that a vulnerability was identified and remediated. No source attributes the incident, reports a claim of responsibility, or links it to this week's attacks on Australian companies. ABC News on 12 December lists it among a wave of attacks on Australian businesses and governments, but draws no link (F-02, F-26, F-33, F-43).
- **Some reporting goes further than the statement.** Outlets report as fact what the department says "may" have happened, describe those affected as Family Court practitioners (or, in one aggregator's headline, as staff), or date the statement to Friday. These differences are listed under Conflicts in reporting, without resolving them.

## What the department has said

- **What happened:** unauthorised access to personal information held in the Family Dispute Resolution (FDR) Register. The department says the incident is contained and the vulnerability identified and remediated, and that its investigation is ongoing (F-01, F-02).
- **The register:** a public-facing register for 2,500 FDR practitioners, including accredited practitioners, applicants, and cancelled and suspended practitioners. It remains in operation (F-03). iTnews describes it as publicly searchable, listing practitioners' details and fees (F-23).
- **Data that may have been accessed:** full name (including any pseudonym), gender, email address, phone number, residential address and date of birth. There is "no evidence at this stage" that proof of identity documents were accessed, and the register holds no financial records or client information (F-04, F-05).
- **Who is affected:** the department is notifying a small cohort it can confirm were affected, and all potentially affected individuals. It gives no number for either group (F-06, F-25).
- **Advice:** everyone on the register should be vigilant about unexpected emails, calls and texts (F-07).
  - The department's email to practitioners, as quoted by the Sydney Morning Herald, also advises them to review their safety arrangements, seek advice from security personnel where appropriate, and report threats or harassment to police (F-12).
  - As quoted by ABC News, it also asks them to consider any physical safety implications of the potential disclosure of their residential address, particularly where they have experienced family violence, stalking or harassment, and suggests advice from their employer or a support service such as IDCare (F-34, F-35).
- **Notifications:** the Office of the Australian Information Commissioner (OAIC) and the Australian Signals Directorate (ASD) (F-08).
- **Date and contact:** the statement is dated 10 December 2026. Enquiries go to fdr.privacyincident@ag.gov.au or the department's contact form (F-09, F-06).

## Who is saying what

Most coverage restates the statement within two hours of the Sydney Morning Herald's exclusive. The table lists what each source adds beyond the statement, and the words it uses for the incident.

<!-- table: wide -->
| Source | First published (UTC) | What it adds to the statement | How it describes the incident | Cards |
|---|---|---|---|---|
| Attorney-General's Department, statement | 10 December (file created about 10:20) | Primary source | "cyber incident", "unauthorised access", "vulnerability" | F-01, F-09 |
| Department's email to practitioners (quoted by SMH, Women's Agenda and ABC News) | Thursday evening, 10 December (AEDT) | Safety warning; advice to review safety arrangements and report threats to police; consider physical safety; IDCare | Not quoted | F-11, F-12, F-34, F-35 |
| Sydney Morning Herald (Amber Schultz), marked Exclusive | 11 December, 00:00; updated 00:23 | Notice sent Thursday evening; the few directly affected phoned; no other area of the department affected; the email's wording | "hacked"; "the hackers accessed"; framed around Family Court practitioners and domestic violence cases | F-10, F-13, F-15, F-17 |
| Guardian (Nick Visser) and its live blog | 10 December, 23:56 (article; modified 01:06 on 11 December) | Unnamed source: affected practitioners are in the single digits | "cyber-attack"; "details accessed included" | F-18, F-19, F-20 |
| ABC News live blog | 11 December, 00:17 (citing SMH); 00:42 (confirmation) | Confirmation received from the department | "cyber attack", "targeted" | F-24 |
| iTnews (Ry Crozier) | 11 December, 00:29 | The register is publicly searchable, with practitioners' details and fees | "breach" | F-23 |
| SBS News | 11 December, 00:36 | Says the statement came "on Friday morning" | "cyber attack"; "hackers gained unauthorised access" | F-21, F-22 |
| Women's Agenda | 11 December, 00:46 | Commentary: addresses can't be reset; the safety burden falls on practitioners | "hacked" | F-29 |
| Capital Brief | 11 December, 01:11 | Calls the findings "preliminary"; places it in a wave of breaches | "unauthorised access" | F-30 |
| Cyber Daily | 11 December, 01:13 | Restates the statement; places it in this week's wave of attacks | "cyber attack" | F-28 |
| Australian Cyber Security Magazine | 11 December, 01:37 | Number affected not disclosed; no perpetrator, vulnerability or link to other incidents disclosed; the Attorney-General spoke on breaches on 9 December | "cyber breach" | F-25, F-26, F-27 |
| GazeWire and MLQ.ai (aggregators) | 11 December, 01:16 (GazeWire); MLQ.ai's time is unreliable | Repeat the Guardian's single-digit figure | "breach", "attackers" | F-32 |
| ABC News (Paige Cockburn), article | 11 December, 04:57 (3:57pm AEDT) | More of the department's email: consider physical safety, "particularly if you have experienced family violence, stalking or harassment"; an apology; IDCare suggested. The Prime Minister would not be drawn on this incident | "cyber attack", "cyber breach"; photo captions say "involving the Family Court" | F-34, F-35, F-36, F-37 |
| InfoHandle Network (house byline; AI-assisted drafting) | 11 December, 01:47 (12:47 PM GMT+11) | Says the searchable register stayed online on Friday for accreditation checks; repeats the OAIC and ASD notification via "legal trade outlets" | "breach"; "hackers gained unauthorised access" | F-40 |
| The Express Gazette (aggregator, citing the Daily Mail) | Not stated | Nothing beyond the statement; its headline says "Exposing Staff Data" while its text describes practitioners | "cyberattack"; "unauthorized access" | F-39 |
| Sydney Morning Herald, later addition to the 11 December exclusive | Not stated (seen on 13 December; the page's update time is unchanged) | A Federal Circuit and Family Court spokesperson: the breach did not affect the court's cases; parties' names and personal details, and case details, were not accessed or disclosed | "breach" | F-42 |
| ABC News (Tasmanian government incident) | 12 December, 07:29 | Mentions the department's breach in a report on a Tasmanian government internal IT incident, as part of a wave of attacks; no link drawn | "hit by a cyber attack"; "breach" | F-43 |

*Sources on the incident, in order of first publication. Times are from each page's own metadata, converted to UTC.*

## Timeline

Who reported what, and when. Times are UTC (AEDT is UTC+11); a row without a time gives only the date the source states. Publication times are when a source published, not necessarily when the event happened.

<!-- table: wide -->
| When (UTC) | Who | What was reported or done | Cards |
|---|---|---|---|
| 9 December | Attorney-General Michelle Rowland (reported by ACSM) | Speaks about timely breach notification, protecting personal information and privacy reform | F-27 |
| 10 December, about 10:20 | Attorney-General's Department | Statement file created (file metadata); last modified on the web server at 10:27 | F-09 |
| 10 December | Attorney-General's Department | Statement published, dated 10 December 2026 | F-09 |
| 10 December, Thursday evening AEDT | Attorney-General's Department (reported by SMH) | Practitioners notified by email; the few directly affected phoned | F-10, F-11 |
| 10 December, 23:56 | Guardian | Article first published; not known whether its AGD paragraphs were in the first version | F-20 |
| 11 December, 00:00 | Sydney Morning Herald | Exclusive published; updated at 00:23 | F-17 |
| 11 December, 00:17 | ABC News | Live blog reports the incident, citing SMH | F-24 |
| 11 December, 00:29 | iTnews | Article published | F-23 |
| 11 December, 00:36 | SBS News | Article published | F-21 |
| 11 December, 00:42 | ABC News | Confirmation received from the department | F-24 |
| 11 December, 00:46 | Women's Agenda | Commentary published | F-29 |
| 11 December, 00:54 | Guardian live blog | Opens with the incident and the single-digit figure | F-18 |
| 11 December, 01:11 | Capital Brief | Briefing published | F-30 |
| 11 December, 01:13 | Cyber Daily | Article published | F-28 |
| 11 December, 01:16 | GazeWire | Aggregated report published | F-32 |
| 11 December, 01:37 | Australian Cyber Security Magazine | Article published | F-25 |
| 11 December, 01:45 | This report | Sources last checked: no attribution, claim of responsibility or technical detail found | F-33 |
| 11 December, 01:47 | InfoHandle Network | AI-assisted article; says the register remained online on Friday | F-40 |
| 11 December, 04:57 | ABC News (Paige Cockburn) | Article quotes more of the department's email, its apology and the IDCare referral | F-34, F-35 |
| 11 December, about 21:20 | This report (review 3) | Sources re-checked: no attribution, claim of responsibility, figure for those affected, or OAIC, ASD or peak-body statement found; the department's statement page wasn't re-read | F-38 |
| 12 December, about 08:00 | This report (review 4) | Sources re-checked: nothing new from the department, OAIC, ASD or peak bodies found; the department's statement page couldn't be fetched | F-41 |
| 12 December, 07:29 | ABC News | Reports a Tasmanian government internal IT incident; mentions the department's breach among a wave of attacks | F-43 |
| 13 December, about 02:30 | This report (review 5) | Sources re-checked: the Sydney Morning Herald's article now carries a court spokesperson's statement; nothing new from the department, OAIC, ASD or peak bodies found; the department's statement page not checked | F-42, F-44 |

*Timeline of reporting, oldest first. Updated at each review.*

## Conflicts in reporting

Where reporting differs from the department's statement, or sources differ from each other. Each is recorded, not resolved.

<!-- table: wide -->
| Question | The department's statement | Other reporting | Cards |
|---|---|---|---|
| When was the statement issued? | Dated 10 December 2026 (a Thursday) | SBS: "on Friday morning". Guardian: the department "confirmed a cyber incident on Friday". ACSM: issued on 10 December | F-09, F-21, F-20 |
| Was the data accessed? | "may have been accessed" | SMH: "The hackers accessed…". Guardian: "Details accessed included…". SBS: "hackers gained unauthorised access" | F-04, F-13, F-19, F-22 |
| Which data? | Full name (including pseudonyms), gender, email address, phone number, residential address, date of birth | SMH: names and pseudonyms, date of birth, addresses, phone numbers (no gender or email). Guardian: names, emails, phone numbers, addresses (no date of birth or gender) | F-04, F-13, F-19 |
| Proof of identity documents | "no evidence at this stage" that they were accessed | SMH: "no proof of identity documents were accessed" | F-05, F-14 |
| How many people are affected? | A "small cohort" confirmed, plus "all potentially affected individuals"; no number | SMH: "small", and phoned. Guardian's unnamed source: single digits. ACSM: total not disclosed | F-06, F-10, F-18, F-25 |
| Who is on the register? | 2,500 practitioners, including accredited practitioners, applicants, and cancelled and suspended practitioners | SMH: "2500 accredited practitioners". ABC News (12 December): "2,500 legal practitioners" | F-03, F-14, F-43 |
| Whose system, and who is affected? | The department's FDR Register; FDR practitioners | SMH headline: "family court practitioners, domestic violence cases"; SMH page title: "Michelle Rowland's federal office hacked". Guardian: "The attorney general's office said…". ABC photo captions: "a cyber breach involving the Family Court"; "Those working within the Family Court". Express Gazette headline: "Exposing Staff Data" (its text describes practitioners) | F-15, F-20, F-36, F-39 |
| Were other areas of the department affected? | Not addressed | SMH: "The breach did not affect other areas of the department" | F-10 |
| Is the register online? | Not addressed in the 10 December statement as last read | InfoHandle (AI-assisted): the searchable register "remained online on Friday" for accreditation checks; no other source we read reports it | F-40 |
| How firm are the findings? | "Based on the current investigation" | Capital Brief: "Preliminary investigations indicate" | F-04, F-30 |

*Conflicts in reporting, recorded without a judgement on which is right.*

## What we don't know

- **How it happened:** what the vulnerability was, when access began and ended, how it was detected, and whether it was in the register application or elsewhere (F-02).
- **Who did it, and why:** no attribution, claim of responsibility or report of the data being posted or sold. We didn't search leak sites or criminal forums (F-26, F-33).
- **How many people:** neither the confirmed nor the potentially affected group has a number from the department; whether "potentially affected" means everyone on the register is unclear (F-06, F-18).
- **What was already public:** iTnews says the register is publicly searchable, but no source says which of the accessed fields were public. Residential address and date of birth are the fields that matter most for safety (F-23).
- **Proof of identity documents:** the statement says there is no evidence "at this stage" that they were accessed, but not where they are held (F-05).
- **A link to this week's attacks:** none is reported. Queensland's separate justice department incident, and on 12 December a Tasmanian government internal IT incident, are reported alongside, with no link drawn (F-26, F-28, F-31, F-43).
- **Family law case data:** the court's spokesperson says parties' details and case details were not accessed or disclosed; the department's statement doesn't address case data, because the register holds no client information (F-42, F-05).
- **What would change this assessment:** an updated statement, a figure for those affected, a claim of responsibility or published data, or a statement from the OAIC or ASD.

## What to do

- **If you are, employ or support FDR practitioners:** pass on the department's safety advice: review safety arrangements, seek advice from security personnel where appropriate, and report threats or harassment to police (F-12). The email also points to IDCare, Australia's national cyber incident support service (F-35).
- **Treat unexpected contact about the incident with caution.** The department urges vigilance about unexpected emails, calls and texts (F-07). Publicised breaches are often followed by messages that impersonate the organisation, so check any message about this incident against the department's published contact, fdr.privacyincident@ag.gov.au, before acting on it (F-06).
- **Watch for:** an updated statement from the department, a figure for those affected, any claim of responsibility or published data, and statements from the OAIC or ASD. These will be checked at each review.

## Sources

- **ABC News**, *Cyber attacks live: Albanese speaks as Attorney-General's Department targeted*. https://www.abc.net.au/news/2026-12-11/cyber-attacks-woolworths-bunnings-latest/107487496
- **ABC News**, *Safety risks flagged for family lawyers after attorney-general cyber attack*. https://www.abc.net.au/news/2026-12-11/australian-attorney-general-department-hit-by-cyber-attack/107489054
- **ABC News**, *Tasmanian Government says no personal data has been compromised in hack of an 'internal IT system' (12 December 2026)*. https://www.abc.net.au/news/2026-12-12/tasmanian-government-cyber-attack/107493074
- **Attorney-General's Department**, *Family Dispute Resolution Register Cyber Security Incident Statement (web page)*. https://www.ag.gov.au/about-us/publications/family-dispute-resolution-register-cyber-security-incident-statement
- **Attorney-General's Department**, *Family Dispute Resolution Register cyber security incident statement (document dated 10 December 2026, linked from the web page)*. https://www.ag.gov.au/about-us/publications/family-dispute-resolution-register-cyber-security-incident-statement
- **Australian Cyber Security Magazine**, *Attorney-General's Department Confirms Cyber Breach of Family Dispute Resolution Register*. https://australiancybersecuritymagazine.com.au/attorney-generals-department-confirms-cyber-breach-of-family-dispute-resolution-register/
- **Capital Brief**, *Attorney-General's Department investigates unauthorised access to personal data*. https://www.capitalbrief.com/briefing/attorney-generals-department-investigates-unauthorised-access-to-personal-data-23c81714-abed-4101-85f1-b6f10e435c86/
- **Cyber Daily**, *Federal A-G's Department hit by cyber attack*. https://www.cyberdaily.au/security/14568-federal-a-g-s-department-hit-by-cyber-attack
- **GazeWire**, *Australian hacking crisis reaches government register as Woolworths stays offline*. https://gazewire.com/technology-innovation/cybersecurity/australian-hacking-crisis-reaches-government-register-as-woolworths-stays-offline
- **InfoHandle Network**, *Attorney-General's Department Breach Hits Family Dispute Register, Sparking Safety Warnings*. https://infohandle.net/2026/12/11/ag-department-fdr-register-cyber-breach/
- **MLQ.ai**, *Australian Attorney-General's Department and Bunnings hit as cyberattack wave widens past 15 firms*. https://mlq.ai/news/australian-attorney-generals-department-and-bunnings-hit-as-cyberattack-wave-widens-past-15-firms/
- **SBS News**, *Attorney-general's department hit by cyber attack, prompting warning over personal details*. https://www.sbs.com.au/news/article/attorney-generals-department-hit-by-cyber-attack-prompting-warning-over-personal-details/8u1s93vd0
- **The Express Gazette**, *Australian Attorney-General's Department Hit by Cyberattack, Exposing Staff Data*. https://www.express-gazette.com/us-politics/australian-attorney-general-s-department-hit-by-cyberattack-exposing-staff-data-270378
- **The Guardian**, *Australian attorney general's department hit by cyber-attack as Woolworths remains offline*. https://www.theguardian.com/technology/2026/dec/11/australia-cyber-attacks-attorney-general-department-hack-woolworths-offline
- **The Sydney Morning Herald**, *AG's department hacked, safety warning for family court practitioners, domestic violence cases*. https://www.smh.com.au/national/ag-s-department-hacked-safety-warning-for-family-court-domestic-violence-cases-20261211-p61lnq.html
- **Women's Agenda**, *'Review safety arrangements': Family law workers warned after Attorney General's Department hacked*. https://womensagenda.com.au/latest/eds-blog/review-safety-arrangements-family-law-workers-warned-after-attorney-generals-department-hacked/
- **iTnews**, *A-G's Dept reveals breach of practitioner register*. https://www.itnews.com.au/news/a-gs-dept-reveals-breach-of-practitioner-register-631056

Source list as of 02:30 UTC on 13 December 2026. Not every source is re-read at each review.

## Appendix: evidence

Each point the report rests on, with its source. Points marked *analyst note* are the report authors' own synthesis.

- **F-01**: AGD is responding to a cyber incident involving unauthorised access to personal information in the FDR Register (Attorney-General's Department, Statement, para 1)
- **F-02**: AGD: incident contained and vulnerability identified and remediated; investigation ongoing (Attorney-General's Department, Statement, para 2)
- **F-03**: The FDR Register is public facing, covers 2,500 practitioners (including applicants, cancelled and suspended), and remains in operation (Attorney-General's Department, Statement, para 3)
- **F-04**: AGD: name and pseudonym, gender, email, phone, residential address and date of birth may have been accessed (Attorney-General's Department, Statement, para 4)
- **F-05**: AGD: no evidence 'at this stage' of proof of identity documents being accessed; no financial or client data on the register (Attorney-General's Department, Statement, para 4)
- **F-06**: AGD is notifying a small confirmed cohort and all potentially affected individuals (Attorney-General's Department, Statement, para 5)
- **F-07**: AGD urges everyone on the register to be vigilant about unexpected emails, calls and texts (Attorney-General's Department, Statement, para 6)
- **F-08**: AGD has notified the OAIC and the Australian Signals Directorate (Attorney-General's Department, Statement, para 7)
- **F-09**: The statement is dated 10 December 2026; its file was created at about 10:20 UTC that day (Attorney-General's Department, Statement page)
- **F-10**: SMH: practitioners were notified on Thursday evening; the few directly affected were phoned; no other area of the department was affected (The Sydney Morning Herald, article)
- **F-11**: Department's email to practitioners: disclosure of a residential address may raise particular safety concerns given family law work (The Sydney Morning Herald, article (quoting the department's email))
- **F-12**: Department's email advises practitioners to review safety arrangements, seek security advice and report threats to police (The Sydney Morning Herald, article)
- **F-13**: SMH: 'the hackers accessed' names and pseudonyms, date of birth, addresses and phone numbers (The Sydney Morning Herald, article)
- **F-14**: SMH: 'a small number of the 2500 accredited practitioners' were affected, and 'no proof of identity documents were accessed' (The Sydney Morning Herald, article)
- **F-15**: SMH frames it as a Family Court and domestic violence safety story; its page title says Michelle Rowland's federal office was hacked (The Sydney Morning Herald, headline and page title)
- **F-17**: SMH first published at 11:00 AEDT (00:00 UTC) on 11 December, updated at 11:23 AEDT (The Sydney Morning Herald, byline)
- **F-18**: Guardian: a source says the number of practitioners affected is in the single digits (The Guardian, article)
- **F-19**: Guardian: 'details accessed included' names, emails, phone numbers and addresses (The Guardian, article)
- **F-20**: Guardian attributes containment to 'the attorney general's office', and the confirmation to Friday (The Guardian, article)
- **F-21**: SBS: the department's statement came 'on Friday morning' (SBS News, article)
- **F-22**: SBS: hackers gained unauthorised access to the register (SBS News, article)
- **F-23**: iTnews: the register is publicly searchable, with practitioners' details and fees (iTnews, article)
- **F-24**: ABC live blog: first reported the incident at 11:17 AEDT, citing SMH, then confirmed it with the department at 11:42 AEDT (ABC News, live blog, 11:17 AEDT)
- **F-25**: ACSM: the total number of people whose information was accessed hasn't been disclosed (Australian Cyber Security Magazine, article)
- **F-26**: ACSM: no perpetrator, vulnerability details or link to other recent incidents have been disclosed (Australian Cyber Security Magazine, article)
- **F-27**: ACSM: the Attorney-General spoke about breach notification and privacy reform on 9 December, the day before (Australian Cyber Security Magazine, article)
- **F-28**: Cyber Daily places the incident in this week's wave of attacks on Australian organisations (Cyber Daily, article)
- **F-29**: Women's Agenda: home addresses can't be reset, and the safety burden falls on the people whose data was taken (Women's Agenda, article)
- **F-30**: Capital Brief restates the statement as 'preliminary investigations' and part of a wave of breaches (Capital Brief, briefing)
- **F-31**: Separate incident: Queensland says a malicious actor may have obtained information from its justice department (The Guardian, article)
- **F-32**: Aggregators repeat the Guardian's single-digit figure; MLQ.ai's timestamp is later than our collection time (GazeWire, article)
- **F-33**: No claim of responsibility, leak listing or technical detail found in public reporting as at 01:45 UTC on 11 December (analyst note)
- **F-34**: ABC (Paige Cockburn, 3:57pm AEDT on 11 December): the department's email asks practitioners to consider physical safety implications of the potential disclosure of their residential address, particularly if they have experienced family violence, stalking or harassment, and apologises (ABC News, article)
- **F-35**: ABC: the department's email suggests practitioners seek advice from their employer or a support service such as IDCare (ABC News, article)
- **F-36**: ABC photo captions describe a cyber breach "involving the Family Court" and warn "those working within the Family Court"; the department's statement concerns its FDR Register (ABC News, photo caption)
- **F-37**: Prime Minister Albanese would not be drawn on this incident specifically, saying he was concerned about any breach (ABC News, article)
- **F-38**: No claim of responsibility, leak listing, figure for those affected, or statement from the OAIC, ASD, Law Council or Resolution Institute found in public reporting as at about 21:20 UTC on 11 December (analyst note)
- **F-39**: Express Gazette headline says "Exposing Staff Data"; its text describes practitioners' details, as the department does (The Express Gazette, headline)
- **F-40**: InfoHandle (AI-assisted house byline, 11 December): says the searchable register remained online on Friday for accreditation checks; relays that the OAIC and ASD were notified (InfoHandle Network, article)
- **F-41**: Review 4: no new statement from the department, OAIC, ASD or peak bodies found; the department's page was not re-read (fetch blocked); a search-engine summary's claim that the register is offline until 15 December is unverified and left out (analyst note)
- **F-42**: A Federal Circuit and Family Court spokesperson told the SMH the breach did not affect the court's cases: names and personal details of parties to family law cases were not accessed or disclosed, nor were case details (The Sydney Morning Herald, article)
- **F-43**: ABC (12 December, 6:29pm AEDT) places the department's breach in a wave of attacks on Australian businesses and governments, alongside a Tasmanian government internal IT incident; it describes the register as holding information on 2,500 "legal practitioners" (ABC News, article)
- **F-44**: Analyst note, review 5 (13 December 2026, about 03:00 UTC): no new statement found from the department, the OAIC, ASD or peak bodies (analyst note)
