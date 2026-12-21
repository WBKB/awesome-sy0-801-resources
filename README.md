# Awesome CompTIA Security+ SY0-801 (V8) Resources

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Exam](https://img.shields.io/badge/Exam-SY0--801%20(V8)-blue)
![Launched](https://img.shields.io/badge/Launched-Nov%2017%2C%202026-green)

A curated, high-signal list of **free** study resources for the **CompTIA Security+ SY0-801 (V8)** exam, which launched on **November 17, 2026**. It includes the official domain breakdown, a SY0-701 vs SY0-801 comparison, free public references (CompTIA, NIST, MITRE, CISA, OWASP), hands-on practice platforms, and two quick-reference cheat sheets:

- 🔌 [**Ports Cheat Sheet**](PORTS-CHEATSHEET.md): the must-know Security+ ports, protocols, and secure alternatives
- 🔤 [**Acronyms Cheat Sheet**](ACRONYMS-CHEATSHEET.md): 50+ high-frequency SY0-801 acronyms grouped by category

> CompTIA® and Security+® are registered trademarks of CompTIA, Inc. This list is independent and is not affiliated with, sponsored by, or endorsed by CompTIA.

## Contents

- [SY0-801 Exam at a Glance](#sy0-801-exam-at-a-glance)
- [SY0-801 Five-Domain Breakdown](#sy0-801-five-domain-breakdown)
- [SY0-701 vs SY0-801: What Changed](#sy0-701-vs-sy0-801-what-changed)
- [Study Roadmap (and Switching from SY0-701)](#study-roadmap-and-switching-from-sy0-701)
- [Official & Free Study Resources](#official--free-study-resources)
- [Frameworks, Standards & Threat Intelligence](#frameworks-standards--threat-intelligence)
- [AI Security Resources (New Objective 2.6)](#ai-security-resources-new-objective-26)
- [Hands-On Practice & Free Tools](#hands-on-practice--free-tools)
- [Performance-Based Question (PBQ) Tips](#performance-based-question-pbq-tips)
- [Interactive Practice & Tools from This Repo's Maintainer](#interactive-practice--tools-from-this-repos-maintainer)
- [Cheat Sheets](#cheat-sheets)
- [Contributing](#contributing)

## SY0-801 Exam at a Glance

| Item | SY0-801 (V8) |
| --- | --- |
| Launch date | November 17, 2026 |
| Questions | Maximum of 90 (multiple-choice + performance-based questions) |
| Duration | 90 minutes |
| Passing score | 750 (scale 100–900) |
| Domains / objectives | 5 domains, 27 objectives |
| Previous version | SY0-701 (V7), retiring June 11, 2027 (English) |

Source: [CompTIA Security+ V8 page](https://www.comptia.org/en-us/certifications/security/v8/).

## SY0-801 Five-Domain Breakdown

Weights per the official SY0-801 exam objectives (V2.0):

| # | Domain | Weight (SY0-801) | Objectives | What to focus on |
| --- | --- | --- | --- | --- |
| 1.0 | General Security Concepts | **16%** | 1.1–1.3 | Control categories/types, defense in depth, change management, PKI and cryptographic solutions |
| 2.0 | Threats, Vulnerabilities, and Attacks | **24%** | 2.1–2.6 | Threat actors and motivations, vectors and attack surfaces, vulnerabilities, indicators of compromise, **new 2.6 AI threats** |
| 3.0 | Security Architecture | **19%** | 3.1–3.4 | Cloud/hybrid/on-prem/OT models, infrastructure protection (Zero Trust, SSE), data protection, resilience and recovery |
| 4.0 | Security Operations | **27%** | 4.1–4.8 | Mitigating controls, asset lifecycle, vulnerability management, SIEM/SOAR alerting, IAM, automation/orchestration, incident response, investigation data |
| 5.0 | Security Program Management and Oversight | **14%** | 5.1–5.6 | GRC artifacts, risk management, third-party risk, compliance, audits and assessments, security awareness |

## SY0-701 vs SY0-801: What Changed

| Dimension | SY0-701 (V7) | SY0-801 (V8) |
| --- | --- | --- |
| Launch | November 7, 2023 | November 17, 2026 |
| Retirement | June 11, 2027 (English); Aug 13, 2027 (other languages) | About 3 years after launch |
| Questions / time | Up to 90 questions, 90 min | Up to 90 questions, 90 min (unchanged) |
| Passing score | 750 / 900 | 750 / 900 (unchanged) |
| Objectives | 28 | 27 |
| Domain 1: General Security Concepts | 12% | **16%** (+4) |
| Domain 2 | 22% ("Threats, Vulnerabilities, and Mitigations") | **24%**, renamed **"Threats, Vulnerabilities, and Attacks"** (+2) |
| Domain 3: Security Architecture | 18% | **19%** (+1) |
| Domain 4: Security Operations | 28% | **27%** (−1) |
| Domain 5: Security Program Management and Oversight | 20% | **14%** (−6) |

**Headline changes in SY0-801**

- **New Objective 2.6, AI threats and vulnerabilities:** prompt injection (direct and indirect), jailbreaking, data and model poisoning, evasion, hallucinations, bias, explainability, data loss and privacy, session hijacking, and agentic code execution.
- **New attack surfaces (Obj 2.4):** public code repositories, public object storage, and LLMs.
- **Architecture updates:** Security Service Edge (SSE) added explicitly, group Managed Service Accounts (gMSAs) and privilege creep, out-of-band management, and Zero Trust device health checks.
- **Weight shift toward hands-on work:** governance (Domain 5) drops 6 points while concepts, threats, and architecture gain weight.

Full diff guide: [SY0-701 vs SY0-801 comparison](https://certsimlab.com/sy0-701-vs-sy0-801)

## Study Roadmap (and Switching from SY0-701)

A practical 8-week plan for someone studying part-time (about 8–10 hours a week). Compress or stretch it to fit your schedule.

| Week | Focus | What to do |
| --- | --- | --- |
| 0 | Baseline | Download the official **SY0-801 objectives (V2.0)** and use them as your checklist. Take a free diagnostic to see which domains are weak. |
| 1 | Domain 1: General Security Concepts (16%) | Control categories and types, CIA and non-repudiation, Zero Trust basics, change management, PKI, certificates, hashing vs encryption. |
| 2–3 | Domain 2: Threats, Vulnerabilities, and Attacks (24%) | Threat actors, social engineering, attack surfaces, vulnerability types, indicators of malicious activity, plus the **new Objective 2.6 on AI threats**. |
| 4 | Domain 3: Security Architecture (19%) | Cloud, hybrid, and on-prem models, virtualization and containers, ICS/SCADA and IoT, segmentation, **SSE**, secure protocols, data protection, backups and recovery. |
| 5–6 | Domain 4: Security Operations (27%) | Hardening, asset management, vulnerability management, logging and SIEM, IAM, automation, incident response, digital forensics data sources. This is the largest domain, so give it the most hands-on time. |
| 7 | Domain 5: Security Program Management and Oversight (14%) | Policies and standards, risk calculations (SLE, ARO, ALE), third-party risk, compliance, audits, awareness training. Smaller than in SY0-701, but still worth a full week. |
| 8 | Review and PBQ practice | Redo weak objectives, drill [ports](PORTS-CHEATSHEET.md) and [acronyms](ACRONYMS-CHEATSHEET.md), practice PBQ-style tasks (firewall rules, log triage, network placement), and take timed practice exams. |

**Already studied for SY0-701?** Most of the material carries over. Prioritize:

1. **Objective 2.6 (AI threats):** prompt injection, poisoning, model and data risks, hallucinations, shadow AI. This is entirely new.
2. **Domain 1**, which grew from 12% to 16%.
3. **New architecture items:** SSE, gMSAs, out-of-band management, and Zero Trust device posture.
4. **New attack surfaces:** public code repositories, public object storage, and LLMs.

- [SY0-701 to SY0-801 in five decisions](https://github.com/yingjieapple2026-tech/2027-cert-blueprint-checklists/blob/main/practice/sy0-801-transition-drill.md): practice change management (1.2) and data handling (3.3) at a film festival with worked answers for learners switching to SY0-801.

If you are booked for SY0-701, remember that the English version retires on **June 11, 2027**.

## Official & Free Study Resources

- [CompTIA Security+ V8 official page](https://www.comptia.org/en-us/certifications/security/v8/): exam details and the link to the official **SY0-801 exam objectives (V2.0)** PDF. Always study against the current objectives document.
- [Professor Messer: free Security+ training](https://www.professormesser.com/security-plus/): free video courses and study groups. Check which videos cover SY0-801 specifically.
- [Professor Messer on YouTube](https://www.youtube.com/@professormesser): free course playlists.
- [CompTIA training and certification blog](https://www.comptia.org/blog/): official announcements on version changes and retirement dates.

## Frameworks, Standards & Threat Intelligence

These are the primary sources behind many exam objectives:

- [NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/cyberframework): Govern, Identify, Protect, Detect, Respond, Recover (Domain 5).
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final): control catalog and families (Domains 1 and 5).
- [NIST SP 800-61 Rev. 3: Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final): incident response lifecycle (Domain 4).
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final): Zero Trust concepts (Domains 1 and 3).
- [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework): AI risk vocabulary for Objective 2.6.
- [MITRE ATT&CK](https://attack.mitre.org/): adversary tactics and techniques (Domain 2).
- [CISA Known Exploited Vulnerabilities (KEV) Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog): vulnerabilities seen exploited in the wild, useful for vulnerability management (Obj 4.3).
- [CISA advisories and alerts](https://www.cisa.gov/news-events/cybersecurity-advisories): real-world threat reporting.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/): web application risks (Domains 2 and 4).

## AI Security Resources (New Objective 2.6)

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/): prompt injection, data poisoning, excessive agency, sensitive information disclosure, and more.
- [MITRE ATLAS](https://atlas.mitre.org/): adversarial tactics and techniques against AI systems.
- [NIST AI RMF Generative AI Profile (NIST AI 600-1)](https://www.nist.gov/itl/ai-risk-management-framework): risks specific to generative AI.
- [AI Security objectives guide](https://certsimlab.com/sy0-801-ai-security): a walkthrough of SY0-801 Objective 2.6 (maintainer's site, free).

## Hands-On Practice & Free Tools

- [Wireshark](https://www.wireshark.org/): free packet analyzer. Practice reading captures and spotting cleartext protocols such as Telnet, FTP, and HTTP.
- [CyberChef](https://gchq.github.io/CyberChef/): the "Cyber Swiss Army Knife" for encoding, decoding, hashing, and encryption exercises.
- [TryHackMe](https://tryhackme.com/): browser-based labs, with free rooms on networking, Wireshark, and security fundamentals.
- [OverTheWire](https://overthewire.org/wargames/): free command-line and security wargames.
- [Nmap](https://nmap.org/): port scanning basics. Only scan systems you own or are authorized to test.
- [Hack The Box](https://www.hackthebox.com/): hands-on machines and the beginner-friendly HTB Academy modules (some free) for networking, Linux, and security fundamentals.
- [Blue Team Labs Online](https://blueteamlabs.online/): defensive challenges such as log analysis, phishing investigation, and incident response, which map well to Domain 4.

## Performance-Based Question (PBQ) Tips

SY0-801 mixes multiple-choice questions with **performance-based questions**: simulations where you configure, order, match, or analyze something instead of picking an answer. A few habits that help:

- **Expect PBQs early, but don't get stuck.** Many candidates see simulations near the start. If one takes too long, flag it, move on, and come back with the time you have left.
- **Read the whole scenario and the instructions first.** Note constraints such as "use the fewest rules" or "do not block legitimate traffic".
- **Firewall and ACL ordering:** rules are evaluated top to bottom, and the first match wins. Put specific rules above general ones, and remember the implicit deny at the end.
- **Log and header triage:** look for mismatches, such as a display name that doesn't match the sender domain, SPF/DKIM/DMARC failures, unusual source IPs or countries, and timestamps that don't line up.
- **Network placement:** know what belongs in the DMZ, internal zones, and management networks, and where to place firewalls, IDS/IPS sensors, proxies, and jump hosts.
- **Practice the workflow, not just the facts.** Hands-on labs (Wireshark captures, firewall rule sets, log review) build the speed that PBQs reward.
- **Partial credit may apply** to some simulation items, so always answer every part rather than leaving one blank.

## Interactive Practice & Tools from This Repo's Maintainer

> **Disclosure:** [CertSimLab](https://certsimlab.com) is **built by the maintainer of this repo**. It offers a **free, loginless 20-question diagnostic, 3 free playable PBQs, and free interactive study tools**. The full 360-question bank, the remaining PBQs, labs, and mock exams are **paid** (one-time 180-day pass).

| Tool | What it is | Cost |
| --- | --- | --- |
| [Free 20-Q SY0-801 Diagnostic + Domain Weakness Radar](https://certsimlab.com/diagnostic) | 20 weighted questions across all 5 domains, an estimated 100–900 scaled score, and a 5-domain weakness radar | Free, no login |
| [Free Interactive Firewall, Log & Topology PBQs](https://certsimlab.com/sy0-801-pbq-examples) | Playable PBQ examples: firewall ACL ordering, BEC email-header forensics, and network segmentation | 3 free, no login |
| [SY0-701 vs SY0-801 Full Diff Guide](https://certsimlab.com/sy0-701-vs-sy0-801) | Domain weight shifts, new objectives, and a migration checklist | Free |
| [SY0-801 AI Security Objectives Guide](https://certsimlab.com/sy0-801-ai-security) | Objective 2.6 AI threats lab and quiz | Free |
| [Ports Speed Quiz](https://certsimlab.com/sy0-801-ports-quiz) | Drill the common ports and protocols | Free |
| [Acronyms Speed Quiz](https://certsimlab.com/sy0-801-acronyms-quiz) | Drill Security+ acronyms | Free |

## Cheat Sheets

- 🔌 [PORTS-CHEATSHEET.md](PORTS-CHEATSHEET.md)
- 🔤 [ACRONYMS-CHEATSHEET.md](ACRONYMS-CHEATSHEET.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Found a broken link or a free resource that helped you pass SY0-801? Open an issue or a pull request. Please don't submit exam dumps or any material that violates CompTIA's candidate agreement.

## License

Released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked third-party resources belong to their respective owners.
