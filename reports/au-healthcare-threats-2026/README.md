# Threats to Australian healthcare providers in 2026: phishing, business email compromise and data extortion

**DRAFT** · **TLP:CLEAR** · Audience: executives, SOC analysts, threat hunters, detection engineers and incident responders · Information current as of 06:04 UTC on 14 December 2026

This is a draft. It may change as reporting develops and after review.

Built with [Report Builder](https://github.com/hmoodie-gif/report-builder) and [Freki](https://github.com/torin-cyber-group/freki-public).

Every network indicator in this report is defanged. Card numbers such as F-09 refer to the evidence appendix at the end, which gives the source of each point.

## Contents

- [Bottom line](#bottom-line)
- [Key judgements](#key-judgements)
- [Scope and sources](#scope-and-sources)
- [2026 in numbers](#2026-in-numbers)
- [Data extortion: the 2027 Dataleaks campaign](#data-extortion-the-2027-dataleaks-campaign)
- [Impersonating IT support](#impersonating-it-support)
- [Ransomware](#ransomware)
- [Phishing and business email compromise](#phishing-and-business-email-compromise)
- [ATT&CK techniques seen](#attck-techniques-seen)
- [What to hunt for](#what-to-hunt-for)
- [What to do](#what-to-do)
- [Conflicts in reporting](#conflicts-in-reporting)
- [What we don't know](#what-we-dont-know)
- [Appendix: indicators of compromise](#appendix-indicators-of-compromise)
- [Sources](#sources)
- [Appendix: evidence](#appendix-evidence)

## Bottom line

Australian healthcare providers faced three overlapping threats in 2026: data-theft extortion that begins with a call to staff, ransomware run by affiliates who log in with stolen credentials, and phishing that turns one practice's mailbox against everyone it writes to. Health service providers made more data breach notifications to the OAIC than any other sector in the first half of 2026 (F-08), and ASD counts health care among the three sectors most affected by ransomware (F-02).

The most urgent activity is the **2027 Dataleaks** extortion campaign. Since 6 December 2026 it has named at least nine Australian health and aged care providers (F-16, F-27). On 13 December Monash IVF said its stolen data had been published online with data from other Australian organisations (F-26). Two research firms link the group's infrastructure to Silent Ransom Group, which poses as IT support to get staff to install remote access tools (F-23, F-30).

Separately, ASD's ACSC issued a critical alert on 10 December about attackers posing as IT support on Microsoft Teams, some reaching data theft in under 10 minutes. ASD says that activity is separate from the incidents in the media (F-13, F-14). Indicators for hunting are in the appendix; most of them are short-lived, so the behavioural hunts in [What to hunt for](#what-to-hunt-for) matter more.

## Key judgements

- **Health providers are among the most targeted Australian sectors in 2026 (high confidence).** They lead OAIC notifications for January to June 2026 (149, of which 72 were malicious or criminal attacks) and are the most frequently reporting non-government sector to ASD's ACSC (F-08, F-01). ASD also counts health care among the three sectors most affected by ransomware (F-02).
- **The 2027 Dataleaks campaign is likely to keep adding Australian health victims in the coming weeks (moderate confidence).** Its victim count grew from 18 on 9 December to 23 on 11 December, deadlines have passed and data has been published (F-46, F-25, F-19, F-26).
- **Social engineering of staff, rather than a software flaw, is the most likely way into that campaign's victims (moderate confidence).** Monash IVF reports a social engineering attempt and a separate website vulnerability (F-24). NSB Cyber describes IT-support phone pretexts (F-22). No other listed provider has said how it was breached.
- **The link to Silent Ransom Group rests on shared infrastructure that we know only through media reporting (low to moderate confidence).** We found no DomainTools or NSB Cyber publication to check (F-23, F-31).
- **Phishing and BEC against smaller providers spread through trusted relationships (moderate confidence).** Compromised dental practice mailboxes pass SPF, DKIM and DMARC (F-38), and one hijacked business account reached Victorian and NSW hospital networks (F-43). Each rests on a single source.
- **Behaviour is a better basis for hunting than indicators (high confidence).** The dental campaign uses a new domain for each wave, leak sites sit on fast-flux residential addresses, the ACSC's INC Ransom advisory publishes no atomic indicators, and the tools installed are legitimate remote access software (F-40, F-31, F-12, F-13, F-39).

## Scope and sources

This report covers threats to Australian healthcare providers (hospitals, clinics, pathology and imaging, fertility, aged care, mental health and dental) reported from January to 14 December 2026. It uses public sources only. We did not visit leak sites or criminal forums, and did not look for or access stolen data: the National Office of Cyber Security has said doing so can be an offence, and Monash IVF holds an interim injunction (F-26).

**Not checked:**
- The OAIC's media release and NDB dashboard refused our automated request (HTTP 403). OAIC figures here come from techpartner.news (F-08) and ASD's annual report (F-03).
- The DataBreaches report on GO2 Health, a Brisbane clinic whose mailbox was reportedly phished (HTTP 403). Not used.
- Monash IVF's ASX announcements and statement page. We relied on a summary by StockWire X (F-26) and on iTnews (F-24).
- Bloomberg's 13 December report (HTTP 403) and the ironsights breach tracker (HTTP 429).
- No DomainTools or NSB Cyber publication on 2027 Dataleaks was found.

**Source reliability.** ASD and the ACSC are primary. Victim statements reach us through the ABC, Cyber Daily and iTnews. The dental campaign advisory is a community source run by an affected practice (F-37), and the BEC case is a vendor's anonymised case study (F-43). Extortion group claims are reported as claims only.

## 2026 in numbers

| Measure | Figure | Period | Source | Cards |
|---|---|---|---|---|
| OAIC notifications from health service providers | 149, the most of any sector: 72 malicious or criminal attacks, 62 human error | January to June 2026 | OAIC, via techpartner.news | F-08 |
| All OAIC notifications | 667 (662 in the previous half) | January to June 2026 | OAIC, via techpartner.news | F-08 |
| Malicious or criminal notifications from the health sector | 64 (405 across all sectors) | July to December 2025 | ASD, citing the OAIC | F-03 |
| Incidents reported to ASD's ACSC by Health Care and Social Assistance | 7%, the most of any non-government sector | FY2025–26 | ASD | F-01 |
| Ransomware incidents ASD's ACSC responded to | 139; health care in the top three sectors; extensive incidents up from 16 to 24 | FY2025–26 | ASD | F-02 |
| INC Ransom incidents the ACSC responded to in Australia | 11, mostly professional services and health care | July 2024 to December 2025 | ACSC | F-09 |
| Phishing as an initial access technique | Most observed technique (39% of incidents in Figure 8) | FY2025–26 | ASD | F-04 |
| Data breach incidents recorded by ASD's ACSC | 98, up 66% | FY2025–26 | ASD | F-07 |

## Data extortion: the 2027 Dataleaks campaign

2027 Dataleaks made its first leak post on 6 December 2026, on a site hosted on the open web rather than Tor (F-16). Its count of victims grew quickly: 18 on 9 December, 21 on 10 December (at least 13 Australian, including 10 health or aged care providers, two law firms and a brokerage) and 23 on 11 December (F-46, F-19, F-25). The group steals data and threatens to publish it rather than encrypting systems (F-27). On 13 December Monash IVF said its stolen data had been published alongside data from several other Australian organisations, and that it had obtained an interim injunction from the Supreme Court of NSW (F-26).

| Organisation | Type | What the organisation has said | What the group claims (unverified) | Cards |
|---|---|---|---|---|
| Monash IVF | Fertility | Access through a social engineering attempt and, separately, a website vulnerability, 1 to 2 December. Data may include Medicare numbers and bank details. Data published 13 December; interim injunction obtained | 18,395 client IDs | F-24, F-20, F-26 |
| Regis Healthcare | Aged care | Incident on 1 December; limited employee, resident and visitor data; no resident clinical information found affected | Listed | F-18, F-21 |
| Estia Health | Aged care | An external party gained unauthorised access; residents and families warned about unexpected calls, emails, texts and WhatsApp messages | About 15,000 files; listed 6 December | F-17, F-46, F-16 |
| Mind Australia | Mental health | Investigating claims made online; reported to the ACSC; notifying the OAIC as a precaution | Listed | F-25 |
| Cabrini Health Australia | Private hospitals | Issued a statement without confirming the claims | More than 178,500 historical hospital visit logs | F-21 |
| Albury Wodonga Health | Public health service | Issued a statement without confirming the claims | 162,755 pathology rows across 16,492 patient IDs | F-21 |
| ForHealth Group | Primary care network | Issued a statement without confirming the claims | 111,664 centre and patient ID pairs | F-21 |
| Latrobe Community Health Service | Community health | Issued a statement without confirming the claims | Listed | F-21, F-27 |
| 4Cyte Pathology | Pathology | No statement reported by the ABC | More than 46,700 laboratory and patient test entries | F-21 |
| Everlight Radiology | Teleradiology | No statement reported by the ABC | Listed | F-21 |

**How the group gets in.** Only Monash IVF has described its entry points, and it has not said what form the social engineering took or whether one attacker used both routes (F-24). NSB Cyber says the attacker uses basic social engineering, often posing as IT support on a phone call (F-22). That matches Silent Ransom Group's known method of callback phishing and voice calls impersonating IT support (F-30, F-28). GuidePoint's review of leaked SRG chats found the group's email channel had stalled by mid-2026 and that it added human-centred methods instead (F-33).

**Who is behind it.** NSB Cyber and DomainTools say the 2027 Dataleaks site shares a rotating pool of compromised addresses with an SRG leak site (F-23). Resecurity has documented SRG hiding its leak sites behind fast-flux DNS on residential and mobile addresses (F-31), which fits that finding, and lists healthcare among SRG's targets alongside law firms (F-29). GuidePoint's leaked chats show SRG planning a rebrand to "Sleepless Threat", not 2027 Dataleaks (F-32). Shared infrastructure suggests a common operator but does not show who carried out the Australian intrusions.

**What patients and staff may see next.** Estia Health and Monash IVF have both warned people to expect unexpected calls, emails and texts claiming to be from them (F-17, F-49). Published health and identity data is likely to be used in follow-on scams aimed at patients and staff.

## Impersonating IT support

ASD's ACSC has seen attackers pose as IT support through Microsoft Teams and talk employees into installing legitimate remote access tools; some incidents went from first contact to data theft in under 10 minutes (F-13). ASD says this activity is separate from the major incidents in the media (F-14), so it should not be read as confirmation of how 2027 Dataleaks operates.

The same pattern appears in other reporting. ASD's annual report describes Scattered Spider calling help desks to reset passwords and transfer MFA tokens (F-05), and SRG is known for callback phishing and voice calls as IT support (F-30). In the dental campaign, the payload is ScreenConnect, a legitimate remote support product (F-39). For a healthcare provider, any unrequested contact from "IT" that ends in a software install or a password or MFA reset should be treated as an attack until verified.

## Ransomware

**INC Ransom** is the ransomware operation most clearly tied to Australian health care by government reporting. The ACSC has seen its affiliates target Australian health care entities with compromised accounts since January 2025, and handled 11 INC incidents in Australia from July 2024 to December 2025, mostly in professional services and health care (F-09).
- **Initial access:** spear-phishing, unpatched internet-facing devices, and credentials bought from initial access brokers (F-10). Affiliates log in to VPN gateways that lack MFA, often with legacy or service accounts (F-11).
- **On the network:** new administrator accounts, vulnerable drivers to escalate privileges (BYOVD), and NetScan, 7-Zip and FileZilla brought in for reconnaissance and staging (F-11).
- **Exfiltration:** data compressed with 7-Zip or WinRAR and sent out with rclone (F-10).
- **Indicators:** the advisory publishes ATT&CK techniques only and asks defenders to hunt on behaviour (F-12).

**Other groups.** Rhysida listed SIA Medical Centre, a group of Melbourne clinics, on 12 August 2026; SIA confirmed unauthorised access to part of its systems (F-35). DragonForce claimed a breach of an unnamed Australian healthcare software provider on 24 March 2026; we have not confirmed it (F-36). A breach at a shared software provider could reach many clinics at once.

## Phishing and business email compromise

Phishing was the most observed initial access technique in incidents ASD's ACSC handled in FY2025–26 (F-04). The cases below show how it reaches health providers.

**Dental practices (July to August 2026).** A community advisory issued by an affected Victorian practice describes two campaigns (F-37):
- **Campaign A** spreads from hijacked practice mailboxes. Messages read "[Practice name] shared a file with you", carry one link, ask the reader to open it on a Windows computer and hide recipients in BCC (F-41). Because they come from real accounts, they pass SPF, DKIM and DMARC (F-38). The link installs ScreenConnect for unattended access, twice, reporting to two servers (F-39). A new .vu domain was used for each wave, and the kit shows a decoy page to link scanners (F-40, F-41).
- **Campaign B** (from 7 August) impersonates Services Australia, asks practices to re-link PRODA to HPOS, and harvests the login (F-42). The advisory notes that a stolen PRODA login exposes HPOS, including Medicare claiming and patient records (F-47).

**A hijacked supplier mailbox (March 2026).** In an anonymised case study, an attacker passed SMS-based MFA on a Microsoft 365 account, waited eight days, then sent 607 phishing emails in 48 minutes, each a fraudulent payment request that appeared to come from a known business contact (F-48). Recipients included Victorian and NSW hospital networks, a national cancer treatment centre and a forensic mental health organisation (F-43, F-44). The attacker hid replies with an inbox rule named "." and deleted each sent copy (F-44).

**Look-alike domains.** In December 2025 ASD's ACSC found a BEC campaign using over 400 look-alike domains rather than compromised accounts (F-06). It targeted construction companies, but the method transfers directly to health suppliers and billing.

## ATT&CK techniques seen

| Technique | ID | Where it was seen | Cards |
|---|---|---|---|
| Phishing: Spearphishing Link | T1566.002 | Dental campaigns A and B; INC Ransom initial access | F-41, F-42, F-10 |
| Phishing: Spearphishing Voice | T1566.004 | Fake IT support calls and Teams chats; SRG; 2027 Dataleaks (NSB Cyber) | F-13, F-30, F-22 |
| Internal Spearphishing | T1534 | Lures sent from hijacked practice mailboxes to their contacts | F-38 |
| Valid Accounts | T1078 | INC Ransom affiliates; the hijacked supplier mailbox | F-11, F-44 |
| External Remote Services | T1133 | INC Ransom logins to VPN gateways without MFA | F-11 |
| Exploit Public-Facing Application | T1190 | Monash IVF website vulnerability; INC Ransom | F-24, F-10 |
| Remote Access Software | T1219 | ScreenConnect in dental campaign A; tools installed after fake IT calls | F-39, F-13 |
| Create Account | T1136 | INC Ransom administrator accounts | F-11 |
| Exploitation for Privilege Escalation | T1068 | INC Ransom BYOVD | F-11 |
| Email Hiding Rules | T1564.008 | Inbox rule named "." in the BEC case | F-44 |
| Archive Collected Data | T1560 | 7-Zip and WinRAR (INC Ransom) | F-10 |
| Exfiltration Over Web Service | T1567 | rclone (INC Ransom) | F-10 |
| Financial Theft | T1657 | Fake payment requests in the BEC case | F-48 |

## What to hunt for

These hunts rest on behaviour that the sources describe. Tune them to your own environment; several match routine IT work.

| Hunt | Data source | What to look for | Cards |
|---|---|---|---|
| Remote access tools nobody asked for | EDR, software inventory | New installs of ScreenConnect, AnyDesk, Quick Assist or similar shortly after an inbound call or Teams chat. ScreenConnect agents that report to a relay your IT provider does not use, and outbound port 8041 to anything other than screenconnect[.]com | F-13, F-39 |
| External "IT support" in Teams | Microsoft 365 audit log, Teams logs | First-time chats or calls from external tenants with help desk style names, followed by a remote tool install or sign-in from a new device | F-13, F-15 |
| Bulk downloads | Microsoft 365 audit log (SharePoint and OneDrive file downloads and syncs) | A spike in downloads from one account, especially during or after a remote support session | F-15, F-13 |
| Hidden inbox rules | Exchange Online audit log (New-InboxRule, Set-InboxRule) | Rules with blank or one-character names that mark as read, move or delete, or that match words such as "Approved", "invoice" or "payment" | F-44 |
| Send then delete | Exchange Online audit log | Bursts of sent mail followed by deletions from Sent Items in the same session | F-44 |
| Sign-ins that beat SMS MFA | Entra ID sign-in logs | A failed then successful sign-in seconds apart from a new country or hosting provider, then browser access to mail | F-44, F-45 |
| File-share lures from known contacts | Email gateway | Subject "[Practice name] shared a file with you", a single link, BCC recipients, links to .vu or newly registered domains | F-40, F-41 |
| PRODA and HPOS lures | Email gateway | Subject "Re-link your PRODA account to continue using HPOS services" with links that do not end in .gov.au | F-42 |
| VPN logins without MFA and new admin accounts | VPN, Active Directory | Legacy or service accounts logging in to VPN, followed by new privileged accounts | F-11 |
| Staging and exfiltration tools | EDR, proxy | rclone, 7-Zip, WinRAR, NetScan or FileZilla on servers where they are not normally used | F-10, F-11 |
| Look-alike domains | Domain monitoring | New registrations combining your name with "it", "helpdesk" or "support", or imitating your suppliers | F-28, F-06 |

Draft Google SecOps rules for these hunts are in the report's SecOps-hunting folder (AU_HEALTHCARE_THREATS_2026_behaviour_hunts.yaral), next to the indicator lookup rule. They have not been tested against live data. Field mappings for inbox rules, email links and Teams events differ between parsers, the volume thresholds are placeholders, and the ScreenConnect rule needs your provider's relay added to its allow list. Run them as manual hunts before enabling alerts.

## What to do

Our recommendations, in order of urgency. Where ASD's ACSC gives the advice, it is cited.

1. **Brief everyone who answers a phone or Teams, including reception, clinical and service desk staff.** IT support will not ask you to install software or approve an MFA prompt during an unexpected call or chat. ASD's ACSC advises independent verification of every unexpected remote support request (F-15).
2. **Restrict remote access tools** to an approved list and approved devices, and alert on new installs (F-15, F-39).
3. **Review Microsoft Teams external access** and limit it to the organisations you work with (F-15).
4. **Replace SMS codes with phishing-resistant MFA** for email, VPN and remote access, starting with accounts that can approve payments (F-44, F-11).
5. **Alert on new inbox rules** and on sign-ins from countries where you have no staff (F-44).
6. **Patch internet-facing systems and public websites**, including booking and patient portals (F-24, F-10).
7. **Preserve identity provider and Microsoft 365 audit logs** so an investigation can see what was accessed (F-15).
8. **Tell patients and staff what you will never ask for** by phone, text, email or WhatsApp, as Estia Health and Monash IVF have done (F-17, F-49).
9. **Do not search for or download published data** to check whether you are affected. Looking for stolen sensitive data can be an offence, and Monash IVF's data is subject to an interim injunction (F-26).

## Conflicts in reporting

| Question | Reporting | Cards |
|---|---|---|
| How many health providers has 2027 Dataleaks named? | The ABC counted 10 health or aged care providers among 21 organisations on 10 December. UpGuard names nine health organisations. Cyber Daily counted 23 victims overall on 11 December, without a sector breakdown | F-19, F-27, F-25 |
| Is the Teams IT-support activity part of the 2027 Dataleaks campaign? | ASD's ACSC says the Teams activity is separate from the major incidents in the media. NSB Cyber says 2027 Dataleaks also uses IT-support pretexts by phone | F-14, F-22 |
| Who runs 2027 Dataleaks? | NSB Cyber and DomainTools report shared infrastructure with SRG. GuidePoint's leaked SRG chats describe a planned rebrand to "Sleepless Threat", with no mention of 2027 Dataleaks | F-23, F-32 |

We have not resolved these. Each row records what the sources say.

## What we don't know

- How most 2027 Dataleaks victims were breached. Only Monash IVF has described its entry points (F-24).
- Whether the group's data claims are accurate, and how many patients are affected. Most listed organisations have not confirmed the claims (F-21).
- Whether the DragonForce claim against a healthcare software provider is true, and which provider it names (F-36).
- How widely the dental campaigns spread. They rest on one community advisory (F-37).
- The OAIC's figures for July to December 2026, which are not yet published, and the OAIC's own wording for January to June 2026, which we could not read (F-08).

## Appendix: indicators of compromise

All indicators are defanged. Each is as published by its source; we have not visited or tested any of them. Most are short-lived: the dental campaign changed domains for each wave (F-40), and the SRG infrastructure is published as retrospective (F-34). Use them to search past logs, and rely on the hunts above for new activity. The IOC CSV and Google SecOps hunting files carry the domains and IP addresses below; URL paths are listed here for context only.

**Dental campaign A: file-share lures and remote access (July to August 2026)**

| Indicator | Type | Role | Observed | Cards |
|---|---|---|---|---|
| avernix[.]vu (path /access) | domain | Lure | 14 Jul 2026 | F-40 |
| uvanv[.]vu | domain | Lure | Early wave | F-40 |
| xornavo[.]vu (path /file) | domain | Lure | 13 Jul 2026 | F-40 |
| lornica[.]vu (path /dental) | domain | Lure | 16 Jul 2026 | F-40 |
| clientesetupdoc[.]vu (path /access) | domain | Lure | 23 Jul 2026 | F-40 |
| docsecdental[.]vu (path /mesh) | domain | Lure | 23 Jul 2026 | F-40 |
| dytrix[.]vu | domain | Lure | 24 Jul 2026 | F-40 |
| bzlvaka[.]vu (path /access) | domain | Lure | 28 Jul 2026 | F-40 |
| dprvirz[.]vu and doc[.]dprvirz[.]vu | domain | Lure | 31 Jul 2026 | F-40 |
| relay[.]cojeqinvpt[.]online (port 8041) | domain | ScreenConnect relay used by the attacker | 14 Aug 2026 compromise | F-39 |

**Dental campaign B: PRODA and HPOS credential theft (from 7 August 2026)**

| Indicator | Type | Role | Observed | Cards |
|---|---|---|---|---|
| verifications[.]es (path /verification/v333/v3) | domain | Credential harvesting page | 7 Aug 2026 | F-42 |
| ghaspert[.]com | domain | Sender domain | 7 Aug 2026 | F-42 |
| machsselbst[.]com | domain | Sender domain | 7 Aug 2026 | F-42 |

**Hijacked supplier mailbox (BEC case study, March 2026)**

| Indicator | Type | Role | Observed | Cards |
|---|---|---|---|---|
| 162.220.234[.]41 | ipv4 | Failed and successful attacker sign-ins | 18 Mar 2026 | F-45 |
| 204.10.160[.]231 | ipv4 | Attacker mailbox access, inbox rule, deletions | 18 to 26 Mar 2026 | F-45 |

The case study also shows three Australian addresses belonging to the legitimate user and the responders; they are not indicators and are left out (F-45).

**Silent Ransom Group infrastructure (GuidePoint, retrospective)**

GuidePoint published these from leaked SRG chats covering August 2025 to September 2026 (F-32, F-34). They relate to SRG's operations against law firms. None has been reported in an Australian healthcare incident; they are included because researchers link 2027 Dataleaks to SRG (F-23).

| Indicator | Type | Role | Cards |
|---|---|---|---|
| aim6umein3kee[.]com | domain | Primary Rocket.Chat server | F-34 |
| slplsskdj2836v2jjsx[.]com | domain | "Sleepless" Rocket.Chat server (from 2 September 2026) | F-34 |
| sokolovsky-law[.]com | domain | Pretext domain (August to September 2025) | F-34 |
| ominetdata[.]com | domain | Pretext domain (August to September 2025) | F-34 |
| develevenor[.]com | domain | Pretext domain (August to September 2025) | F-34 |
| funconnect[.]com | domain | Pretext domain (August to September 2025) | F-34 |
| 45.32.232[.]133 (port 2895) | ipv4 | RDP host | F-34 |
| 199.217.98[.]21 | ipv4 | SSH server | F-34 |
| 216.203.20[.]157 | ipv4 | SSH server | F-34 |
| 87.251.67[.]222 | ipv4 | Server, role not stated | F-34 |
| 87.251.67[.]223 | ipv4 | Server, role not stated | F-34 |
| 66.179.31[.]122 | ipv4 | RDP host for the brand's social media account | F-34 |

**Left out of the CSV.** GuidePoint's candidate brand domains, whose registration is not confirmed (F-34). The 2027 Dataleaks and SRG leak-site addresses: they sit on rotating residential addresses that make poor blocking indicators (F-31), and visiting them to look for stolen data can be an offence (F-26). The ACSC's INC Ransom advisory publishes no atomic indicators (F-12).

## Sources

- **ABC News**, *Monash IVF hacker threatens to release patient details, amid Australian extortion spree (10 December 2026)*. https://www.abc.net.au/news/2026-12-10/monash-ivf-hacker-threatens-data-release/107484078
- **ACSC, CERT Tonga and NCSC New Zealand**, *INC Ransom Affiliate Model Enabling Targeting of Critical Networks (6 March 2026)*. https://www.cyber.gov.au/about-us/view-all-content/alerts-and-advisories/inc-ransom-affiliate-model-enabling-targeting-of-critical-networks
- **ASD's ACSC**, *Australian businesses targeted with fake IT support calls (critical alert, 10 December 2026)*. https://www.cyber.gov.au/alert/australian-businesses-targeted-with-fake-it-support-calls
- **Australian Signals Directorate**, *Annual Cyber Threat Report 2025–26 (October 2026)*. https://www.cyber.gov.au/sites/default/files/2026-10/Annual%20Cyber%20Threat%20Report%202025-26.pdf
- **Cyber Daily**, *Exclusive: Estia Health, Regis Healthcare investigating data breaches as cyber extortionist lists 8 Aussie healthcare providers (9 December 2026)*. https://www.cyberdaily.au/security/14553-exclusive-estia-health-regis-healthcare-investigating-data-breaches-as-cyber-extortionist-lists-8-aussie-healthcare-providers
- **Cyber Daily**, *Exclusive: SIA Medical Centre confirms it is investigating cyber incident involving patient data (August 2026)*. https://www.cyberdaily.au/security/14058-exclusive-sia-medical-centre-confirms-it-is-investigating-cyber-incident-involving-patient-data
- **Cyber Daily**, *Mind Australia confirms cyber investigation underway in wake of ransomware claims (11 December 2026)*. https://www.cyberdaily.au/security/14565-mind-australia-confirms-cyber-investigation-underway-in-wake-of-ransomware-claims
- **Cyber News Centre**, *31st March 2026 Cyber Update: Ransomware Pressure Builds Across Australian Healthcare*. https://www.cybernewscentre.com/31st-march-2026-cyber-update-ransomware-pressure-builds-across-australian-healthcare/
- **Dental Phish Watch (community advisory)**, *Advisory DPW-2026-001: phishing campaigns targeting Australian dental practices*. https://phishwatch.parkrddental.com.au/
- **Evisent**, *Business email compromise: contained by 6 AM (anonymised case study, March 2026)*. https://www.evisent.com.au/case-study-bec-incident
- **GuidePoint Security**, *Silent Ransom Group Leaked Chats: Key Findings by GRIT (15 October 2026)*. https://www.guidepointsecurity.com/blog/silent-ransom-group-leaked-chats/
- **Resecurity**, *Silent Ransom Group (SRG): Uncovering DNS Fast Flux Infrastructure (June 2026)*. https://www.resecurity.com/blog/article/silent-ransom-group-srg-uncovering-dns-fast-flux-infrastructure
- **StockWire X**, *Monash IVF Obtains Interim Court Order Over Stolen Patient Data (summary of the ASX announcement of 14 December 2026)*. https://stockwirex.com/asx-stock-news/biotech-health/mvf-monash-ivf-group-cyber-security-incident-december-2026/
- **UpGuard**, *Australia's data breach spree: what the incidents have in common (December 2026)*. https://www.upguard.com/blog/australia-data-breach-spree
- **iTnews**, *Monash IVF says hackers used social engineering to copy patient data (December 2026)*. https://www.itnews.com.au/news/monash-ivf-says-social-engineering-helped-hackers-copy-patient-data-630868
- **techpartner.news**, *Large-scale data breaches rise sharply in first half of 2026, OAIC figures show*. https://www.techpartner.news/news/large-scale-data-breaches-rise-sharply-in-first-half-of-2026-oaic-figures-show-629994

Source list as of 06:04 UTC on 14 December 2026. Not every source is re-read at each review.

## Appendix: evidence

Each point the report rests on, with its source. Points marked *analyst note* are the report authors' own synthesis.

- **F-01**: Health Care and Social Assistance was the most frequently reporting non-government sector to ASD's ACSC in FY2025–26 (Australian Signals Directorate, Year in review, Figure 2)
- **F-02**: Health Care remained one of the three sectors most affected by ransomware in FY2025–26; ASD's ACSC responded to 139 ransomware incidents and extensive incidents rose from 16 to 24 (Australian Signals Directorate, Ransomware)
- **F-03**: The health sector made 64 notifications of malicious or criminal breaches to the OAIC between July and December 2025 (Australian Signals Directorate, Highlight 1: OAIC Notifiable Data Breach scheme)
- **F-04**: Phishing was the most observed initial access technique in incidents ASD's ACSC handled in FY2025–26 (Australian Signals Directorate, Analysing incidents using the MITRE ATT&CK framework)
- **F-05**: ASD's ACSC describes help-desk social engineering used to reset passwords and transfer MFA tokens (Scattered Spider case study) (Australian Signals Directorate, Case study 2: Multi-stage social engineering – Scattered Spider)
- **F-06**: ASD's ACSC found a BEC campaign in December 2025 that used over 400 look-alike domains rather than compromised accounts (Australian Signals Directorate, Highlight 8: Disrupting a BEC impersonation campaign)
- **F-07**: Data breach incidents recorded by ASD's ACSC rose 66% in FY2025–26, and Medicare numbers are named among valuable PII (Australian Signals Directorate, Data theft)
- **F-08**: Health service providers made the most notifications to the OAIC in January to June 2026: 149, including 72 malicious or criminal attacks and 62 human error (as reported by techpartner.news) (techpartner.news, article)
- **F-09**: Since January 2025 the ACSC has seen INC Ransom affiliates target Australian health care entities using compromised accounts; 11 INC incidents were handled from July 2024 to December 2025 (ACSC, CERT Tonga and NCSC New Zealand, INC Ransom impact to the Health Care sector)
- **F-10**: INC Ransom affiliates get in through spear-phishing, unpatched internet-facing devices or credentials bought from initial access brokers, and steal data with 7-Zip, WinRAR and rclone (ACSC, CERT Tonga and NCSC New Zealand, Technical details)
- **F-11**: INC Ransom affiliates authenticate to VPN gateways without MFA, create admin accounts, and use BYOVD and NetScan (ACSC ATT&CK appendix) (ACSC, CERT Tonga and NCSC New Zealand, Appendix A)
- **F-12**: The advisory publishes ATT&CK techniques but no hashes, IP addresses or domains; it asks defenders to hunt on behaviour (ACSC, CERT Tonga and NCSC New Zealand, Enhancing detection)
- **F-13**: ASD's ACSC has seen attackers pose as IT support on Microsoft Teams to get staff to install legitimate remote access tools, some reaching data theft in under 10 minutes (ASD's ACSC, alert)
- **F-14**: ASD's ACSC says the fake IT support activity is separate from the major incidents in the media (ASD's ACSC, alert)
- **F-15**: ASD's ACSC recommends independent verification of remote support requests, restricting remote access tools, reviewing Teams external access, and monitoring Microsoft 365 downloads (ASD's ACSC, alert)
- **F-16**: 2027 Dataleaks made its first leak post on 6 December 2026 and listed Estia Health, on a site hosted on the clear web (Cyber Daily, article)
- **F-17**: Estia Health confirmed an external party gained unauthorised access to its systems and warned residents and families about unexpected calls, emails, texts and WhatsApp messages (Cyber Daily, article)
- **F-18**: Regis Healthcare told the ASX an incident on 1 December 2026 affected limited employee, resident and visitor data, with no resident clinical information found affected (Cyber Daily, article)
- **F-19**: ABC: 2027 Dataleaks listed 21 organisations, at least 13 Australian, including 10 health or aged care providers, two law firms and a brokerage (ABC News, article)
- **F-20**: 2027 Dataleaks claimed 18,395 Monash IVF client IDs and set a deadline of 9am AEDT Sunday (13 December) (ABC News, article)
- **F-21**: The ABC lists claims against Everlight Radiology, 4Cyte, Cabrini Health Australia, LaTrobe Community Health Service, Regis Healthcare, ForHealth Group, Estia Health, Albury Wodonga Health and Mind Australia, most with deadlines on 11 December (ABC News, article)
- **F-22**: NSB Cyber says the attacker gets in with basic social engineering, posing as IT support, often by phone (ABC News, article)
- **F-23**: NSB Cyber and DomainTools link 2027 Dataleaks to Silent Ransom Group (Luna Moth, Chatty Spider) through shared infrastructure (ABC News, article)
- **F-24**: Monash IVF told the ASX attackers got in through social engineering and, separately, a website vulnerability between 1 and 2 December; it did not say whether one attacker used both (iTnews, article)
- **F-25**: Mind Australia is investigating claims made online about its information; Cyber Daily counts 23 victims of 2027 Dataleaks, most of them Australian (Cyber Daily, article)
- **F-26**: Monash IVF says data stolen in the incident has been published online with data from other Australian organisations, and it has an interim injunction from the Supreme Court of NSW (StockWire X, summary)
- **F-27**: UpGuard counts nine health organisations in the 2027 Dataleaks campaign and describes it as the one genuine campaign in the December spree (UpGuard, What the incidents have in common)
- **F-28**: UpGuard: Silent Ransom Group calls staff posing as the help desk and registers look-alike domains for fake IT portals (UpGuard, Three patterns)
- **F-29**: Resecurity: SRG steals data and extorts without encryption, and targets law firms, healthcare, hotels, finance and insurance (Resecurity, introduction)
- **F-30**: Resecurity: SRG uses callback phishing and vishing to impersonate IT support, and has sent people into offices posing as IT staff (Resecurity, Tactics)
- **F-31**: Resecurity: SRG hides its clear-web leak sites behind fast-flux DNS on residential and mobile IP addresses (Resecurity, Fast flux)
- **F-32**: GuidePoint analysed leaked SRG chats (August 2025 to September 2026) showing a planned rebrand to "Sleepless Threat" (GuidePoint Security, TL;DR)
- **F-33**: GuidePoint: SRG's email (callback) channel stalled in mid-2026 and the group added human-centred methods instead (GuidePoint Security, Degraded by June 2026)
- **F-34**: GuidePoint publishes SRG infrastructure: two Rocket.Chat servers, four pretext domains and six IPv4 addresses, to be treated as retrospective (GuidePoint Security, Appendix A: Indicators)
- **F-35**: Rhysida listed Melbourne's SIA Medical Centre on 12 August 2026; SIA confirmed unauthorised access to a portion of its systems (Cyber Daily, article)
- **F-36**: DragonForce claimed a breach of an Australian healthcare software provider on 24 March 2026 (claim only) (Cyber News Centre, article)
- **F-37**: A community advisory reports two phishing campaigns against Australian dental practices in mid-2026: hijacked practice mailboxes sending file-share lures, and a Services Australia impersonation stealing PRODA logins (Dental Phish Watch (community advisory), §1)
- **F-38**: Campaign A spreads from compromised practice mailboxes, so its messages pass SPF, DKIM and DMARC (Dental Phish Watch (community advisory), §1)
- **F-39**: Campaign A installs ScreenConnect for unattended access, twice, pointing at two servers; the attacker relay was relay.cojeqinvpt[.]online on port 8041 (Dental Phish Watch (community advisory), §3 Campaign A)
- **F-40**: Campaign A lure domains, 13 to 31 July 2026, all .vu; a new domain is used for each wave (Dental Phish Watch (community advisory), §3 Campaign A)
- **F-41**: Campaign A message pattern: "[Practice name] shared a file with you", OneDrive-style card, one link, instruction to open on a Windows desktop, recipients in BCC (Dental Phish Watch (community advisory), §3 Campaign A)
- **F-42**: Campaign B (from 7 August 2026) asks practices to "re-link" PRODA to HPOS and harvests credentials at verifications[.]es, sent from ghaspert[.]com and machsselbst[.]com (Dental Phish Watch (community advisory), §4 Campaign B)
- **F-43**: In an anonymised March 2026 BEC case, a compromised Microsoft 365 account sent 607 phishing emails in 48 minutes; recipients included Victorian and NSW hospital networks (Evisent, Who received it)
- **F-44**: The BEC attacker passed SMS-based MFA, waited eight days, then hid replies with an inbox rule named "." and deleted each sent copy (Evisent, Timeline)
- **F-45**: Evisent lists the attacker sign-in addresses as 162.220.234[.]41 (failed and successful logins) and 204.10.160[.]231 (mailbox access, rule creation, deletions) (Evisent, Timeline)
- **F-46**: On 9 December Cyber Daily counted 18 victims of 2027 Dataleaks, most Australian and most in healthcare, and reported its claim of about 15,000 Estia Health files (Cyber Daily, article)
- **F-47**: The advisory says a stolen PRODA login exposes HPOS, including Medicare claiming, DVA, the immunisation register and patient records (Dental Phish Watch (community advisory), §2)
- **F-48**: Each recipient of the BEC emails, health providers included, received a fraudulent payment request that appeared to come from a known business contact (Evisent, Who received it)
- **F-49**: Monash IVF told patients to be wary of unexpected emails, calls or texts claiming to be from the company (iTnews, article)
