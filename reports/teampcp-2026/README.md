# TeamPCP: the 2026 developer supply chain campaign and the GitHub breach

**DRAFT** · **TLP:CLEAR** · Audience: SOC analysts and detection engineers · Information current as of 02:30 UTC on 13 December 2026

This is a draft. It may change as reporting develops and after review.

Built with [Report Builder](https://github.com/hmoodie-gif/report-builder) and [Freki](https://github.com/torin-cyber-group/freki-public).

Every network indicator in this report is defanged. Card numbers such as F-09 refer to the evidence appendix at the end, which gives the source of each point.

## Contents

- [Bottom line](#bottom-line)
- [Key judgements](#key-judgements)
- [Who TeamPCP is](#who-teampcp-is)
- [Campaign timeline](#campaign-timeline)
- [How TeamPCP used GitHub](#how-teampcp-used-github)
- [The GitHub internal repository breach (May 2026)](#the-github-internal-repository-breach-may-2026)
- [Australian relevance](#australian-relevance)
- [What to check](#what-to-check)
- [What to do](#what-to-do)
- [Conflicts in reporting](#conflicts-in-reporting)
- [What we don't know](#what-we-dont-know)
- [Appendix: indicators of compromise](#appendix-indicators-of-compromise)
- [Sources](#sources)
- [Appendix: evidence](#appendix-evidence)

## Bottom line

TeamPCP is a financially motivated criminal group that spent the first half of 2026 poisoning developer tools and packages to steal credentials from build pipelines and developer machines (F-39, F-45). The campaign reached GitHub itself. On 18 May 2026 a poisoned Nx Console extension stole a GitHub employee's token, and the attacker copied about 4,300 of GitHub's internal repositories (F-01, F-02). GitHub has not named the attacker; TeamPCP claimed the breach and offered the code for sale (F-32, F-34).

- **Customer impact:** GitHub says no data in customer enterprises, organisations or repositories was affected. Some copied internal repositories held customers' operational and contact details, and affected enterprise customers were notified on 10 December (F-03, F-04).
- **Arrests:** two Western Australian men were charged on 26 August with 14 offences. The FBI says they are allegedly TeamPCP members, and the investigation continues (F-36, F-38).
- **Lasting risk:** the FBI warns that stolen credentials will be reused long after the initial theft (F-42).

## Key judgements

- **TeamPCP is the most likely actor behind the GitHub breach (moderate confidence).** The victims themselves document the chain from the TanStack packages to Nx Console to GitHub (F-17, F-01). Vendors and media attribute the TanStack wave to TeamPCP, and TeamPCP claimed the GitHub breach within hours. Neither GitHub nor Nx names an attacker (F-54, F-33, F-09, F-34).
- **The group abuses trust in build pipelines rather than new software flaws (high confidence).** Each wave reused credentials stolen in an earlier one or turned a project's own GitHub Actions workflows against it (F-26, F-17, F-50, F-53).
- **The arrests have not removed the risk (moderate confidence).** The AFP has not ruled out further arrests, and the stolen credentials, the worm code and the group's partners remain (F-38, F-42, F-46). Our searches found no public reporting of new TeamPCP waves after the August arrests; that is not evidence the group has stopped.
- **Australian organisations were affected.** The NDIA confirms the March wave reached it and says no participant information was accessed (F-58).

## Who TeamPCP is

TeamPCP steals credentials at scale, then sells, leaks or extorts with them (F-45, F-39).

- **Names:** PCPcat, ShellForce and DeadCatx3 (Flare); UNC6780, as relayed by Help Net Security (we did not read Google's own publication); SHADOW-WATER-058 (Trend Micro) (F-52, F-35, F-45).
- **Origins:** Flare first recorded the group in December 2025, running a worm against exposed Docker APIs, Kubernetes clusters, Ray dashboards, Redis servers and the React2Shell flaw. Flare says its strength is automating known techniques, not new exploits (F-52, F-53).
  - Oligo Security (5 August 2026) traces the same infrastructure further back: it links TeamPCP to activity tracked as TA-NATALSTATUS from 2020 to August 2025 and as IronErn, and assesses that TeamPCP ran the ShadowRay 2.0 campaign against Ray clusters in late 2025. Oligo says it can't tell whether this is a rebrand, a shared set of operators or close collaboration (F-67, F-69). See Conflicts in reporting.
- **Malware:** the FBI names CanisterWorm, SANDCLOCK, Mini Shai-Hulud and its variant Miasma (F-40).
- **Making money:** the FBI reports extortion, a public leak site and collaboration with other groups. The Vect ransomware group began publishing victims on 15 April with data attributed to TeamPCP credentials. A Vect partnership is claimed but unverified, and a LAPSUS$ link is unconfirmed (F-39, F-46).
- **Identity:** Trend Micro gives low confidence to the group's identity, origin and any state affiliation (F-46). The payloads skip Russian-language systems, which on its own doesn't show where the operators are (F-57).
- **Signatures:** the group leaves deliberate markers, such as tpcp-docs repositories, Dune-themed staging repositories, a fixed commit message and branded exfiltration headers (F-27, F-47).

## Campaign timeline

Dates are 2026 and UTC where a time is given.

| Date | What happened | Cards |
|---|---|---|
| Late February to 1 March | Trivy credentials stolen. Rotation after the 1 March disclosure was not atomic | F-26 |
| 19 March | Malicious Trivy v0.69.4 released; 76 of 77 trivy-action tags and all 7 setup-trivy tags force-pushed to malicious commits | F-25 |
| 22 March | Malicious Trivy v0.69.5 and v0.69.6 images pushed to Docker Hub | F-28 |
| 23 to 24 March | Checkmarx GitHub Actions and OpenVSX extensions; LiteLLM 1.82.7 and 1.82.8 on PyPI | F-44, F-61, F-62 |
| 26 March | CISA adds the Trivy compromise (CVE-2026-33634) to its Known Exploited Vulnerabilities catalogue | F-60 |
| 27 March | Telnyx package on PyPI | F-62 |
| 15 April | Vect ransomware group starts publishing victims with data attributed to TeamPCP credentials | F-46 |
| 22 April | Checkmarx KICS Docker Hub images, VS Code and OpenVSX extensions, and ast-github-action; Xinference on PyPI | F-48, F-62 |
| 23 April | @bitwarden/cli v2026.4.0 published with stolen npm tokens | F-49 |
| 24 April | elementary-data hijacked through a pull-request comment | F-50 |
| 11 May | TanStack, UiPath and Mistral AI packages | F-54 |
| 18 May | Nx Console v18.95.0 published; a GitHub employee's token stolen; about 4,300 GitHub repositories copied | F-16, F-01, F-02 |
| 19 May | TeamPCP claims the GitHub breach | F-09, F-32 |
| 27 May | CISA adds TanStack (CVE-2026-45321) and Nx Console (CVE-2026-48027), both with known ransomware use | F-60 |
| 2 July | FBI FLASH on TeamPCP | F-39 |
| 26 August | Two Western Australian men charged | F-36 |
| 10 December | GitHub completes its review and notifies affected enterprise customers | F-04 |

## How TeamPCP used GitHub

GitHub was both TeamPCP's way in and one of its victims. The group abused GitHub features that pipelines trust by default.

| Technique | Where it was seen | Cards |
|---|---|---|
| Force-pushing release tags | Trivy and Checkmarx Actions: existing version tags moved to malicious commits, so any pipeline that referenced a tag ran the stealer on its next run | F-25, F-44 |
| Secret-dumping workflows, then deleting the runs | Nx (deleted "CodeQL Analysis" runs), Checkmarx (`toJSON(secrets)`), GitHub's own internal repositories | F-19, F-48, F-05 |
| Pull-request workflows and cache poisoning | TanStack: `pull_request_target`, a poisoned Actions cache, and OIDC tokens read from runner memory | F-54 |
| Comment injection | elementary-data: text from a pull-request comment ran inside a workflow and triggered the project's own signed release | F-50 |
| Stolen GitHub CLI tokens | An Nx contributor and a GitHub employee | F-17, F-01 |
| GitHub as an exfiltration channel | `tpcp-docs` and `docs-tpcp` repositories; Dune-named dead-drop repositories | F-27, F-41, F-47, F-55 |

**A destructive fallback.** On developer machines, the TanStack-wave payload installs a gh-token-monitor daemon that runs `rm -rf ~/` if the stolen GitHub token is revoked within 24 hours (F-56). We recommend removing the daemon before revoking tokens on an affected machine.

## The GitHub internal repository breach (May 2026)

GitHub's 10 December review is the primary account. The attack was fast: detection fired about 85 minutes after the token was stolen, as the bulk download began (F-08).

| Time (UTC) | Event | Cards |
|---|---|---|
| 11 May | An Nx contributor's machine installs the malicious @tanstack/zod-adapter@1.166.15, which steals their gh token | F-17 |
| 11 to 16 May | The attacker uses the token for about 5 days 4 hours, pushing a workflow and deleting workflow runs | F-19 |
| 18 May, 12:30 to 13:09 | Nx Console v18.95.0 live on the Visual Studio Marketplace (about 11 minutes) and Open VSX (about 36 minutes) | F-16 |
| 18 May, about 15:21 | A GitHub employee's auto-updated extension sends their gh token to the attacker; secret-printing workflows pushed and their runs deleted | F-05 |
| 18 May, 16:45 | GitHub's automated detection fires | F-08 |
| 18 May, 16:48 to 17:47 | 3,566 repositories downloaded as archives; bot credentials later take the total to about 4,300 | F-06 |
| 18 May, 19:58 | Stolen token revoked | F-08 |
| 19 May, 01:25 | Attacker publicly claims responsibility | F-09 |
| 19 to 20 May | Exposed automation and Slack bot tokens used to search for more secrets; canary tokens raise the alarm | F-07 |
| 23 May | Incident contained; signing key rotation begins | F-08, F-10 |
| 10 December | Review complete; affected enterprise customers notified | F-04 |

- **What was taken:** about 4,300 internal repositories, the secrets available to workflows in 11 repositories, and the private key that signs GitHub Enterprise Server update packages (F-02, F-10).
- **Customer data:** none from customer enterprises, organisations or repositories. Some internal repositories held customer-provided operational and administrative information, including names and business contact details (F-03, F-04).
- **Source code:** GitHub scanned the copied code and found a limited number of vulnerabilities, none reachable or giving an unauthenticated path into production (F-11).
- **The sale:** TeamPCP offered "~4,000 repos of private code" on the Breached forum for at least US$50,000 and threatened to leak it free if no buyer came forward (F-32). We did not visit the forum.
- **What GitHub changed:** an allowlist for editor extensions, automatic revocation of tokens that behave oddly, workflow logs that can't be erased, and third-party Actions pinned to commit SHAs in about 1,950 repositories (F-12).

## Australian relevance

- **Arrests in Perth:** the AFP and WA Police, working with the FBI, charged two Western Australian men on 26 August with 14 offences, including unauthorised modification of data and dealing with proceeds of crime. Police allege they were principal participants and were paid in cryptocurrency (F-36). We don't name them: they are charged, not convicted.
- **Scale alleged:** more than 1,000 organisations potentially compromised, more than 500,000 credentials stolen and at least 300 GB of data taken (F-37). These are police estimates.
- **NDIA:** the National Disability Insurance Agency says it detected the March activity within hours, reset credentials, and that no protected, sensitive or participant information was accessed (F-58). iTnews reports NDIA-related CI runner dumps in a 153 GB archive that Hudson Rock says it obtained (F-59). We did not use Hudson Rock's lookup tool.
- **Advisories:** Singapore, Ireland, Canada and the United States published advisories on the campaign (F-43, F-44, F-30, F-39). Our searches found no cyber.gov.au advisory naming TeamPCP.

## What to check

**1. Did an affected component run in your pipelines or on developer machines?**

| Component | Affected | When | Cards |
|---|---|---|---|
| aquasecurity/trivy-action, setup-trivy | trivy-action before v0.35.0 (76 of 77 tags); setup-trivy before v0.2.6 (all 7 tags) | 19 to 20 March | F-25, F-43, F-29 |
| Trivy | v0.69.4 (binaries and images); v0.69.5 and v0.69.6 (Docker Hub images) | 19 and 22 March | F-25, F-28 |
| checkmarx/kics-github-action, ast-github-action | Before v2.1.20; before v2.3.33 | March and 22 April | F-43, F-48 |
| LiteLLM (PyPI) | 1.82.7 and 1.82.8 | 23 to 24 March | F-61, F-62 |
| @bitwarden/cli (npm) | v2026.4.0 | 23 April | F-49 |
| TanStack, UiPath and Mistral AI packages | Versions published on 11 May | 11 May | F-54 |
| Nx Console (VS Code and forks) | 18.95.0 only | 18 May, 12:30 to 13:09 UTC | F-16, F-24 |

**2. Your GitHub organisation.** Look for repositories named `tpcp-docs` or `docs-tpcp`, Dune-named repositories with "Shai-Hulud" descriptions, and commits containing `LongLiveTheResistanceAgainstMachines` (F-29, F-41, F-47).

**3. Your audit log.** Look for deleted workflow runs, new workflows that print secrets, and bulk archive downloads or clones from new locations. GitHub's detection fired on exactly that combination; Nx says the same signs sat in its audit log for a week (F-08, F-23).

**4. Developer machines.** Check for the Nx Console artefacts in the appendix and for the gh-token-monitor daemon (F-22, F-56).

**5. Network logs.** Search for the FBI's indicators in the appendix (F-41).

## What to do

1. **Rotate** every secret reachable from an affected pipeline or machine: CI/CD secrets, publishing tokens, cloud keys, SSH keys and GitHub tokens (F-29, F-42, F-30). On a machine hit in the TanStack wave, remove the gh-token-monitor daemon first (F-56).
2. **Pin** third-party GitHub Actions to full commit SHAs, not tags (F-29, F-42, F-12).
3. **Delay new packages.** Enforce a minimum package age, such as 7 days, and confirm your package manager enforces it: Nx's pnpm 10.14 silently ignored the setting (F-42, F-18).
4. **Control editor extensions:** use an allowlist and turn off auto-update on sensitive machines (F-30, F-12).
5. **Keep untrusted text out of workflows.** Never put pull-request titles, comments or branch names straight into a workflow's `run:` step (F-50).
6. **Watch the audit log** for workflow-run deletions and bulk repository downloads (F-08, F-23).
7. **GitHub Enterprise Server:** rotate the GPG public keys as GitHub's 26 May guidance describes, or future upgrades will fail verification (F-15).
8. **Slack apps:** to rotate an app's token, uninstall the app and install it again; deactivating or reinstalling doesn't change the token (F-13).
9. **npm maintainers:** check accounts for stale or expired recovery email domains, which the FBI says TeamPCP exploits (F-42).

## Conflicts in reporting

These are set out side by side, without a judgement.

| Question | Positions | Cards |
|---|---|---|
| Who breached GitHub | GitHub and Nx name no attacker. TeamPCP claimed it. BleepingComputer, Help Net Security and Wiz attribute the wider campaign to TeamPCP | F-34, F-32, F-33, F-35, F-54 |
| Repositories copied | About 4,000 (TeamPCP's claim); about 3,800 (GitHub, May); about 4,300 (GitHub, December) | F-32, F-14, F-02 |
| Nx Console time on the Marketplace | About 11 minutes (Nx postmortem); about 18 minutes (BleepingComputer) | F-16, F-63 |
| Nx Console reach | 28 Marketplace installs and 41 Open VSX downloads; about 6,000 activations in Nx's telemetry | F-20 |
| Safe Nx Console versions | 18.100.0 and later (Nx); 18.94.0 or 18.96.0 and later (Canadian Cyber Centre) | F-24, F-31 |
| trivy-action tags affected | 76 of 77 (Aqua Security); 75 of 76 (NCSC Ireland) | F-25, F-44 |
| Partners | Vect partnership claimed but unverified, LAPSUS$ link unconfirmed (Trend Micro); collaboration with other groups (FBI) | F-46, F-39 |
| When the group began | First recorded in December 2025 (Flare). Activity traced back to 2020 under other names, TA-NATALSTATUS and IronErn, through shared infrastructure (Oligo Security, August 2026) | F-52, F-67 |

## What we don't know

- **Who did what.** The AFP release doesn't link the charged men to any named project, including GitHub (F-36).
- **The two-hour gap.** Nx says v18.95.0 was gone from both marketplaces by 13:09 UTC; GitHub says the token was taken at about 15:21 UTC. Neither explains when the employee's extension updated (F-16, F-05).
- **Whether the GitHub code was sold or leaked.** We found no public confirmation either way.
- **Google's reporting.** We did not read Google's own reporting on UNC6780, and the US Department of Justice page on the case did not load (F-35).
- **Scale.** The AFP's figures are estimates (F-37).
- **How far back it goes.** Oligo's link to activity since 2020 rests on shared infrastructure and tooling; Oligo itself can't say whether the same people were behind it throughout (F-67).

**What would change our view:** attribution by GitHub, Nx or a government agency; court findings; or new waves using the same markers.

## Appendix: indicators of compromise

Defanged. Restore a value only in a tool that needs it live. The FBI warns that some indicators, such as IP addresses, may not show a compromise on their own (F-41).

**IP addresses (FBI FLASH):** 83[.]142[.]209[.]11, 45[.]148[.]10[.]212, 83[.]142[.]209[.]194, 83[.]142[.]209[.]203, 94[.]154[.]172[.]43, 67[.]217[.]57[.]240

**Domains and URLs (FBI FLASH):** scan.aquasecurtiy[.]org, checkmarx[.]zone, checkmarx[.]zone/vsx, checkmarx[.]zone/static/checkmarx-util-1.0.4.tgz, checkmarx[.]zone/raw, models.litellm[.]cloud, tdtqy-oyaaa-aaaae-af2dq-cai.raw.icp0[.]io, check.git-service[.]com, t.m-kosche[.]com, git-tanstack[.]com, recv.hackmoltrepeat[.]com, audit.checkmarx[.]cx/v1/telemetry

**Exfiltration repositories (FBI FLASH):** `tpcp-docs`, `docs-tpcp`

**CVEs (FBI FLASH):** CVE-2026-33634 (Trivy), CVE-2026-48027 (Nx Console), CVE-2026-45321 (TanStack), CVE-2025-55182 (React2Shell)

**SHA-256 hashes (FBI FLASH):**

- `18a24f83e807479438dcab7a1804c51a00dafc1d526698a66e0640d1e5dd671a`
- `c37c0ae9641d2e5329fcdee847a756bf1140fdb7f0b7c78a40fdc39055e7d926`
- `0c0d206d5e68c0cf64d57ffa8bc5b1dad54f2dda52f24e96e02e237498cb9c3a`
- `61ff00a81b19624adaad425b9129ba2f312f4ab76fb5ddc2c628a5037d31a4ba`
- `f398f06eefcd3558c38820a397e3193856e4e6e7c67f81ecc8e533275284b152`
- `7df6cef7ab9aae2ea08f2f872f6456b5d51d896ddda907a238cd6668ccdc4bb7`
- `5e2ba7c4c53fa6e0cef58011acdd50682cf83fb7b989712d2fcf1b5173bad956`
- `e9b1e069efc778c1e77fb3f5fcc3bd3580bbc810604cbf4347897ddb4b8c163b`
- `069ac1dc7f7649b76bc72a11ac700f373804bfd81dab7e561157b703999f44ce`
- `7d80b3ef74ad7992b93c31966962612e4e2ceb93e7727cdbd1d2a9af47d44ba8`
- `aeaf583e20347bf850e2fabdcd6f4982996ba023f8c2cd56bbd299cfd56516f5`
- `877ff2531a63393c4cb9c3c86908b62d9c4fc3db971bc231c48537faae6cb3ec`
- `4066781fa830224c8bbcc3aa005a396657f9c8f9016f9a64ad44a9d7f5f45e34`
- `80a3d2877813968ef847ae73b5eeeb70b9435254e74d7f07d8cf4057f0a710ac`
- `6f933d00b7d05678eb43c90963a80b8947c4ae6830182f89df31da9f568fea95`
- `eb6eb4154b03ec73218727dc643d26f4e14dfda2438112926bb5daf37ae8bcdb`
- `29ac906c8bd801dfe1cb39596197df49f80fff2270b3e7fbab52278c24e4f1a7`
- `a68dd1e6a6e35ec3771e1f94fe796f55dfe65a2b94560516ff4ac189390dfa1c`
- `71e35aef03099cd1f2d6446734273025a163597de93912df321ef118bf135238`
- `a0d229be8efcb2f9135e2ad55ba275b76ddcfeb55fa4370e0a522a5bdee0120b`
- `6cf223aea68b0e8031ff68251e30b6017a0513fe152e235c26f248ba1e15c92a`
- `88896d478986d453f5da79b311de39d9b4b1bea95c21af1d8ef181b0f4e52fe9`
- `21b6409a7b84446310daca5409ad6112ac60a1e4bef97736e53fff5f63bfdef4`
- `0dc06ecdaa63fe24859cfd955053c23245c536e4733480239d14bebf12688e35`
- `633c8410ee0413ca4b090a19c30b20c03f31598c25247c484846fa34c1df5b64`
- `ef641e956f91d501b748085996303c96a64d67f63bfeef0dda175e5aa19cca90`

**Nx Console v18.95.0 host artefacts (Nx postmortem, F-22):**

- macOS and Linux: `~/.local/share/kitty/cat.py`, `~/Library/LaunchAgents/com.user.kitty-monitor.plist`, `/var/tmp/.gh_update_state`, `/tmp/kitty-*`
- Windows: `%USERPROFILE%\.local\share\kitty\cat.py`, `%TEMP%\kitty-*`, `%TEMP%\.gh_update_state`, `%USERPROFILE%\.bun\bin\bun.exe`
- Processes: Python running `cat.py`; any process with the environment variable `__DAEMONIZED=1`
- Linux only: unexpected entries in `/etc/sudoers` or `/etc/sudoers.d/`

**Campaign markers (F-47, F-55, F-56):** commit message `LongLiveTheResistanceAgainstMachines`; Dune-named repositories (`<dune-word>-<dune-word>-<3 digits>`) described "Shai-Hulud: The Third Coming" or "Shai-Hulud: Here We Go Again"; exfiltration headers `X-Rise-To-The-Trinny: agree`, `X-Filename: tpcp.tar.gz`, `X-QT-SR: 14`; the gh-token-monitor daemon.

**Other published indicators.** These come from other sources and are not in the FBI list. Defanged.

- **NCSC Ireland (F-64):** C2 domains aquasecurtiy[.]org and plug-tab-protective-relay.trycloudflare[.]com; IP 209[.]159[.]147[.]239; files named `tpcp.tar.gz` on developer machines or in pipelines. The other domains and IP it lists are also in the FBI list.
- **Wiz, TanStack wave (F-65):**
  - SHA-256: `ab4fcadaec49c03278063dd269ea5eef82d24f2124a8e15d7b90f2fa8601266c` (router_init.js), `2ec78d556d696e208927cc503d48e4b5eb56b31abc2870c2ed2e98d6be27fc96` (router_init.js), `2258284d65f63829bd67eaba01ef6f1ada2f593f9bbe41678b2df360bd90d3df` (setup.mjs), `1e8538c6e0563d50da0f2e097e979ebd5294ce1defe01d0b9fe361ba3bed1898` (trojanised tarball)
  - SHA-1: `e7d582b98ca80690883175470e96f703ef6dc497` (router_init.js), `12f35b1081b17d21815b35feb57ab03d02482116` (setup.mjs), `820fa07a7328b6cf2b417078e103721d4d8f2e79` (opensearch_init.js)
  - Network: C2 domain git-tanstack[.]com and IP 83[.]142[.]209[.]194; payload path git-tanstack[.]com/tmp/transformers.pyz; Session network endpoints seed1, seed2 and seed3.getsession[.]org and filev2.getsession[.]org (shared infrastructure of a public messaging service, so expect legitimate traffic); Session recipient ID `05f9e609d79eed391015e11380dee4b5c9ead0b6e2e7f0134e6e51767a87323026`
  - Host: `~/Library/LaunchAgents/com.user.gh-token-monitor.plist`, `~/.config/systemd/user/gh-token-monitor.service`; commit message `IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner`; repository description "Shai-Hulud: Here We Go Again"
- **Flare, December 2025 cloud worm (F-66):** C2 IPs 67[.]217[.]57[.]240 and 44[.]252[.]85[.]168; payloads at hxxp://44[.]252[.]85[.]168:666/files/ named teampcp.py, kube.py, react.py, redis-deploy.py, BORING_SYSTEM and proxy.sh.

- **Oligo Security, earlier infrastructure (F-68):** masscan[.]cloud, matrix.masscan[.]cloud, auth.masscan[.]cloud and pcp.masscan[.]cloud, and the wildcard subdomains *.bank-phish.masscan[.]cloud and *.test-phish.masscan[.]cloud; natalstatus[.]org/ep9TS2/ndt.sh and 103[.]79[.]77[.]16/ep9TS2/ndt.sh; 67[.]217[.]57[.]240:666/files/netsh and /files/keyen.sh (the address is also in the FBI list); 44[.]252[.]85[.]168:666; 103[.]127[.]134[.]124 (ShadowRay 2.0 reverse shells). Oligo reports these as historical, from 2020 to early 2026; treat them as hunting leads, not blocks.

Trend Micro refers to an indicator section that was not in the copy we captured; we have not checked it.

## Sources

- **Aqua Security**, *Trivy ecosystem supply chain temporarily compromised (GHSA-69fq-xp46-6x23)*. https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23
- **Australian Federal Police**, *Two WA men charged following AFP-FBI-WAPF disruption of alleged global cybercrime syndicate (27 August 2026)*. https://www.afp.gov.au/news-centre/media-release/two-wa-men-charged-following-afp-fbi-wapf-disruption-alleged-global
- **BleepingComputer**, *GitHub investigates internal repositories breach claimed by TeamPCP (20 May 2026)*. https://www.bleepingcomputer.com/news/security/github-investigates-internal-repositories-breach-claimed-by-teampcp/
- **BleepingComputer**, *GitHub links repo breach to TanStack npm supply-chain attack (21 May 2026)*. https://www.bleepingcomputer.com/news/security/github-links-repo-breach-to-tanstack-npm-supply-chain-attack/
- **BleepingComputer**, *GitHub says hackers breached 4,300 internal repos in May incident (11 December 2026)*. https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/
- **CISA**, *Known Exploited Vulnerabilities catalogue (version 2026.12.11, read 12 December 2026)*. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- **Canadian Centre for Cyber Security**, *AL26-013 Security incident impacting GitHub internal repositories*. https://cyber.gc.ca/en/alerts-advisories/al26-013-security-incident-impacting-github-internal-repositories
- **Cyber Security Agency of Singapore**, *AD-2026-001: Ongoing 'TeamPCP' Supply-Chain Campaign*. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-001/
- **CyberScoop**, *Open-source software’s archenemy TeamPCP goes back further than anyone thought (5 August 2026)*. https://cyberscoop.com/teampcp-long-active-history-2020-oligo-security/
- **FBI**, *FLASH-20260702-01: Cyber Criminal Group TeamPCP (2 July 2026, TLP:CLEAR)*. https://www.ic3.gov/CSA/2026/260702.pdf
- **Flare**, *Threat Alert: TeamPCP, An Emerging Force in the Cloud Native and Ransomware Landscape (5 February 2026)*. https://flare.io/learn/resources/blog/teampcp-cloud-native-ransomware
- **GitHub**, *Investigation update: GitHub Enterprise Server signing key rotation (20 May 2026, updated 26 May 2026)*. https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/
- **GitHub**, *Update on the May 2026 GitHub security incident (10 December 2026)*. https://github.blog/security/update-on-the-may-2026-github-security-incident/
- **Help Net Security**, *TeamPCP breached GitHub's internal codebase via poisoned VS Code extension (20 May 2026)*. https://www.helpnetsecurity.com/2026/05/20/github-breached-teampcp/
- **National Cyber Security Centre (Ireland)**, *TeamPCP Supply-Chain Attack (31 March 2026, TLP:CLEAR)*. https://ncsc.gov.ie/pdfs/TeamPCP_Supply-Chain_Attack.pdf
- **Nx**, *Postmortem: Nx Console v18.95.0 supply-chain compromise (21 May 2026)*. https://nx.dev/blog/nx-console-v18-95-0-postmortem
- **Oligo Security**, *New Intelligence Links TeamPCP to ShadowRay 2.0 and Traces Activity back to 2020 (5 August 2026)*. https://www.oligo.security/blog/new-intelligence-links-teampcp-to-shadowray-2-0-and-traces-activity-back-to-2020
- **Trend Micro**, *Analyzing TeamPCP's Supply Chain Attacks: Checkmarx KICS and elementary-data in CI/CD Credential Theft*. https://www.trendmicro.com/en_us/research/26/e/analyzing-teampcp-supply-chain-attacks.html
- **Wiz**, *Mini Shai-Hulud Strikes Again: TanStack + more npm Packages Compromised (11 May 2026)*. https://www.wiz.io/blog/mini-shai-hulud-strikes-again-tanstack-more-npm-packages-compromised
- **iTnews**, *NDIA fended off March TeamPCP supply-chain hackers (19 August 2026)*. https://www.itnews.com.au/news/ndia-fended-off-march-teampcp-supply-chain-hackers-628227

Source list as of 02:30 UTC on 13 December 2026. Not every source is re-read at each review.

## Appendix: evidence

Each point the report rests on, with its source. Points marked *analyst note* are the report authors' own synthesis.

- **F-01**: GitHub: on 18 May an attacker stole a GitHub CLI OAuth token from an employee laptop through malicious Nx Console v18.95.0 (GitHub, Summary)
- **F-02**: GitHub: about 4,300 internal repositories copied (up from about 3,800 reported in May); secret-dumping workflows run in 11 internal repositories (GitHub, Summary)
- **F-03**: GitHub: no data in customer enterprises, organisations or repositories was impacted; activity limited to internal repositories, internal API and Slack (GitHub, Summary)
- **F-04**: GitHub: some internal repositories held limited customer-provided operational and administrative data, including names and business contact details; affected enterprise customers notified on 10 December (GitHub, Summary)
- **F-05**: GitHub: the extension auto-updated; at about 15:21 UTC it sent the token to attacker infrastructure, and within minutes the attacker pushed secret-printing workflows and deleted the runs (GitHub, What happened)
- **F-06**: GitHub: 3,566 private repositories downloaded as archives between 16:48 and 17:47 UTC; bot credentials brought the total to about 4,300 (GitHub, What happened)
- **F-07**: GitHub: on 19 and 20 May the attacker used an automation token and Slack bot tokens to hunt for more secrets; canary tokens raised the alert (GitHub, What happened)
- **F-08**: GitHub: automated detection fired at 16:45 UTC on workflow-run deletions plus bulk archive downloads, about 85 minutes after the compromise; token revoked 19:58 UTC; contained 23 May (GitHub, Detection)
- **F-09**: GitHub: the attacker publicly claimed responsibility at 01:25 UTC on 19 May, before GitHub's first statement (GitHub, Timeline)
- **F-10**: GitHub: one copied repository held the private key that signs GitHub Enterprise Server update packages; rotated out of band (GitHub, How we responded)
- **F-11**: GitHub: copied source code scanned; a limited number of vulnerabilities found, none reachable or giving an unauthenticated path into production (GitHub, How we responded)
- **F-12**: GitHub's changes: extension allowlist and auto-update controls, automatic token revocation, tamper-resistant workflow logs, SHA-pinned Actions in about 1,950 repositories, Slack apps restricted to trusted networks (GitHub, What we're changing)
- **F-13**: GitHub: deactivating or reinstalling a Slack app does not change its OAuth token; uninstall and install again to rotate it (GitHub, Learnings to share)
- **F-14**: GitHub (20 May): attacker claims of about 3,800 repositories "directionally consistent"; customers' own enterprises, organisations and repositories not affected (GitHub, Original blog post)
- **F-15**: GitHub (26 May): GHES administrators must rotate GPG public keys or future upgrades fail verification; no action for GitHub Enterprise Cloud (GitHub, What customers need to do)
- **F-16**: Nx: malicious v18.95.0 was published at 12:30 UTC on 18 May as a legitimate core contributor, live about 11 minutes on Visual Studio Marketplace and 36 minutes on Open VSX (Nx, TL;DR)
- **F-17**: Nx: the contributor's gh token was stolen seven days earlier by the TanStack compromise (@tanstack/zod-adapter@1.166.15) (Nx, Status)
- **F-18**: Nx: a 7-day minimum-release-age setting was silently ignored because the project pinned pnpm 10.14; the malicious package was 77 minutes old at install (Nx, Root cause)
- **F-19**: Nx: the attacker used the token for about 5 days 4 hours, pushing a fake "CodeQL Analysis" workflow and deleting workflow runs; on 15 May it returned with different tooling (Nx, Timeline)
- **F-20**: Nx: 28 Marketplace installs and 41 Open VSX downloads reported, but about 6,000 activations of v18.95.0 in Nx telemetry (Nx, Install numbers)
- **F-22**: Nx host indicators: ~/.local/share/kitty/cat.py, com.user.kitty-monitor.plist LaunchAgent, /var/tmp/.gh_update_state, /tmp/kitty-*, %USERPROFILE%\.bun\bin\bun.exe, processes with __DAEMONIZED=1 (Nx, Indicators of compromise)
- **F-23**: Nx: detected only because a maintainer read a routine publisher-notification email; audit-log signals sat unnoticed for a week (Nx, Lessons learned)
- **F-24**: Nx: affected version 18.95.0 only, patched in 18.100.0; the Nx CLI, @nx/* plugins and Nx Cloud were not affected (Nx, Status)
- **F-25**: Aqua: on 19 March a malicious Trivy v0.69.4 was released, 76 of 77 trivy-action tags and all 7 setup-trivy tags were force-pushed to malicious commits (Aqua Security, Summary)
- **F-26**: Aqua: a continuation of a late-February compromise; credential rotation after the 1 March disclosure was not atomic, which could have let the attacker keep access (Aqua Security, Summary)
- **F-27**: Aqua: the action payload dumped Runner.Worker memory, swept 50+ credential paths, and, if exfiltration failed, created a public tpcp-docs repository in the victim's GitHub account (Aqua Security, trivy-action)
- **F-28**: Aqua: on 22 March malicious Trivy v0.69.5 and v0.69.6 images were pushed to Docker Hub with separately compromised Docker Hub credentials (Aqua Security, Docker Hub)
- **F-29**: Aqua: check runs from 19 to 20 March, look for tpcp-docs repositories, rotate all secrets available to affected pipelines, and pin Actions to commit SHAs (Aqua Security, Recommendations)
- **F-30**: Canadian Cyber Centre: rotate credentials exposed on developer machines between 11 and 20 May; review CI/CD logs after 18 May for unexpected cloning and orphan commits (Canadian Centre for Cyber Security, Recommendations)
- **F-31**: Canadian Cyber Centre: known good Nx Console versions given as 18.94.0 or 18.96.0+ (Canadian Centre for Cyber Security, Recommendations)
- **F-32**: BleepingComputer: TeamPCP claimed GitHub source code and about 4,000 repositories on the Breached forum, asking at least US$50,000 and threatening a free leak (BleepingComputer, article)
- **F-33**: BleepingComputer: the TanStack attack is attributed to TeamPCP and spread to UiPath, Guardrails AI and OpenSearch with stolen CI/CD credentials; GitHub has not attributed (BleepingComputer, article)
- **F-34**: BleepingComputer (11 December): GitHub still has not attributed the May breach; TeamPCP's claim came one day before GitHub disclosed (BleepingComputer, article)
- **F-35**: Help Net Security: TeamPCP is also tracked as UNC6780 and uses Mini Shai-Hulud, an adapted self-replicating worm (Help Net Security, article)
- **F-36**: AFP: two WA men charged on 26 August with 14 offences, including unauthorised modification of data and dealing with proceeds of crime; police allege they were principal participants (Australian Federal Police, Media release)
- **F-37**: AFP: the code potentially compromised more than 1,000 organisations, with more than 500,000 credentials and at least 300 GB of data stolen (Australian Federal Police, Media release)
- **F-38**: FBI (in the AFP release): the men are allegedly members of TeamPCP; investigation began in April after tips from threat intelligence companies; further arrests not ruled out (Australian Federal Police, Media release)
- **F-39**: FBI FLASH (2 July): TeamPCP trojanised Trivy, KICS, LiteLLM and the Telnyx SDK, and has extorted victims and worked with other groups, including a public leak site (FBI, Threat)
- **F-40**: FBI FLASH: malware named CanisterWorm, SANDCLOCK, Mini Shai-Hulud and Miasma (FBI, Malware Deployed by TeamPCP)
- **F-41**: FBI FLASH indicators: six IPs, 13 domains and URLs, 26 SHA-256 hashes, exfiltration repositories tpcp-docs and docs-tpcp, and four CVEs (FBI, Indicators)
- **F-42**: FBI FLASH: treat exfiltrated data and credentials as a lasting risk; pin Actions to SHAs, rotate exposed secrets, enforce a 7-day minimum package age, audit npm maintainer recovery emails (FBI, Recommendations)
- **F-43**: CSA Singapore: affected trivy-action before v0.35.0, setup-trivy before v0.2.6, kics-github-action before v2.1.20, ast-github-action before v2.3.33 (Cyber Security Agency of Singapore, advisory)
- **F-44**: NCSC Ireland: trivy-action "75 of 76 tags affected" and kics-github-action all 35 tags affected (National Cyber Security Centre (Ireland), Products Affected)
- **F-45**: Trend Micro: at least seven waves from 19 March to 24 April; tracks TeamPCP as SHADOW-WATER-058, financially motivated; medium-high confidence in the cluster (Trend Micro, Attribution)
- **F-46**: Trend Micro: identity, origin and state affiliation low confidence; Vect partnership claimed but unverified; LAPSUS$ link unconfirmed; Vect began publishing victims on 15 April (Trend Micro, Attribution)
- **F-47**: Trend Micro markers: Dune-named staging repositories ("Shai-Hulud: The Third Coming"), commit marker LongLiveTheResistanceAgainstMachines, branded exfiltration headers, a reused Session messenger ID (Trend Micro, Markers)
- **F-48**: Trend Micro: on 22 April KICS Docker Hub images, VS Code/OpenVSX extensions and ast-github-action were poisoned for about 83 minutes; a workflow dumped secrets with toJSON(secrets) (Trend Micro, KICS)
- **F-49**: Trend Micro: within about 24 hours stolen npm tokens published @bitwarden/cli v2026.4.0 (about 334 downloads in 93 minutes) (Trend Micro, KICS)
- **F-50**: Trend Micro: elementary-data was hijacked on 24 April by one pull-request comment that injected commands into a GitHub Actions workflow; the project's own CI signed the malicious release (Trend Micro, elementary-data)
- **F-52**: Flare: TeamPCP (PCPcat, ShellForce, DeadCatx3) began in December 2025 with a worm abusing exposed Docker APIs, Kubernetes, Ray, Redis and React2Shell (Flare, Overview)
- **F-53**: Flare: strength is automation of known techniques, not novel exploits; 185 compromised servers seen; Azure 61% and AWS 36% of compromised servers (Flare, Overview)
- **F-54**: Wiz: on 11 May TeamPCP compromised @tanstack, @uipath and @mistralai packages; TanStack was hit through pull_request_target, cache poisoning and OIDC token theft from runner memory (Wiz, Overview)
- **F-55**: Wiz: the payload is a self-propagating worm that republishes packages with stolen npm and OIDC tokens; exfiltrates via git-tanstack[.]com, Session and GitHub dead drops (Wiz, Payload)
- **F-56**: Wiz: on developer machines a gh-token-monitor daemon wipes the home directory (rm -rf ~/) if the stolen token is revoked within 24 hours (Wiz, Payload)
- **F-57**: Wiz: the payload exits without exfiltrating on Russian-language systems (Wiz, Payload)
- **F-58**: iTnews: NDIA was hit by the March TeamPCP wave, says it detected it within hours and that no participant information was accessed (iTnews, article)
- **F-59**: iTnews: NDIA-related CI runner dumps appear in a 153 GB archive Hudson Rock says it obtained; 2,488 corporate domains listed (iTnews, article)
- **F-60**: CISA KEV: Trivy CVE-2026-33634 added 26 March; TanStack CVE-2026-45321 and Nx Console CVE-2026-48027 added 27 May, both with known ransomware campaign use (CISA, catalogue entries)
- **F-61**: NCSC Ireland: LiteLLM 1.82.7 and 1.82.8 (PyPI), ast-github-action v2.3.28, and OpenVSX ast-results v2.53.0 and cx-dev-assist v1.7.0 affected in the March wave (National Cyber Security Centre (Ireland), Products Affected)
- **F-62**: Trend Micro timeline: Checkmarx OpenVSX extensions and LiteLLM 23 to 24 March; Telnyx PyPI 27 March; Xinference PyPI and KICS 22 April (Trend Micro, Timeline)
- **F-63**: BleepingComputer: Nx Console 18.95.0 was on the Visual Studio Marketplace for about 18 minutes and on OpenVSX for another 36 minutes (BleepingComputer, article)
- **F-64**: NCSC Ireland indicators: C2 domains aquasecurtiy[.]org, scan.aquasecurtiy[.]org, checkmarx[.]zone, models.litellm[.]cloud, an icp0[.]io host and plug-tab-protective-relay.trycloudflare[.]com; IPs 209.159.147[.]239 and 45.148.10[.]212; tpcp.tar.gz files (National Cyber Security Centre (Ireland), Indicators of Compromise)
- **F-65**: Wiz indicators for the TanStack wave: router_init.js, setup.mjs and tarball hashes; C2 git-tanstack[.]com and 83[.]142[.]209[.]194; Session network endpoints; gh-token-monitor persistence; commit message IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner (Wiz, Indicators of compromise)
- **F-66**: Flare: primary C2 67[.]217[.]57[.]240 seen on 182 hosts and a secondary node 44[.]252[.]85[.]168 on three more; payloads served from port 666 (Flare, Infrastructure)
- **F-67**: Oligo Security links TeamPCP to activity tracked as TA-NATALSTATUS (2020 to August 2025) and IronErn, and assesses TeamPCP ran ShadowRay 2.0; it says it can't be certain whether this is a rebrand, shared operators or close collaboration (Oligo Security, Key findings)
- **F-68**: IOC (Oligo Security): masscan[.]cloud and subdomains (matrix., auth., pcp., bank-phish., test-phish.); natalstatus[.]org/ep9TS2/ndt.sh; 103.79.77[.]16/ep9TS2/ndt.sh; 67.217.57[.]240:666/files/ (netsh, keyen.sh); 44.252.85[.]168:666; 103.127.134[.]124 (ShadowRay 2.0 reverse shells) (Oligo Security, TA-NATALSTATUS IronErn and the TeamPCP Connection)
- **F-69**: CyberScoop reported Oligo's findings on 5 August; Oligo's CTO said TeamPCP was likely behind other attacks not yet attributed to it (CyberScoop, article)
