# TeamPCP: the 2026 developer supply chain campaign and the GitHub breach – executive summary

**DRAFT** · **TLP:CLEAR** · Audience: executives and board members · Information current as of 10:00 UTC on 12 December 2026

This is a draft. It may change as reporting develops and after review.

Built with [Report Builder](https://github.com/hmoodie-gif/report-builder) and [Freki](https://github.com/torin-cyber-group/freki-public).

## Contents

- [Bottom line](#bottom-line)
- [Why it matters](#why-it-matters)
- [What we need from leadership](#what-we-need-from-leadership)
- [Confidence and what we don't know](#confidence-and-what-we-dont-know)
- [Sources](#sources)

## Bottom line

A criminal group called TeamPCP spent the first half of 2026 planting credential-stealing code in software tools that developers and build systems trust (F-39, F-45). In May the campaign reached GitHub: a poisoned add-on for a code editor stole a GitHub employee's access, and the attacker copied about 4,300 of GitHub's own internal code repositories (F-01, F-02). GitHub says its customers' code and data were not touched, though some copied files held customers' business contact details (F-03, F-04). Two Western Australian men were charged in August; police allege they are members of the group (F-36, F-38).

## Why it matters

- **Trusted tools were the way in.** The group didn't break in through new software flaws. It reused credentials stolen in one attack to poison the next tool, so a single infected developer laptop or build job could hand over every key it held (F-17, F-26, F-53).
- **Australian organisations were hit.** The NDIA confirms the March wave reached it and says no participant information was accessed (F-58). Police estimate more than 1,000 organisations were potentially compromised worldwide (F-37).
- **The arrests don't end the risk.** Stolen credentials can be reused long after the theft, and police have not ruled out more arrests (F-42, F-38).

## What we need from leadership

1. **Confirm exposure.** Ask the security team whether any of the affected tools ran in our build systems or on developer machines during the 2026 exposure windows (F-25, F-16).
2. **Confirm credential rotation.** If any did, ask for written confirmation that every credential those systems could reach has been replaced (F-29, F-42).
3. **Back the controls.** Support pinning build components to exact versions, delaying new package versions, and controlling which editor add-ons staff can install (F-12, F-42, F-30).
4. **If we use GitHub Enterprise Server,** confirm the signing key update GitHub asked for in May has been done (F-15).

## Confidence and what we don't know

We have high confidence in what happened at GitHub, because GitHub has published a detailed account. We have moderate confidence that TeamPCP was behind it.

- **Attribution:** GitHub and Nx haven't named the attacker. TeamPCP claimed the breach, and security firms and media link it to the group (F-34, F-32, F-33).
- **The accused:** the charges are allegations, and police haven't linked the two men to the GitHub breach specifically (F-36).
- **The stolen code:** we found no public confirmation that it was sold or leaked.

Technical detail for the security team, including what to check, the indicators and the full timeline, is in the [tactical version of this report](README.md).

## Sources

- **Aqua Security**, *Trivy ecosystem supply chain temporarily compromised (GHSA-69fq-xp46-6x23)*. https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23
- **Australian Federal Police**, *Two WA men charged following AFP-FBI-WAPF disruption of alleged global cybercrime syndicate (27 August 2026)*. https://www.afp.gov.au/news-centre/media-release/two-wa-men-charged-following-afp-fbi-wapf-disruption-alleged-global
- **BleepingComputer**, *GitHub investigates internal repositories breach claimed by TeamPCP (20 May 2026)*. https://www.bleepingcomputer.com/news/security/github-investigates-internal-repositories-breach-claimed-by-teampcp/
- **BleepingComputer**, *GitHub links repo breach to TanStack npm supply-chain attack (21 May 2026)*. https://www.bleepingcomputer.com/news/security/github-links-repo-breach-to-tanstack-npm-supply-chain-attack/
- **BleepingComputer**, *GitHub says hackers breached 4,300 internal repos in May incident (11 December 2026)*. https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/
- **Canadian Centre for Cyber Security**, *AL26-013 Security incident impacting GitHub internal repositories*. https://cyber.gc.ca/en/alerts-advisories/al26-013-security-incident-impacting-github-internal-repositories
- **FBI**, *FLASH-20260702-01: Cyber Criminal Group TeamPCP (2 July 2026, TLP:CLEAR)*. https://www.ic3.gov/CSA/2026/260702.pdf
- **Flare**, *Threat Alert: TeamPCP, An Emerging Force in the Cloud Native and Ransomware Landscape (5 February 2026)*. https://flare.io/learn/resources/blog/teampcp-cloud-native-ransomware
- **GitHub**, *Investigation update: GitHub Enterprise Server signing key rotation (20 May 2026, updated 26 May 2026)*. https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/
- **GitHub**, *Update on the May 2026 GitHub security incident (10 December 2026)*. https://github.blog/security/update-on-the-may-2026-github-security-incident/
- **Nx**, *Postmortem: Nx Console v18.95.0 supply-chain compromise (21 May 2026)*. https://nx.dev/blog/nx-console-v18-95-0-postmortem
- **Trend Micro**, *Analyzing TeamPCP's Supply Chain Attacks: Checkmarx KICS and elementary-data in CI/CD Credential Theft*. https://www.trendmicro.com/en_us/research/26/e/analyzing-teampcp-supply-chain-attacks.html
- **iTnews**, *NDIA fended off March TeamPCP supply-chain hackers (19 August 2026)*. https://www.itnews.com.au/news/ndia-fended-off-march-teampcp-supply-chain-hackers-628227

Source list as of 10:00 UTC on 12 December 2026. Not every source is re-read at each review.
