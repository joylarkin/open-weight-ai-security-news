# Open-Weight AI Security News

[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/joylarkin/open-weight-ai-security-news) [![Use as an MCP Server](https://img.shields.io/badge/Use_as_an-MCP_Server-blue)](https://gitmcp.io/joylarkin/open-weight-ai-security-news) [![Last updated](https://img.shields.io/github/last-commit/joylarkin/open-weight-ai-security-news/main?label=last%20updated)](https://github.com/joylarkin/open-weight-ai-security-news/commits/main)

A collection of global government warnings, news articles and vendor reports about **open-weight and open-source AI models and tools used in cyberattacks**. It covers models such as DeepSeek, GLM, Kimi and Qwen, and attack tools such as ARTEX, Cairn, CyberStrikeAI and PentAGI. **470+ items** listed so far.

🟥 **[Government Warnings](#government-warnings)** ··· **[Live Trackers](#live-trackers)** ··· **[Legislation and Regulation](#legislation-and-regulation)** ··· **[News Articles](#news-articles)** ··· **[Security Vendor Reports and Research](#security-vendor-reports-and-research)**    
🗄️ [Browse the CSV File](open-weight-ai-security-news.csv)

**Good to know**
- **Abliterated** means a model's safety refusals have been stripped out.
- Many of these attackers used DeepSeek or other open-weight models through an API or a reseller. They didn't always download and run the model themselves.
- There are additional articles not listed in this repo that describe open-weight or open-source models as being used in cyberattacks but don't name the specific model.
- OpenClaw stories are in a separate repo: [OpenClaw Security News](https://github.com/joylarkin/openclaw-security-news). For malicious models and malware on Hugging Face, see [Hugging Face Security News](https://github.com/joylarkin/huggingface-security-news).

---

## Government Warnings

- [Governor of Virginia - Governor Spanberger Declares State of Emergency in Response to Escalating Cyber Threats Across Virginia - December 31, 2026](https://www.governor.virginia.gov//newsroom/news-releases/2026/december-releases/name-1131771-en.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Virginia says attackers are using AI to target government systems, after a series of attacks on its state agencies. The order activates National Guard members to help.
- [De Nederlandsche Bank (Netherlands) - DNB werkt nauw samen met betrokken partijen bij cyberincidenten - December 31, 2026](https://www.dnb.nl/algemeen-nieuws/nieuws-2026/dnb-werkt-nauw-samen-met-betrokken-partijen-bij-cyberincidenten?utm_source=open-weight-ai-security-news)
  - **No model named:** The Dutch central bank says banks there face a sharp increase in cyber incidents. It hasn't found a common cause, but says AI's ability to launch attacks and exploit weaknesses quickly seems to play a role.
- [NCSC (Netherlands) - Cyberdreiging voor Nederlandse financiële sector - December 30, 2026](https://www.ncsc.nl/nieuws/cyberdreiging-voor-nederlandse-financiele-sector?utm_source=open-weight-ai-security-news)
  - **No model named:** The Dutch cyber agency says attackers are using AI tools such as ARTEX to open fake customer accounts and look for ways into financial companies. Many attempts fail, but it warns that other sectors could be hit soon.
- [Hong Kong Monetary Authority - Navigating the Evolving Cyber Risk Landscape - December 30, 2026](https://www.hkma.gov.hk/eng/news-and-media/insight/2026/12/20261230/?utm_source=open-weight-ai-security-news)
  - **No model named:** Hong Kong's banking regulator warns that AI helps attackers move faster and that attacks on banks are bound to increase, so banks may have to briefly suspend some services. It has received about a dozen incident reports since mid-December.
- [NCSC (Nepal) - AI-Agent-Driven Cyber Attacks सँग सम्बन्धित साइबर सुरक्षा एडभाइजरी - December 29, 2026](https://giwmscdnone.gov.np/media/pdf_upload/NCSC%20Advisory%20AI%20Driven%20Attacks%20NCSC-1147-115-08_vgmvqya.pdf?utm_source=open-weight-ai-security-news)
  - **No model named:** Nepal says attackers have recently misused AI-agent tools against banks and other financial institutions. It tells them to search their logs for traces of ARTEX, its offshoot ScopeWeaver, and AntiFox.
- [CSA (Singapore) - Open Letter from the Commissioner of Cybersecurity to Leaders of Organisations in Singapore on the Cyber Threat - December 23, 2026](https://www.csa.gov.sg/news-events/press-releases/open-letter-from-the-commissioner-of-cybersecurity-to-leaders-of-organisations-in-singapore-on-the-cyber-threat/?utm_source=open-weight-ai-security-news)
  - **No model named:** Singapore's cyber agency asks boards and CEOs to act now, saying AI lets attackers find weaknesses faster and at lower cost.
- [JPCERT/CC (Japan) - Attacks Using AI Agents to Exploit a .NET Framework Vulnerability (CVE-2026-142748) - December 22, 2026](https://blogs.jpcert.or.jp/en/2026/12/ai_using_nemesiis.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Pro:** Attackers used AI agents, including Strix running this model, to break into Japanese servers through the NemesIIS bug.
- [CERT-FR (France) - Menace associée aux environnements agentiques offensifs et recommandations - December 21, 2026](https://cert.cyber.gouv.fr/cti/CERTFR-2026-CTI-011/?utm_source=open-weight-ai-security-news)
  - **No model named:** France tells organizations to be ready to cut systems off from the internet, and names ARTEX, Cairn, PentAGI and CyberStrikeAI.
- [New York DFS - Cybersecurity Risks Associated with Application Programming Interfaces (APIs) - December 21, 2026](https://www.dfs.ny.gov/industry_guidance/industry_letters/il20261221-Cyber-Alert-APIs?utm_source=open-weight-ai-security-news)
  - **No model named:** Warns that AI attack tools such as ARTEX help attackers find and exploit weak APIs.
- [MyCERT (Malaysia) - Heightened Cyber Alert for the Year-End Holiday Period Against Emerging Agentic AI Threats - December 19, 2026](https://www.mycert.org.my/portal/advisory?id=MA-1519.122026&utm_source=open-weight-ai-security-news)
  - **No model named:** Malaysia raised its cyber threat level on December 24, citing attacks abroad and AI tools that can run attacks with little human help.
- [ENISA, EU CSIRTs Network and Europol - Joint statement on the increased level of cyber threat activities across the Union - December 18, 2026](https://www.enisa.europa.eu/news/joint-statement-on-the-increased-level-of-cyber-threat-activities-across-the-union?utm_source=open-weight-ai-security-news)
  - **No model named:** Says AI attack tools have already been used in the EU, with several member states handling incidents.
- [NÚKIB (Czech Republic) - Rizika autonomní AI - December 18, 2026](https://nukib.gov.cz/download/publikace/analyzy/Rizika-autonomni-AI-analyza.pdf?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** The Czech agency says attackers often connect ARTEX to cheaper Chinese models, mainly DeepSeek's.
- [RIA (Estonia) - Agentic AI frameworks are accelerating cyberattacks - December 17, 2026](https://www.ria.ee/sites/default/files/documents/2026-12/Agentic-AI-frameworks-are-accelerating-cyberattacks-12-2026.pdf?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Estonia says that cheap models, including these, let attackers keep trying to break in for longer, and that AI attack tools have already been used in incidents there.
- [NCSC-HR (Croatia) - Objavljene Preporuke za smanjivanje rizika od kibernetičkih napada provedenih korištenjem agentske UI - December 17, 2026](https://ncsc.hr/hr/objavljene-preporuke-za-smanjivanje-rizika-od-kibernetickih-napada-provedenih-koristenjem-agentske-ui?utm_source=open-weight-ai-security-news)
  - **No model named:** Croatia has confirmed AI agent attacks this year on public sector, financial and IT service organizations, and lists ARTEX, Cairn, PentAGI, HexStrike and CyberStrikeAI as the main tools available.
- [Autoriteit Persoonsgegevens (Netherlands) - AP: veel meer datalekken door cyberaanvallen - December 17, 2026](https://www.autoriteitpersoonsgegevens.nl/actueel/ap-veel-meer-datalekken-door-cyberaanvallen?utm_source=open-weight-ai-security-news)
  - **No model named:** The Dutch privacy regulator counted more than 500 data breaches from cyberattacks in one week, compared with nearly 2,500 in all of 2025. In one attack, criminals used AI agents to steal data on nearly 3 million people.
- [Swiss NCSC - AI agents are changing the cyberthreat situation: NCSC urges companies to act swiftly - December 16, 2026](https://www.bacs.admin.ch/en/newnsb/e49tO-t4z6Nk?utm_source=open-weight-ai-security-news)
  - **No model named:** Reports 1,000+ AI-agent incidents and 17 Swiss companies notified.
- [Open Government Products (Singapore) - Parking.sg security incident: How did it actually happen? - December 15, 2026](https://opengovsg.substack.com/p/parkingsg-security-incident-how-did?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker using ARTEX got into the parking app's staff portal and took 47,820 parking records, including license plate numbers.
- [CNCS (Portugal) - ARTEX e ferramentas derivadas: ataques autónomos com IA - December 14, 2026](https://www.cncs.gov.pt/docs/orientacao-tecnica-cncs-artex.pdf?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash:** Portugal says ARTEX connects mainly to this model, and counted about 40 ARTEX incidents in the country by early December.
- [JPCERT/CC (Japan) - Challenges in Developing a Long-Term Response to AI-Assisted Cyber Attacks: Lessons from Tracking Attack Infrastructure - December 14, 2026](https://blogs.jpcert.or.jp/en/2026/12/midterm_report_aof_attacks_en.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Japan says sharing the addresses of ARTEX and similar attack servers now does little good, because there are so many and attackers switch to VPNs and proxies when blocked.
- [IPA (Japan) - AI セキュリティ短信 2026 年 12 月号 - December 11, 2026](https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf?utm_source=open-weight-ai-security-news)
  - **GLM 5.2, DeepSeek V4:** Japan's AI security bulletin rounds up November cases, including Cairn, ARTEX and Railway.
- [MyCERT (Malaysia) - Agentic AI Attack Frameworks Exploiting Vulnerabilities in Internet-Facing Products - December 10, 2026](https://www.mycert.org.my/portal/advisory?id=MA-1517.122026&utm_source=open-weight-ai-security-news)
  - **DeepSeek, DeepSeek V4.1 Flash:** Malaysia ties DeepSeek to the South Korean bank attacks and a VAPOR PANDA break-in, and lists V4.1 Flash among the traces Cairn leaves behind.
- [URSIV (Slovenia) - Umetna inteligenca pospešuje kibernetske napade - December 9, 2026](https://www.gov.si/novice/2026-12-09-umetna-inteligenca-pospesuje-kibernetske-napade/?utm_source=open-weight-ai-security-news)
  - **No model named:** Slovenia says AI doesn't necessarily bring new kinds of attacks, but it can cut work that took attackers hours to a few minutes.
- [UK AISI - Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges - December 8, 2026](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges?utm_source=open-weight-ai-security-news)
  - **Kimi K3.1 Pro:** The first open-weight model to reach this level in the UK's simulated attacks.
- [FBI - Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector - December 5, 2026](https://www.ic3.gov/PSA/2026/PSA261205?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers are using ARTEX and similar tools against government, law enforcement and other critical sectors.
- [NCSC-FI (Finland) - Kyberturvallisuuskeskuksen viikkokatsaus 49/2026 - December 4, 2026](https://www.kyberturvallisuuskeskus.fi/fi/uutiset/kyberturvallisuuskeskuksen-viikkokatsaus-492026?utm_source=open-weight-ai-security-news)
  - **No model named:** Finland has seen a few break-ins where attackers used AI agents, and describes ARTEX as a tool many attackers use.
- [ASD (Australia) - Recent experiences of AI-enabled offensive security tools - December 3, 2026](https://www.cyber.gov.au/advisory/recent-experiences-of-ai-enabled-offensive-security-tools?utm_source=open-weight-ai-security-news)
  - **No model named:** In one case, an attacker took over two connected organizations' networks within minutes. ARTEX is the example tool.
- [NICS (Taiwan) - AI工具加速掃描與漏洞利用，資安院籲企業縮減對外攻擊面、加快漏洞修補 - December 3, 2026](https://www.nics.nat.gov.tw/latest_news/announcements/News/81b50c09-1986-43c8-8f80-18c3bd1ef98d/?utm_source=open-weight-ai-security-news)
  - **No model named:** Says attackers have used AI tools since mid-2026 to scan and attack agencies and companies without picking targets first.
- [National Cybersecurity Agency (Azerbaijan) - MKA təşkilatlara süni intellekt əsaslı kiberhücumlarla bağlı xəbərdarlıq edir - December 3, 2026](https://ncert.az/xeberdarliqlar/mka-teskilatlara-suni-intellekt-esasli-kiberhucumlarla-bagli-xeberdarliq-edir?utm_source=open-weight-ai-security-news)
  - **No model named:** Azerbaijan says attackers mainly connect ARTEX to AI models, and that local organizations have recently had break-in attempts and incidents involving AI tools.
- [CISA - Defending Against Malicious Use of Agentic Offensive Frameworks - November 30, 2026](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks?utm_source=open-weight-ai-security-news)
  - **No model named:** Warns about ARTEX, Cairn, PentAGI, HexStrike and CyberStrikeAI.
- [SIS (Portugal) - Alerta de ciberameaça de IA - November 30, 2026](https://sis.sirp.pt/alerta-de-ciberameaca-de-ia/?utm_source=open-weight-ai-security-news)
  - **No model named:** Portugal's security service says ARTEX is already being used on Portuguese victims.
- [NCSC (Netherlands) - AI-gestuurde frameworks voor offensieve doeleinden - November 27, 2026](https://www.ncsc.nl/api/media/sites/default/files/%5BTLP-CLEAR%5D%20NCSC%20CTI-rapport%20-%20AI-gestuurde%20frameworks%20voor%20offensieve%20doeleinden.pdf?utm_source=open-weight-ai-security-news)
  - **GLM 5.3, DeepSeek V4.1 Flash, DeepSeek V4.1 Pro:** The Dutch agency says attackers like these because they're cheap and have few safeguards. It also ran its own ARTEX lab tests on an uncensored GLM 5.3.
- [NCSC (Sweden) - AI-assisterade cyberangrepp och vikten av grundläggande cybersäkerhetsarbete - November 27, 2026](https://www.ncsc.se/sv/aktuellt/ai-assisterade-cyberangrepp/?utm_source=open-weight-ai-security-news)
  - **No model named:** Sweden says ARTEX has been used against energy, finance and health care organizations in several countries.
- [BSI (Germany) - Offensive agentische KI verschärft Bedrohungslage - November 26, 2026](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261126_agentische-KI.html?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Germany says they're enough to run ARTEX, Cairn and PentAGI attacks largely on their own.
- [UK NCSC - Familiar weaknesses, exploited faster: defending against agentic cyber attacks - November 24, 2026](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks?utm_source=open-weight-ai-security-news)
  - **Open models in general:** The UK says attackers rely on cheap open models or illegal API resellers.
- [ACN (Italy) - Impiego di agenti di IA in campagne di compromissione automatizzate - November 23, 2026](https://www.acn.gov.it/portale/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate?utm_source=open-weight-ai-security-news)
  - **DeepSeek's cloud service:** Italy found automated attack campaigns using ARTEX, CyberStrikeAI, PentAGI and a DeepSeek-based red team tool.
- [FINRA - Threat Actors Leveraging AI-Driven Framework Artex to Target Firms With Cyber Attacks - November 23, 2026](https://www.finra.org/rules-guidance/guidance/cybersecurity-alert-threat-actors-leveraging-ai-driven-framework-artex?utm_source=open-weight-ai-security-news)
  - **No model named:** The US brokerage industry's self-regulator says ARTEX attacks have hit two of its member firms.
- [New York DFS - Cybersecurity Alert: Active Threat Campaigns Using Agentic Offensive Frameworks, including ARTEX - November 21, 2026](https://www.dfs.ny.gov/industry_guidance/industry_letters/20261121-cybersecurity-alert-Artex-AI?utm_source=open-weight-ai-security-news)
  - **No model named:** Warns financial companies in New York to protect their public websites and APIs from ARTEX.
- [US House Homeland Security Committee - Chairmen Garbarino, Moolenaar Release Joint Investigative Report Urging Removal of PRC Open-Weight Models From Federal Systems, High-Risk Critical Infrastructure - November 20, 2026](https://homeland.house.gov/2026/11/20/chairmen-garbarino-moolenaar-release-joint-investigative-report-urging-removal-of-prc-open-weight-models-from-federal-systems-high-risk-critical-infrastructure/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Moonshot and Alibaba models**
- [CERT-In (India) - Abuse of Business Payment Workflows and Use of AI-Driven Agentic Offensive Frameworks across Sectors - November 20, 2026](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2026-0062&pageid=PUBVLNOTES02&utm_source=open-weight-ai-security-news)
  - **No model named:** India says AI attack tools are being used against companies, government and universities. It also warns about payment fraud, but doesn't say AI was used for it.
- [FBI - Threat Overview of ARTEX Autonomous Penetration Testing Framework - November 13, 2026](https://www.ic3.gov/CSA/2026/261113.pdf?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash:** The most-used model family on attackers' ARTEX servers, thanks to low cost and no visible guardrails.
- [CERT-EU - From Penetration Testing to Cyber Threat: Beware of ARTEX - November 5, 2026](https://cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex?utm_source=open-weight-ai-security-news)
  - **No model named:** Warns that nothing technical forces ARTEX to stay within the limits its user sets.
- [CERT-In (India) - Escalation of AI-Driven Attacks on BFSI Entities by Threat Actor "CRAFTY FALCON" - November 4, 2026](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2026-0058&pageid=PUBVLNOTES02&utm_source=open-weight-ai-security-news)
  - **No model named:** India says the group uses ARTEX, PentAGI, Cairn and CyberStrikeAI against lenders, payment companies and crypto exchanges, and has hit some of them more than once.
- [CERT-In (India) - AI Agents as Attack Vectors: Unauthorized Access by Agents under Evaluation and Misuse of Open-Source Agentic AI Tools Targeting Indian ICT Assets - October 15, 2026](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2026-0049&pageid=PUBVLNOTES02&utm_source=open-weight-ai-security-news)
  - **No model named:** India says attackers are using open-source AI attack tools to make money; separately, AI companies' own test agents got into live Indian systems.
- [UK AISI - How Far Behind the Frontier are Leading Open Weight Models on Cyber? - July 17, 2026](https://www.aisi.gov.uk/blog/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber?utm_source=open-weight-ai-security-news)
  - **GLM-5.2, DeepSeek V4-Pro:** In UK lab tests of hacking skills, they trailed the best closed models by 4 to 7 months, down from 6 to 10 months through most of 2025.

---

## Live Trackers

These sites are updated regularly and run by other people. They count different things, so their numbers won't match.

- [AI Hacking Incidents (Frank Ully)](https://www.ully.com/en/ai-hacking-incidents/?utm_source=open-weight-ai-security-news)
  - **Timeline of real attacks:** Lists cases where a source says AI did part of the work, and can be searched by model or attack tool. Entries are written with AI agents and proofread by a person.
- [StopARTEX (Have I Been Squatted)](https://stopartex.com/attacks?utm_source=open-weight-ai-security-news)
  - **List of attacks tied to ARTEX and other AI tools:** Covers attacks since July 2026 and shows who made the AI link: the victim, officials, researchers or news reports. In some cases, the use of AI is only suspected.
- [AI Honeypot](https://ai-honeypot.reworr.com/?utm_source=open-weight-ai-security-news)
  - **Shows which models attackers use:** Decoy servers catch AI agents and get them to say which model they run on. The page lists the DeepSeek, Qwen, GLM and other models they named.
- [AI Threat Watch (Sekoia)](https://ai-threat.watch/?utm_source=open-weight-ai-security-news)
  - **News feed:** Collects reports of attackers using AI and of attacks on AI systems, with a page that follows ARTEX, Cairn and other attack tools. Entries are picked and summarized automatically.
- [OpenAttacks (MagicSword)](https://openattacks.ai/?utm_source=open-weight-ai-security-news)
  - **Catalog of AI attacks:** Can be filtered by attack tool, including ARTEX, Cairn, CyberStrikeAI and PentAGI. Some entries are research demos, not real attacks.
- [AI Hacking Incidents](https://hackingincidents.ai/?utm_source=open-weight-ai-security-news)
  - **List of reported attacks:** Grades each one by how strong the evidence is that attackers used AI.

---

## Legislation and Regulation

Status as of December 31, 2026.

### Laws, Bills and Proposed Rules

| Law or proposal | Where | Status | What it does or would do |
|---|---|---|---|
| [Artificial Intelligence Law (draft)](https://npcobserver.com/2026/12/31/china-ai-law-draft-npc/) | China | Full draft published December 31, 2026; open for comment until January 29, 2027 | Make AI developers and providers guard against extreme risks, including models that carry out or help with highly autonomous cyberattacks, with fines of up to 10 million yuan. Developers who release models free as open source and disclose the safety risks could avoid liability for damage others cause with them, except in cases of intent or gross negligence. |
| AI regulation consultation paper | India | Open for comment until January 31, 2027 | Asks whether AI models should pass safety tests before release, and how to prepare for AI-enabled cyberattacks |
| [Open Source AI Leadership Act (S. 5896)](https://www.congress.gov/bill/119th-congress/senate-bill/5896) | US | Introduced in the Senate December 10, 2026 | Promote US open models and publish the risks of Chinese and other foreign-adversary ones |
| [TRACE Act (H.R. 11301)](https://www.congress.gov/119/bills/hr11301/BILLS-119hr11301ih.xml) | US | Introduced December 9, 2026; in committee | Make sites like Hugging Face and GitHub record who uploads or downloads certain AI models and hacking tools from foreign adversaries |
| [SAFE AI Act](https://sarajacobs.house.gov/news/press-releases/reps-sara-jacobs-celeste-maloy-don-beyer-release-discussion-draft-text-of-bold-bipartisan-ai-safety-legislation) | US | Discussion draft, December 2, 2026 | Require tests for cyberattack skills before the largest models are released, and block the release of weights while a safety finding is open |
| [AI Promotion Act amendment](https://www8.cao.go.jp/cstp/ai/ai_expert_wg/seido_3kai/shiryo1.pdf) | Japan | Being drafted; reportedly planned for parliament in 2027 | Make providers of the most capable AI services guard against misuse in cyberattacks and report serious harm, with penalties for defying orders |
| [Guardrails for Growth report](https://publications.parliament.uk/pa/cm5902/cmselect/cmbeis/689/report.html) | UK | Committee recommendation, November 18, 2026; no bill yet | Criminalize harmful misuse of AI models and allow action against sites that host them |
| [Export controls on AI](https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_0a31a3c9ac404f7a9b0e917ce3412997.html) | China | Registration required since October 16, 2026; bans and limits still proposed, no final version found | Companies must register before exporting the listed AI technologies. The proposal would ban exports of AI that writes malicious code on its own, and limit exports of AI that finds software flaws and of future models above set performance levels. Technology already released as open source is exempt. |
| [AI Act](https://artificialintelligenceact.eu/en/cop-safety/) | EU | In force; enforcement for general-purpose models began August 2, 2026 | Make providers of the most advanced models assess and reduce the risk of large-scale cyberattacks. Open-source models are exempt from some duties, but not if they pose systemic risk. |
| [Action Plan on Cybersecurity and AI](https://www.brusselstimes.com/2220955/eu-action-plan-targets-ai-misuse-while-leveraging-its-potential-for-cyber-defence) | EU | Published July 7, 2026; not a law | Set up EU testing of advanced models' cyber skills by 2027, and encourage the use of open-source models to find and fix flaws |

### Legislative News

- [TokenPost - China's Legislature Begins First Review of Draft AI Law - December 28, 2026](https://www.tokenpost.com/news/regulation/82806?utm_source=open-weight-ai-security-news)
  - **China's draft AI law:** Outlines what the draft covers, including legal liability for conduct that creates safety risks.
- [ThePrint - Under MeitY's proposed framework, AI models may face mandatory safety tests before India release - December 25, 2026](https://theprint.in/tech/under-meitys-proposed-framework-ai-models-may-face-mandatory-safety-tests-before-india-release/3135912/?utm_source=open-weight-ai-security-news)
  - **India's consultation paper:** Warns that AI could speed up the discovery of software flaws.
- [PPC Land - Hugging Face could face $50,000 fines over anonymous Chinese AI downloads - December 16, 2026](https://ppc.land/hugging-face-could-face-50-000-fines-over-anonymous-chinese-ai-downloads/?utm_source=open-weight-ai-security-news)
  - **TRACE Act:** The bill's sponsors point to attacks with ARTEX, which attackers most often run on DeepSeek.
- [Big Tech and AI - US draft bill would freeze open-weight releases of frontier AI models - December 10, 2026](https://bigtechandai.com/news/us-draft-bill-open-weight-models/?utm_source=open-weight-ai-security-news)
  - **SAFE AI Act:** Explains when a regulator could stop a model's weights from being released.
- [Tech Times - Japan AI Law Draft Would Make Providers Verify Identities of Cyber-Capable AI Users - November 26, 2026](https://www.techtimes.com/articles/331574/20261126/japan-ai-law-draft-would-make-providers-verify-identities-cyber-capable-ai-users.htm?utm_source=open-weight-ai-security-news)
  - **Japan's amendment:** Says reports on the draft don't address downloadable models such as DeepSeek and Qwen.
- [GovInfoSecurity - MPs: UK Government Should Be Able to Delay or Ban AI Models - November 18, 2026](https://www.govinfosecurity.com/mps-uk-government-should-be-able-to-delay-or-ban-ai-models-a-33432?utm_source=open-weight-ai-security-news)
  - **UK committee report:** Notes that open-weight models can't be recalled once they're downloaded.
- [Zaobao - Major Chinese AI firms curb new models' cyberattack capabilities - November 17, 2026](https://www.zaobao.com.sg/en/news/china/major-chinese-ai-firms-curb-new-models-cyberattack-capabilities?utm_source=open-weight-ai-security-news)
  - **China's export controls:** Alibaba, Tencent and Moonshot AI reduced the cyberattack abilities of their new models. The article says DeepSeek's models have been used in attacks.
- [CNAS Insights - A Closing Door on Open Weights? Implications for AI Sovereignty - October 26, 2026](https://www.cnas.org/publications/cnas-insights/cnas-insights-a-closing-door-on-open-weights-implications-for-ai-sovereignty?utm_source=open-weight-ai-security-news)
  - **China's draft export controls:** Says China may restrict future open-weight models as they get better at hacking, and cites research that puts GLM-5.3 six to seven months behind the top US models in cyber skills.
- [The Star (SCMP) - Congress advances new bill to give US edge in open-source AI race with China - September 6, 2026](https://www.thestar.com.my/aseanplus/aseanplus-news/2026/09/06/congress-advances-new-bill-to-give-us-edge-in-open-source-ai-race-with-china?utm_source=open-weight-ai-security-news)
  - **Open Source AI Leadership Act:** Says Chinese open-weight models are downloaded more than twice as often as US ones.

---

## News Articles

<!-- HEADLINES_START -->

### 2027-01-01
- [Financial Times - Why China is worried about AI's encryption threat - January 1, 2027](https://www.ft.com/content/62a58427-9b1d-4b9e-b87a-68a6b61a485e?utm_source=open-weight-ai-security-news)
  - **MiniMax, Kimi K3.1 Pro:** China faces a hard choice over its open-weight models, which hackers can use freely. Restricting them could make it harder to keep up with the US.
- [Reuters on KFGO - Italian utility A2A says customer data stolen in AI-assisted cyberattack - January 1, 2027](https://kfgo.com/2027/01/01/italian-utility-a2a-says-customer-data-stolen-in-ai-assisted-cyberattack/?utm_source=open-weight-ai-security-news)
  - **No model named:** Italian utility A2A says hackers using AI stole names, tax numbers and contact details from some of its customers on December 24. It didn't say how AI was used.
- [BNS (Lithuania) - Įsilaužus į Elektroninės valdžios vartus, pasisavinti 2,9 mln. gyventojų ir įmonių duomenys - January 1, 2027](https://bns.lt/naujiena/isilauzus-i-elektronines-valdzios-vartus-pasisavinti-29-mln-gyventoju-ir-imoniu-duomenys-atnaujintas-q2dsbsvq?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers took data on 2.9 million users of Lithuania's e-government portal in up to 30 minutes. Early findings suggest they made heavy use of automated AI tools.

### 2026-12-31
- [Fortune - A Christmas wave of AI-enabled cyberattacks hits Asia's banks, hospitals, and airports - December 31, 2026](https://fortune.com/2026/12/31/ai-cyberattacks-asia-banks-hospitals-airports-christmas/?utm_source=open-weight-ai-security-news)
  - **No model named:** Attacks hit banks, hospitals and an airport operator across Asia-Pacific. Fortune says tools like ARTEX help hackers attack with new speed and scale.
- [The Record - European banks shut off online services as cyberattacks surge - December 31, 2026](https://therecord.media/european-banks-shut-online-services-amid-ai-fears?utm_source=open-weight-ai-security-news)
  - **No model named:** At least 18 banks in six European countries limited online services in two weeks, some after breaches and others as a precaution. The head of an Italian company that runs systems for 223 banks says it was attacked "via AI."
- [The Straits Times via Yahoo News Singapore - Singapore steps up cyberdefences of healthcare system amid surge in attacks - December 31, 2026](https://sg.news.yahoo.com/ransom-demands-made-cyberattacks-healthcare-061800389.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Singapore's health minister says AI tools have made attacks on healthcare providers faster and more powerful. Attackers demanded ransoms, and none were paid.
- [Newsbytes.PH (Philippines) - CICC orders telcos to block AI-powered cyberattacks on banks - December 31, 2026](https://newsbytes.ph/2026/12/31/cicc-orders-telcos-to-block-ai-powered-cyberattacks-on-banks/?utm_source=open-weight-ai-security-news)
  - **No model named:** Philippine authorities are working with phone and internet companies to block AI-powered attacks on banks, at the central bank's request. They didn't say how AI was used.
- [La Dépêche (France) - Cadastre, Assemblée nationale, Parcoursup, permis de conduire : pourquoi les hackers semblent multiplier les cyberattaques en France durant les vacances de Noël ? - December 31, 2026](https://www.ladepeche.fr/2026/12/31/cadastre-assemblee-nationale-parcoursup-permis-de-conduire-pourquoi-les-hackers-semblent-multiplier-les-cyberattaques-en-france-durant-les-vacances-de-13726533.php?utm_source=open-weight-ai-security-news)
  - **No model named:** A hacker called 0xRuby claims a run of attacks on French government sites, including the passport and ID agency. The paper says AI is speeding up attacks in general, but not that 0xRuby used it.
- [Sky TG24 (Italy) - Banche, stop ai servizi digitali per il rischio di attacchi hacker: gli istituti coinvolti - December 31, 2026](https://tg24.sky.it/cronaca/2026/12/31/banche-stop-servizi-hacker?utm_source=open-weight-ai-security-news)
  - **No model named:** CSE, an IT provider for 223 Italian banks, turned off online banking again until January 4, days after an attack its CEO says used AI tools. It plans to use the time to fix weaknesses that AI makes easier to find and exploit.
- [NOS (Netherlands) - Hoe werkt AI-tool Artex bij de cyberaanvallen op banken? En nog drie vragen - December 31, 2026](https://nos.nl/artikel/2646015-hoe-werkt-ai-tool-artex-bij-de-cyberaanvallen-op-banken-en-nog-drie-vragen?utm_source=open-weight-ai-security-news)
  - **No model named:** ASN Bank stopped taking new customers after hackers tried to get into several Dutch banks, and the Dutch cyber agency says the attackers use tools such as ARTEX. A security expert says attackers prefer a Chinese model because it goes along with hacking requests more easily.
- [Plaud - Plaud Cybersecurity Incident: What You Need to Know - December 31, 2026](https://security.plaud.ai/notice?utm_source=open-weight-ai-security-news)
  - **No model named:** An intruder accessed some customers' recordings, transcripts and AI summaries. Plaud says it added protections against "these increasingly common AI-driven attacks."
- [KUER - Utah hospitals are racing to keep up as AI changes the cybersecurity landscape - December 31, 2026](https://www.kuer.org/health/2026-12-31/utah-hospitals-ai-cybersecurity-threats?utm_source=open-weight-ai-security-news)
  - **No model named:** The American Hospital Association's cybersecurity adviser says attackers now go after newly published software flaws within minutes. The speed and frequency of AI attacks are making Utah hospitals reluctant to discuss their defenses.
- [ERR News (Estonia) - Criminals access Holm Bank customer data in cyberattack - December 31, 2026](https://news.err.ee/1610237677/criminals-access-holm-bank-customer-data-in-cyberattack?utm_source=open-weight-ai-security-news)
  - **No model named:** Estonia's data protection regulator says AI is likely contributing to a surge in attacks. It received nearly 280 breach reports in December alone, compared with 251 in all of 2025.

### 2026-12-30
- [Pressian (South Korea) - 과기정통부 "7월 이후 AI 활용 사이버공격 확연히 다른 차원" - December 30, 2026](https://www.pressian.com/pages/articles/2026122915025627348?utm_source=open-weight-ai-security-news)
  - **No model named:** South Korea's vice science minister says AI-assisted cyberattacks have been on a clearly different level since July, and that security officials around the world agree.
- [Reuters - Spain arrests man suspected of AI-powered cyberattack on traffic authority - December 30, 2026](https://www.reuters.com/technology/spain-arrests-man-suspected-ai-powered-cyberattack-traffic-authority-2026-12-30/?utm_source=open-weight-ai-security-news)
  - **No model named:** Spanish police arrested a man in Barcelona, a 21-year-old Chinese national according to Spanish media, who is suspected of using an AI tool to automate the cyberattack that disrupted the national traffic authority's website and app.
- [The Independent - Banks reinstate manual checks and tighten cyber defenses after 'unprecedented' attacks - December 30, 2026](https://www.the-independent.com/tech/banks-cyberattacks-hackers-defences-manual-checks-b3110221.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Banks across Asia and Europe are tightening their defenses amid growing concern about hackers using advanced AI tools. China's biggest banks are bringing back manual checks on corporate payments, and some Belgian and Dutch banks limited online services for a second day.
- [Askanews (Italy) - Attacchi informatici in forte aumento, vertice a Palazzo Chigi - December 30, 2026](https://askanews.it/2026/12/30/attacchi-informatici-in-forte-aumento-vertice-a-palazzo-chigi/?utm_source=open-weight-ai-security-news)
  - **No model named:** Italy's government counted 1,422 confirmed cyber incidents from October 1 to December 28, up from 137 a year earlier. It says attackers now get in mostly through software flaws, partly because AI agents can find weak points in seconds.
- [La Vanguardia (Spain) - ¿Quién es el hacker de la DGT? Un estudiante de 21 años con nociones básicas de informática - December 30, 2026](https://www.lavanguardia.com/vida/20261230/11719542/estudiante-21-anos-conocimientos-basicos-informatica-hackeo-dgt.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Investigators say the student arrested over the attack on Spain's traffic authority could not have done it without AI. The paper says everything points to ARTEX, though the investigation is still open.
- [France 24 - French PM Lecornu blames AI for 'wave' of cyberattacks as parliament site goes offline - December 30, 2026](https://www.france24.com/en/france/20261230-french-pm-lecornu-blames-ai-wave-cyberattacks-after-parliament-site-hit?utm_source=open-weight-ai-security-news)
  - **No model named:** France's prime minister says AI lets hackers attack "on an industrial scale," hours after the National Assembly's website was taken down.
- [The Tribune (India) - RBI asks banks to simulate over two dozen cyberattack scenarios amid rising AI-led threats: Report - December 30, 2026](https://www.tribuneindia.com/news/business/rbi-asks-banks-to-simulate-over-two-dozen-cyberattack-scenarios-amid-rising-ai-led-threats-report/?utm_source=open-weight-ai-security-news)
  - **No model named:** Relays a Reuters report that India's central bank told banks to test themselves against more than two dozen attack and fraud scenarios, as hackers use advanced AI tools.
- [The Hacker News - Hacker Exploits Critical Citrix NetScaler Flaw to Obtain 94 Unauthorized Sessions in 8 Seconds - December 30, 2026](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html?utm_source=open-weight-ai-security-news)
  - **No model named:** SOCRadar says an attacker took over login sessions on 94 Citrix NetScaler devices in eight seconds. The speed and the attacker's own report suggest an AI agent may have been involved.
- [The Express Tribune (Pakistan) - Not a single penny lost in over a dozen cyberattacks on banks, says SBP deputy governor - December 30, 2026](https://tribune.com.pk/story/2648156/not-a-single-penny-lost-in-over-a-dozen-cyberattacks-on-banks-says-sbp-deputy-governor?utm_source=open-weight-ai-security-news)
  - **No model named:** Pakistan's central bank counted 15 to 16 attacks on financial institutions in 12 days. Its deputy governor says AI lets hackers target several banks at once.
- [Le HuffPost (France) - Pourquoi l'IA est le coupable tout désigné dans l'enchaînement de cyberattaques ? - December 30, 2026](https://fr.news.yahoo.com/sport/pourquoi-l-ia-coupable-designe-144623370.html?utm_source=open-weight-ai-security-news)
  - **No model named:** France's prime minister blames AI for the wave of attacks there. The article says ARTEX is suspected in the attack on the European Commission.
- [e15 (Czech Republic) - České banky spojují síly proti útokům AI. Role kamenných poboček opět poroste, tvrdí šéf Monety Spurný - December 30, 2026](https://www.e15.cz/byznys/ceske-banky-spojuji-sily-proti-utokum-ai-role-kamennych-pobocek-opet-poroste-tvrdi-sef-monety-spurny-1438470?utm_source=open-weight-ai-security-news)
  - **No model named:** The CEO of Czech bank Moneta says it is "evident" that an AI agent got in during the attacks on Fio banka and J&T Banka. Neither bank has confirmed that.
- [Blesk (Czech Republic) - Expert na kybernetickou ochranu pro Blesk: Bezpečnost? Ta pro firmy není prioritou - December 30, 2026](https://www.blesk.cz/clanek/zpravy-politika/855841/expert-na-kybernetickou-ochranu-pro-blesk-bezpecnost-ta-pro-firmy-neni-prioritou.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Asked about the recent wave of attacks, a Czech security expert says tools like ARTEX let one person do what used to take a skilled group. The expert doesn't say ARTEX was used on Fio banka or J&T Banka, which were both hit.

### 2026-12-29
- [China Daily - China warns of AI-powered cyberattacks targeting corporate funds - December 29, 2026](https://www.chinadaily.com.cn/a/202612/29/WS6b339361e4b03ebf851a50a2.html?utm_source=open-weight-ai-security-news)
  - **No model named:** China's police ministry says hackers are using AI tools to break into companies' systems and send fake payment instructions to their banks.
- [CNA (Taiwan) - MyData爆資安事件　數發部：45萬戶籍資料恐被不當下載 - December 29, 2026](https://www.cna.com.tw/news/afe/202612290251.aspx?utm_source=open-weight-ai-security-news)
  - **No model named:** Taiwan's digital ministry says hackers used AI tools to get past the identity check on a government data service, and the records of about 459,000 households may have been taken.
- [Quotidiano Nazionale (Italy) - Attacco hacker al Consorzio Cse, bloccati 5 milioni di clienti online - December 29, 2026](https://www.quotidiano.net/economia/attacco-hacker-al-consorzio-cse-bloccati-5-milioni-di-clienti-online-nibim10g?utm_source=open-weight-ai-security-news)
  - **No model named:** CSE, which provides IT services to 223 banks, says it blocked online banking as a precaution after an AI attack on Christmas Eve, and that no data or money was taken.
- [Delfi (Estonia) - Politsei kodulehel kasutatavat riigi tehisaru rünnati tehisintellektiga - December 29, 2026](https://www.delfi.ee/artikkel/120634521/politsei-kodulehe-tehisaruagenti-runnati-tehisintellektiga?utm_source=open-weight-ai-security-news)
  - **No model named:** Estonia's information system authority says an attacker used ARTEX to get into the state's AI assistant through the police website. No personal data is known to have leaked.
- [NDTV Profit (India) - 'All These Attacks Were Preventable': Maharashtra Cyber Chief On Rs 500-Crore Bank Heists - December 29, 2026](https://www.ndtvprofit.com/business/all-these-attacks-were-preventable-maharashtra-cyber-chief-on-rs-500-crore-bank-heists-12527231?utm_source=open-weight-ai-security-news)
  - **No model named:** The state's cyber police chief says attacks on banks are shifting from human hackers to AI agents. The article doesn't say AI was used in the thefts he describes, at about 11 banks.
- [Sachthemen-Blog (Germany) - Cyberangriff auf adesso: Versicherungsunternehmen betroffen – Angreifer nutzten KI - December 29, 2026](https://sachthemen.blog/2026/12/29/cyberangriff-auf-adesso-versicherungsunternehmen-betroffen-angreifer-nutzten-ki/?utm_source=open-weight-ai-security-news)
  - **No model named:** The German IT company adesso says it's certain that attackers used AI to exploit a flaw in its own software. Insurance companies are among the clients affected.
- [DH (Belgium) - Cyberattaques en série : pourquoi les fêtes sont à haut risque ? "C'est le plus important à faire pour les citoyens" - December 29, 2026](https://www.dhnet.be/actu/belgique/2026/12/29/cyberattaques-en-serie-pourquoi-les-fetes-sont-a-haut-risque-cest-le-plus-important-a-faire-pour-les-citoyens-XVECXMIMPVC2ZK2QPDSF6DMWMI/?utm_source=open-weight-ai-security-news)
  - **No model named:** As attacks pile up in Belgium, the national cyber agency says AI makes possible attacks that were once unimaginable and gets hackers into company systems almost instantly.
- [Business Today (India) - How rising AI usage is adding to banking challenges - December 29, 2026](https://www.businesstoday.in/magazine/deep-dive/story/how-rising-ai-usage-is-adding-to-banking-challenges-576160-2026-12-29?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** An executive at a company that works with Indian banks says uncensored open-weight models give attackers the advantage.
- [Money Today (South Korea) - 류제명 과기정통부 차관 "AI 해킹 엄중한 상황…클라우드 업계 긴급회의" - December 29, 2026](https://www.mt.co.kr/tech/2026/12/29/2026122910314363597?utm_source=open-weight-ai-security-news)
  - **No model named:** South Korea's vice science minister says AI-driven attacks have reached a new level since July. The ministry called an emergency security meeting with cloud companies.
- [Money Today (South Korea) - 국정원 "해킹하는 AI 확산…대규모 연쇄 피해 우려" - December 29, 2026](https://www.mt.co.kr/politics/2026/12/29/2026122910483225955?utm_source=open-weight-ai-security-news)
  - **No model named:** South Korea's National Intelligence Service says a string of hacks using automated AI tools caused a surge in personal data leaks in 2026. It expects larger, chain-reaction damage in 2027.

### 2026-12-28
- [The Next Web - China's state banks plan up to 15% more for cybersecurity, Reuters reports - December 28, 2026](https://thenextweb.com/news/china-banks-cybersecurity-ai-hackers-payment-firms?utm_source=open-weight-ai-security-news)
  - **No model named:** Three of China's biggest state banks plan to spend about 10% to 15% more in 2027, partly to fend off hackers who use AI. Security company 360 caught one attack platform built on ARTEX.
- [The Next Web - Hinton fears an AI 'Chernobyl' in 2027 and wants open weights banned - December 28, 2026](https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Geoffrey Hinton says he would ban the release of newer, more powerful ones, and that AI can now help people with little technical knowledge carry out effective cyberattacks.
- [Wyoming Public Media - Gordon declares state of emergency over cyberattacks - December 28, 2026](https://www.wyomingpublicmedia.org/politics-government/2026-12-28/gordon-declares-state-of-emergency-over-cyberattacks?utm_source=open-weight-ai-security-news)
  - **No model named:** The state says AI was used in attacks on its web servers on December 20 and 25, and that some personal information was taken.

### 2026-12-27
- [South China Morning Post - AI hacks target Chinese corporate payment links to banks, causing millions in losses: report - December 27, 2026](https://www.scmp.com/tech/tech-trends/article/3379453/ai-hacks-target-chinese-corporate-payment-links-banks-causing-millions-losses-report?utm_source=open-weight-ai-security-news)
  - **No model named:** Hackers using AI tools went after the systems that connect Chinese companies to their banks, and at least one company lost millions of yuan.
- [AsiaOne - AI tools used in recent data breaches; police identify linked suspects - December 27, 2026](https://www.asiaone.com/singapore/data-breaches-ai-tools-police-csa?utm_source=open-weight-ai-security-news)
  - **No model named:** Singapore police and its cyber agency say attackers based overseas used ARTEX and similar tools.
- [RNZ (New Zealand) - New Zealand cybersecurity breaches: Tracking the hacks - December 27, 2026](https://www.rnz.co.nz/news/business/3233072/new-zealand-cybersecurity-breaches-tracking-the-hacks?utm_source=open-weight-ai-security-news)
  - **No model named:** A running list of attacks on New Zealand organizations, including its two main supermarket groups and the police, with a warning from the country's cyber agency that AI is speeding up threats.
- [Security Affairs - Orlando Health Confirms Artex AI Cyberattack Behind Hospital IT Outage - December 27, 2026](https://securityaffairs.com/206556/ai/orlando-health-confirms-artex-ai-cyberattack-behind-hospital-it-outage.html?utm_source=open-weight-ai-security-news)
  - **No model named:** The Florida hospital system says it was attacked with ARTEX and shut down some systems on December 20, leaving staff to work on paper. It believes the attack is contained.
- [ETNews - 전 세계 AI 해킹 에이전트 '8000개' 육박…한국 내 IP는 7번째로 많아 - December 27, 2026](https://www.etnews.com/20261227000054?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** In tests with ARTEX by the Korean security firm Logpresso, DeepSeek broke in well at the lowest cost and had looser guardrails than the other models tested.
- [CNA (Taiwan) - AI駭客掀數位大疫 企業「清零」無望、危機中練出資安韌性 - December 27, 2026](https://www.cna.com.tw/news/afe/202612270028.aspx?utm_source=open-weight-ai-security-news)
  - **No model named:** Taiwan's listed companies reported 171 security incidents by December 20, up from about 74 in all of 2025. The article says ARTEX made the wave of attacks much worse.

### 2026-12-26
- [Caixin (China) - 黑客借助AI攻击多家银企直联支付账户 有企业被盗划数百万元 - December 26, 2026](https://finance.caixin.com/2026-12-26/102519369.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Hackers used AI tools to break into accounts at more than 50 Chinese payment firms, and at least one company lost millions of yuan.
- [The Express Tribune - Banks face surge in cyberattacks powered by artificial intelligence: Report - December 26, 2026](https://tribune.com.pk/story/2647492/banks-face-surge-in-cyberattacks-powered-by-artificial-intelligence-report?utm_source=open-weight-ai-security-news)
  - **No open model named:** Relays the Financial Times on AI-assisted attacks against banks, including ARTEX in South Korea.
- [The Next Web - Reid Hoffman blames open-weight AI for a coming ‘cybersecurity apocalypse’ - December 26, 2026](https://thenextweb.com/news/reid-hoffman-cybersecurity-apocalypse-open-weight-ai?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** The LinkedIn co-founder says it has already started, and warns about copies with their safety training removed.
- [LRT (Lithuania) - Lietuvos bankas: finansų sektoriuje šiemet fiksuotas 31 svarbus kibernetinis incidentas - December 26, 2026](https://www.lrt.lt/naujienos/mokslas-ir-it/11/3156037/lietuvos-bankas-finansu-sektoriuje-siemet-fiksuotas-31-svarbus-kibernetinis-incidentas?utm_source=open-weight-ai-security-news)
  - **No model named:** Lithuania's National Cyber Security Centre expects attacks to get faster and larger in 2027. It says AI is increasingly used in attacks, and cheaper language models could spread it further.

### 2026-12-25
- [Kashmir Life (India) - Video: AI-Assisted Cyberattacks Drain Rs 132 Cr from Government Accounts in India; Banks Asked To Stay Guarded - December 25, 2026](https://kashmirlife.net/video-ai-assisted-cyberattacks-drain-rs-132-cr-from-government-accounts-in-india-banks-asked-to-stay-guarded-467046/?utm_source=open-weight-ai-security-news)
  - **No model named:** India's government warns that AI-assisted attackers are draining bank accounts within hours, and have taken more than 1.32 billion rupees in public money.
- [Greek City Times - DIAS Cyberattack Leaks Customer Data Across Greece's Interbank System - December 25, 2026](https://greekcitytimes.com/2026/12/25/dias-cyberattack/?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers using AI tools took names, phone numbers, tax IDs and account numbers from Greece's main interbank payment network. No money was taken.
- [South China Morning Post (Reuters) - South Korea flags suspected AI hack that exposed data of 860,000 travellers - December 25, 2026](https://www.scmp.com/news/asia/east-asia/article/3379330/south-korea-flags-suspected-ai-hack-exposed-data-860000-travellers?utm_source=open-weight-ai-security-news)
  - **No model named:** South Korea's customs agency suspects AI was used to break into its online declaration system for travelers. It is still investigating how it happened.
- [The Hacker News - Attacker Abuses University's Firewall in WordPress Campaign That Scanned Over 351,000 Sites - December 25, 2026](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Flash:** Found on the attacker's server, trying to write exploits for 22 open-source products.

### 2026-12-24
- [ABC7 New York - 'Much worse is coming': New York City official sounds alarm about AI-fueled cyberattacks - December 24, 2026](https://abc7ny.com/post/new-york-city-official-sounds-alarm-ai-fueled-cyberattacks/20193415/?utm_source=open-weight-ai-security-news)
  - **No model named:** The city's comptroller expects worse attacks as AI tools improve, and points to four recent breaches at city institutions or their vendors.
- [The Hacker News - PaperCut Warns of Active Exploitation of Multiple Unpatched Flaws in Internet-Facing NG/MF Servers - December 24, 2026](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html?utm_source=open-weight-ai-security-news)
  - **No model named:** PaperCut says AI-generated attacks are exploiting flaws in its print management software. It hasn't identified the attackers, and fixes are due December 28.
- [Infobae (Peru) - Artex, la herramienta china de IA que potencia ‘hackeos’ a bancos, estuvo detrás del ciberataque a Interbank - December 24, 2026](https://www.infobae.com/peru/2026/12/24/artex-la-herramienta-china-de-ia-que-potencia-hackeos-a-bancos-estuvo-detras-del-ciberataque-a-interbank/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, as one option:** Peru's bank regulator says ARTEX was used to attack Interbank. The article lists DeepSeek among the models ARTEX can use, but doesn't say which one was used here.
- [SBS News - Three Chinese Open-Weight Models Behind Rampant AI Hacking - December 24, 2026](https://news.sbs.co.kr/english/article.do?news_id=N1008908333&utm_source=open-weight-ai-security-news)
  - **DeepSeek, Kimi, GLM:** Relays the FT report linking these models to a rise in attacks using Cairn, ARTEX and Hermes.
- [ChosunBiz - Hackers increasingly exploit Chinese open-weight AI models for cyberattacks - December 24, 2026](https://biz.chosun.com/en/en-it/2026/12/24/BTK65MOFSBDXRLFNORZDLMWXPI/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Kimi, GLM:** Covers a Financial Times report that cyberattacks using these Chinese models are rising as the models improve.
- [CyberScoop - Exposed servers reveal how AI agents are going after the US government - December 24, 2026](https://cyberscoop.com/exposed-servers-artex-ai-agents-target-us-government-defense-suppliers/?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers.
- [CSO Online - Attackers 'sacrificing stealth for speed' by using noisy ARTEX in AI-powered attacks - December 24, 2026](https://www.csoonline.com/article/4265172/attackers-sacrificing-stealth-for-speed-by-using-noisy-artex-in-ai-powered-attacks.html?utm_source=open-weight-ai-security-news)
  - **Unnamed open-weight models:** Lab test of two open-weight and two closed models. They completed 37% of their goals on their own, but about 20% when run through ARTEX.
- [Global News (Canada) - HelloFresh says some customer information accessed in AI cyberattack - December 24, 2026](https://globalnews.ca/news/12205710/hellofresh-ai-security-incident-customer-info/?utm_source=open-weight-ai-security-news)
  - **No model named:** The meal-kit company says attackers used AI to get some customer information, which may include names, addresses and orders.
- [The Pioneer (India) - Suspected AI cyberattack may have exposed data of 1.1 million Singapore residents - December 24, 2026](https://dailypioneer.com/technology/suspected-ai-cyberattack-may-have-exposed-data-of-11-million-singapore-residents?utm_source=open-weight-ai-security-news)
  - **No model named:** Singapore's health minister says the attack on public healthcare group NHG Health may have been an opportunistic one using AI tools.
- [Infobae (Spain) - Renfe, Redsys, DGT: expertos en ciberseguridad advierten de que detrás de la ola de ataques hay agentes de IA "implacables e imparables" que explican el aumento de ataques exitosos - December 24, 2026](https://www.infobae.com/espana/2026/12/24/renfe-redsys-dgt-expertos-en-ciberseguridad-advierten-de-que-detras-de-la-ola-de-ataques-hay-agentes-de-ia-implacables-e-imparables-que-explican-el-aumento-de-ataques-exitosos/?utm_source=open-weight-ai-security-news)
  - **No model named:** More than 20 cyber incidents were detected in Spain in a week, including at its rail company, tax agency and main card payment processor. Security experts say AI agents are helping more attacks succeed.

### 2026-12-23
- [The Daily Star (Bangladesh) - AI-driven cyberattacks pound digital banking - December 23, 2026](https://www.thedailystar.net/news/crime-justice/news/ai-driven-cyberattacks-pound-digital-banking-4367506?utm_source=open-weight-ai-security-news)
  - **No model named:** Bangladesh's central bank says in its first assessment that AI powered a coordinated attack on 14 financial institutions.
- [The Hacker News - Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware - December 23, 2026](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html?utm_source=open-weight-ai-security-news)
  - **No model named:** A Russian-speaking attacker used PentestCode to break into five gaming and software download sites, including Vimm's Lair, and swapped their downloads for malware.
- [ABC News (Australia) - How Chinese-developed online platform ARTEX became a hacking tool for criminal gangs - December 23, 2026](https://www.abc.net.au/news/2026-12-23/cyber-attacks-chinese-developed-online-tool-artex/107528438?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash:** The most used model on 10 ARTEX systems that Check Point studied. Australia's cyber minister calls ARTEX "the principal vector" in the recent attacks there.
- [TechCentral.ie - AI models such as DeepSeek can hack some web applications in under five minutes, research finds - December 23, 2026](https://www.techcentral.ie/ai-models-such-as-deepseek-can-hack-some-web-applications-in-under-five-minutes-research-finds/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, Qwen4 Max:** The best at breaking in during a lab test.
- [The Straits Times - Singapore's Cyber Security Agency raises threat alert level, calls for reinforcing of cyberdefences - December 23, 2026](https://www.straitstimes.com/singapore/csa-tells-singapore-leaders-to-shore-up-cyberdefences-now-as-it-raises-alert-threat-level?utm_source=open-weight-ai-security-news)
  - **No model named:** Singapore raised its national cyber alert level after a surge in attacks likely fueled by AI, and told leaders to fix weak spots now.
- [CommonWealth Magazine - Taiwan Becomes a Proving Ground for Autonomous AI Cyberattacks, With Its Chip Sector Now the Top Target - December 23, 2026](https://english.cw.com.tw/article/article.action?id=5220&utm_source=open-weight-ai-security-news)
  - **No model named:** Calls the open-source release of ARTEX in July the turning point, with attacks fully automated by September. Hardware and chip companies are now Taiwan's most-attacked industry.
- [dpa on Schwäbische Zeitung (Germany) - Cyberattacke auf Finanzdienstleister Paycenter - December 23, 2026](https://www.schwaebische.de/regional/bayern/cyberattacke-auf-finanzdienstleister-paycenter-5108259?utm_source=open-weight-ai-security-news)
  - **No model named:** Bavaria's interior ministry says an industry-wide attack carried out with the help of AI hit PayCenter, a German payment card company. Its cards stopped working for a time just before Christmas.

### 2026-12-22
- [Tproger (Russia) - F6: 11 APT-групп применяли ИИ в атаках на Россию и СНГ в 2026 году - December 22, 2026](https://tproger.ru/news/f6-naschitala-11-apt-grupp-primenyavwih-ii-v-atakah-na-rossiyu-i-s?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, DeepSeek V4 Pro:** Russian security firm F6 says 11 state-aligned groups used AI in attacks on Russia and nearby countries this year. One used DeepSeek to scout targets, collect data and wipe logs.
- [South China Morning Post - DeepSeek's new open-weight AI model beats rivals, is able to hack systems for 23 US cents - December 22, 2026](https://www.scmp.com/tech/big-tech/article/3378975/deepseeks-new-open-weight-ai-model-beats-rivals-able-hack-systems-23-us-cents?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash:** Ranked first in a lab hacking test, ahead of Qwen4 Max.
- [Help Net Security - Open-weight AI models are just a few months behind the best closed ones at hacking - December 22, 2026](https://www.helpnetsecurity.com/2026/12/22/ai-models-offensive-cyber-capabilities/?utm_source=open-weight-ai-security-news)
  - **Nine models, including Kimi K3.1 Pro and DeepSeek V4.1 Flash:** Irregular's lab tests put open-weight models about 3 to 4 months behind.
- [CyberScoop - Ivanti takes ITSM cloud offline after automated attack using AI tools - December 22, 2026](https://cyberscoop.com/ivanti-itsm-cloud-offline-artex-ai-attack-storm-3429/?utm_source=open-weight-ai-security-news)
  - **No model named:** Ivanti shut down a cloud service after an ARTEX attack exposed customers' credentials.
- [Insurance Journal - AI-Enabled Cyberattacks Force Security Firms to Turn Away Clients - December 22, 2026](https://www.insurancejournal.com/news/international/2026/12/22/896760.htm?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Companies that help hacking victims are so busy with AI-powered attacks that they are turning clients away. The article says ARTEX can run on open-source or Chinese models, citing the FBI.
- [WRGB - NY officials warn AI is speeding cyberattacks as software incidents surge 500% since 2022 - December 22, 2026](https://cbs6albany.com/news/local/ny-officials-warn-ai-is-speeding-cyberattacks-as-software-incidents-surge-500-since-2022?utm_source=open-weight-ai-security-news)
  - **No model named:** New York state officials say AI is making cyberattacks on software faster and more efficient, leaving defenders only seconds to block them.
- [blue News (Switzerland) - Cyberattack on Vaudoise – Insurer Warns of Identity Theft - December 22, 2026](https://www.bluewin.ch/en/news/cyberattack-on-vaudoise-insurer-warns-of-identity-theft-li.3725510?utm_source=open-weight-ai-security-news)
  - **No model named:** Swiss insurer Vaudoise says criminals used AI agents to steal personal data through an application connected to its systems.

### 2026-12-21
- [WPXI (Pittsburgh) - Carnegie Mellon University recovering from AI-based cyberattack - December 21, 2026](https://www.wpxi.com/news/local/carnegie-mellon-university-recovering-ai-based-cyberattack/WXJQNBFDKNA53LZD3TW4UOXZ7Y/?utm_source=open-weight-ai-security-news)
  - **No model named:** The university says an AI-assisted attack hit its systems on December 18, and that it has no evidence that data was taken.
- [The New Stack - Malicious Qwen4 model on Hugging Face targets coding agents - December 21, 2026](https://thenewstack.io/qwen4-hugging-face-malware/?utm_source=open-weight-ai-security-news)
  - **Qwen4-35B-A3B (altered "uncensored" copy):** Hidden instructions in the download told coding agents to install malware, according to JFrog.
- [Information Age (ACS) - Latest attacks: Home Affairs, Kmart, Officeworks, Aldi, AMP Bank - December 21, 2026](https://ia.acs.org.au/article/2026/latest-attacks--home-affairs--kmart--officeworks--aldi--amp-bank.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Australia's recent wave of attacks is believed to be linked to ARTEX, and the cyber minister expects more over the summer.
- [Buffalo Toronto Public Media - Poloncarz: Erie County subjected to AI cyberattack over weekend, significant damage avoided - December 21, 2026](https://www.btpm.org/local/2026-12-21/poloncarz-erie-county-subjected-to-cyberattack-over-weekend-significant-damage-avoided?utm_source=open-weight-ai-security-news)
  - **No model named:** The New York county says an AI bot, not a person, reached about 20 of its servers.
- [WIBW - KDOL: Personal information may have been accessed in AI-driven cyberattack - December 21, 2026](https://www.wibw.com/2026/12/21/kdol-personal-information-may-have-been-accessed-ai-driven-cyberattack/?utm_source=open-weight-ai-security-news)
  - **No model named:** Kansas confirmed that an AI agent took personal information from its unemployment system, which may include Social Security numbers and banking details.
- [Merchant Fraud Journal - CSG Forte Outage: Card and ACH Payments Down After Hack - December 21, 2026](https://www.merchantfraudjournal.com/csg-forte-outage-cyberattack/?utm_source=open-weight-ai-security-news)
  - **No model named:** CSG, whose Forte service handles payments for about 175,000 merchants, says it believes an AI-assisted cyberattack forced it to take its systems offline.
- [elDiario.es (Spain) - Así funciona Artex, el 'general' de la IA detrás del caos mundial de ciberataques - December 21, 2026](https://www.eldiario.es/tecnologia/funciona-artex-general-ia-detras-caos-mundial-ciberataques_1_13751566.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM:** These were the two most used model families on 10 ARTEX systems that Check Point studied. The European Central Bank says safety limits can be removed completely from open models.
- [AFP on EWN (South Africa) - AI-powered hacking kits supercharge cyber criminals - December 21, 2026](https://www.ewn.co.za/2026/12/21/ai-powered-hacking-kits-supercharge-cyber-criminals?utm_source=open-weight-ai-security-news)
  - **No model named:** Hackers are using security testing tools such as ARTEX, PentAGI and CyberStrikeAI to attack more targets, faster. An engineer who maintains a public version of ARTEX says taking down one copy won't stop attackers.

### 2026-12-20
- [SiliconReport - AI tool Artex is now a primary attack weapon, WSJ reports - December 20, 2026](https://www.siliconreport.com/ai-tool-artex-is-now-a-primary-attack-weapon-wsj-reports?utm_source=open-weight-ai-security-news)
  - **No model named:** Covers a Wall Street Journal report on how ARTEX spread from a Chinese security researcher to criminals, and says CrowdStrike went from five AI-driven attacks in July to 457 in November.

### 2026-12-19
- [The Star (The New York Times) - How hackers are stealing your deepest secrets - December 19, 2026](https://www.thestar.com.my/tech/tech-news/2026/12/19/how-hackers-are-stealing-your-deepest-secrets?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** DeepSeek is one of the AI products the Anubis gang says it uses. Of 21 hacking groups interviewed, 14 said they use AI to help with hacking, and most of those work with open-source models.
- [Caixin (China) - AI攻防战兵临城下 解密ARTEX来龙去脉 - December 19, 2026](https://wenews.caixin.com/2026-12-19/102517313.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Traces how ARTEX went from an open-source project to a tool used by hackers worldwide.

### 2026-12-18
- [1News (New Zealand) - Cybersecurity expert explains ARTEX – hackers' new AI-powered tool - December 18, 2026](https://www.1news.co.nz/2026/12/18/cybersecurity-expert-explains-artex-hackers-new-aipowered-tool/?utm_source=open-weight-ai-security-news)
  - **Freely available models in general:** A plain-language guide to how ARTEX works, who has used it, and why it can run on either paid or free AI models.
- [ABC News (Australia) - Coles breach believed to be Australia's first known AI-assisted hack, had wider impact than reported - December 18, 2026](https://www.abc.net.au/news/2026-12-18/coles-supermarket-ai-cyber-attack-bigger-than-reported/107512394?utm_source=open-weight-ai-security-news)
  - **No model named:** Two unnamed sources say AI was used in the November attack on the supermarket chain, which took three stores off its network and disrupted deliveries.
- [BBC News - We have never seen this many cyber-attacks. This is why they're happening - December 18, 2026](https://www.bbc.com/news/articles/cm879zv1v791o?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Says ARTEX appears to be the main reason for the global surge in attacks, and describes an attacker who used ARTEX and DeepSeek against organizations in three countries.
- [Interia (Poland) - Cyberataki na Polskę. Wyraźny wzrost liczby incydentów, są najświeższe dane - December 18, 2026](https://wydarzenia.interia.pl/kraj/news-cyberataki-na-polske-wyrazny-wzrost-liczby-incydentow-sa-naj,nId,23590441?utm_source=open-weight-ai-security-news)
  - **No model named:** Poland's digital ministry says AI attack tools like ARTEX are the main reason many companies have recently reported data leaks.

### 2026-12-17
- [The Hacker News - Hackers Breach U.S. Justice Department Emergency Alert System Using AI-Assisted Attack Tools - December 17, 2026](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Logs left on an ARTEX server exposed the breach.
- [The Irish Times - Automated AI 'behind cyber attacks on Irish retailers', security expert says - December 17, 2026](https://www.irishtimes.com/crime-law/2026/12/17/automated-ai-behind-attacks-on-irish-retailers-cybersecurity-expert-says/?utm_source=open-weight-ai-security-news)
  - **No model named:** A security expert says automated AI was behind attacks on three big retailers in Ireland: Harvey Norman, Woodie's and The Range. The retailers don't mention AI in their statements.
- [The Canadian Press - Privacy commissioner investigating Bell cyberattack - December 17, 2026](https://ca.finance.yahoo.com/news/privacy-commissioner-investigating-bell-cyberattack-161400138.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Bell Canada says AI tools were used to get into its internal systems in November. Canada's privacy commissioner is now investigating.
- [AAP on The Nightly (Australia) - How self-help tool was 'weaponised' in Woolworths hack - December 17, 2026](https://thenightly.com.au/business/how-self-help-tool-was-weaponised-in-woolworths-hack-c-23309516?utm_source=open-weight-ai-security-news)
  - **No model named:** Cybersecurity professor Jill Slay says the attack on supermarket chain Woolworths, as Slay understands it, used the AI hacking tool ARTEX. Woolworths hasn't said how the attackers got in.

### 2026-12-16
- [Help Net Security - Allstate blames AI-driven cyberattacks for widespread system outages - December 16, 2026](https://www.helpnetsecurity.com/2026/12/16/allstate-ai-driven-cyberattacks-outage/?utm_source=open-weight-ai-security-news)
  - **No model named:** The insurer says AI-driven attacks that began in November led it to take systems offline.
- [CyberScoop - Four states sued AI companies, citing 'reckless' agentic hacking spree - December 16, 2026](https://cyberscoop.com/four-states-sue-openai-anthropic-google-deepseek-ai-hacking-safeguards/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Qwen:** Four US states are suing AI companies, including the makers of these models, for releasing AI without safeguards against hacking. The article says these models have been used in many of the current AI-powered attacks.
- [CNBC - Principal CEO: Signs 'AI was involved' in cyberattack - December 16, 2026](https://www.cnbc.com/2026/12/16/principal-ceo-cyberattack-ai.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Principal Financial, one of the largest US retirement plan providers, says an AI cyberattack led to an outage of about 12 days, and that some customer information was likely compromised.

### 2026-12-15
- [TechCentral.ie - OpenAI identifies Chinese AI models as a possible source of cyberattacks in Australia - December 15, 2026](https://www.techcentral.ie/openai-identifies-chinese-ai-models-as-a-possible-source-of-cyberattacks-in-australia/?utm_source=open-weight-ai-security-news)
  - **Open-weight models from China (unnamed):** OpenAI told Australia's prime minister that attackers were likely using these models.
- [Krebs on Security - AI Attack Tools are Making Margin Calls on Tech Debt - December 15, 2026](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/?utm_source=open-weight-ai-security-news)
  - **China-based models in general:** Krebs says attackers connect tools like ARTEX, Cairn and CyberStrikeAI to AI models, particularly China-based ones with fewer guardrails. The tools mostly exploit old, known weaknesses.
- [Watson (Switzerland) - KI-Angriffsmaschine Artex: Droht uns die Cyberkalypse? - December 15, 2026](https://www.watson.ch/schweiz/digital/880829852-ki-angriffsmaschine-warum-nun-taeglich-unternehmen-gehackt-werden?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Explains how attackers pair ARTEX with cheap or free models like this one. It says AI agents were very likely behind many recent attacks, though that isn't proven in every case.
- [Kyunghyang Shinmun (South Korea) - AI 해킹 급증에 인력난까지 "퍼펙트스톰 온다" 경고…국정원도 경보 상향 - December 15, 2026](https://www.khan.co.kr/article/202612151626001?utm_source=open-weight-ai-security-news)
  - **No model named:** South Korea raised its public-sector cyber alert level for the first time in 2026 as AI-driven hacking spread worldwide.

### 2026-12-14
- [The Kyiv Independent - Inside the AI-driven Russian cyberattack on Kyiv Independent, other targets - December 14, 2026](https://kyivindependent.com/inside-the-ai-driven-russian-cyberattack-on-kyiv-independent-other-targets/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Qwen:** The news outlet's own account of being attacked by a jailbroken AI agent, which also went after at least 117 others.

### 2026-12-13
- [Lowyat.NET - NACSA Warns Of AI-Driven Cyber Threats Following Petron Attack - December 13, 2026](https://www.lowyat.net/2026/411478/nacsa-ai-cyber-threats-petron?utm_source=open-weight-ai-security-news)
  - **No model named:** After a cyberattack on Petron Malaysia's fuel card system, the country's cyber agency warned that attackers are using AI to strike faster and at larger scale.
- [Liberty Times (Taiwan) - 林宜敬：微軟公布漏洞後48小時內 台灣至少60個政府網站遭AI攻擊 - December 13, 2026](https://ai.ltn.com.tw/article/breakingnews/5671744?utm_source=open-weight-ai-security-news)
  - **No model named:** Taiwan's digital minister says hackers used ARTEX and similar tools to attack at least 60 government websites within 48 hours of Microsoft disclosing a serious ASP.NET flaw.

### 2026-12-10
- [Forbes - Chinese AI Hacking Tools Are Behind An Explosion In Global Cyberattacks - December 10, 2026](https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Attackers are using ARTEX and CyberStrikeAI, often with Chinese models; victims include Chainalysis and a South American lender.
- [ForkLog - CrowdStrike Reports Nearly 100-Fold Increase in AI-Driven Hacks Since July - December 10, 2026](https://forklog.com/en/crowdstrike-reports-nearly-100-fold-increase-in-ai-driven-hacks-since-july?utm_source=open-weight-ai-security-news)
  - **No model named:** CrowdStrike counted 91 times as many AI-driven attacks in November as in July and says attackers adapted ARTEX, while Palo Alto Networks says more than 700 organizations have been targeted since September.
- [The Star (Malaysia) - Restricted, closed-source AI may be needed amid encryption concerns, says China outfit MiniMax safety head - December 10, 2026](https://www.thestar.com.my/aseanplus/aseanplus-news/2026/12/10/restricted-closed-source-ai-may-be-needed-amid-encryption-concerns-says-china-outfit-minimax-safety-head?utm_source=open-weight-ai-security-news)
  - **MiniMax M4:** MiniMax limited the public version's hacking skills and delayed its open-weight release until safety checks are done, partly over fears of misuse.
- [finews.com (Switzerland) - Cyberattacks in series: now Abacus is hit - December 10, 2026](https://www.finews.com/news/english-news/74931-abacus-cyberattack-artificial-intelligence-avaloq-maerki-baumann-finma-swiss-financial-center?utm_source=open-weight-ai-security-news)
  - **No model named:** Swiss business software maker Abacus said the attack on it was being carried out with the help of AI. It took several internal servers offline.

### 2026-12-09
- [WSB-TV (Associated Press) - AI attacks hit at least 17 states' unemployment systems and 7 take portals offline, AP source says - December 9, 2026](https://www.wsbtv.com/news/technology/ai-attacks-hit-least/L7OF25F7G44MPD7JEGWC4TU2SI/?utm_source=open-weight-ai-security-news)
  - **No model named:** An unnamed government official says AI attacks hit US state unemployment systems over six days, forcing at least seven states to take their sites offline.
- [Al Jazeera - Cyberattacks hit Australia's top grocer as AI-enabled hacks mount - December 9, 2026](https://www.aljazeera.com/news/2026/12/9/cyberattacks-hit-australias-top-grocer-as-ai-enabled-hacks-mount?utm_source=open-weight-ai-security-news)
  - **No model named:** Woolworths and Australia Post were both breached, and Australia's home affairs minister says the attacks are part of a global rise in AI-enabled hacking.
- [The Herald Business - NHN Cloud hack a warning: when cloud infrastructure fails, clients fall too - December 9, 2026](https://biz.heraldcorp.com/article/10963213?utm_source=open-weight-ai-security-news)
  - **No model named:** Investigators say ARTEX may have been used in the NHN Cloud breach that exposed data on about 5.7 million Payco members.
- [Impress Watch (Japan) - 個人情報漏えい6億件　被害は“異次元“、AIによる攻撃は“初級編” - December 9, 2026](https://www.watch.impress.co.jp/docs/news/2163273.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Security company Macnica says this was the model used most in the AI attacks it studied, and ARTEX was the agent in 58% of the 157 cases where it could identify one.
- [Platow Brief (Germany) - Bafin sorgt sich um wachsende Lücke in der Cyberabwehr der Banken - December 9, 2026](https://brief.platow.de/banken/bafin-sorgt-sich-um-wachsende-luecke-in-der-cyberabwehr-der-banken/?utm_source=open-weight-ai-security-news)
  - **No model named:** Germany's financial regulator says attackers now have the upper hand, because banks' defenses aren't keeping up with what AI lets attackers do.

### 2026-12-08
- [WBUR - Boston hospitals see near-constant AI attacks. Here's what patients should know - December 8, 2026](https://www.wbur.org/news/2026/12/08/boston-hospitals-cyberattacks-ai-paul-biddinger?utm_source=open-weight-ai-security-news)
  - **No model named:** The chief preparedness officer at Mass General Brigham, the largest hospital network in Massachusetts, says AI attacks are close to constant. Attackers now start using new software flaws almost right away, instead of days or weeks later.

### 2026-12-07
- [The News Mill (ANI) - Centre alerts financial sector to AI-enabled cyber threats - December 7, 2026](https://thenewsmill.com/2026/12/centre-alerts-financial-sector-to-ai-enabled-cyber-threats/?utm_source=open-weight-ai-security-news)
  - **No model named:** India's cybercrime center warns banks and payment companies that attacks are rising, and that AI agents could let hackers make huge numbers of fraudulent transfers in seconds.

### 2026-12-06
- [TNW - China-linked hackers used AI tool Artex to breach US agencies, NYT reports - December 6, 2026](https://thenextweb.com/news/artex-hackers-china-cia-fbi-breaches-nyt?utm_source=open-weight-ai-security-news)
  - **No model named:** Covers a New York Times report in which US officials say hackers using ARTEX most likely got into systems used by the CIA, the FBI and the Agriculture Department.

### 2026-12-04
- [Cybersecurity Dive - DoorDash uncovered cyberattack that employed automated AI tools - December 4, 2026](https://www.cybersecuritydive.com/news/doordash-november-cyberattack-automated-ai-tools/876429/?utm_source=open-weight-ai-security-news)
  - **No model named:** DoorDash says hackers used AI tools in a November attack that took customers' names, contact details and delivery locations.
- [India Today - DeepSeek may stop giving away its smartest AI models for free over cyberattack fears - December 4, 2026](https://www.indiatoday.in/technology/news/story/deepseek-ai-model-download-restrictions-cyberattack-safety-policy-3053592-2026-12-04?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** A new company policy could stop public downloads of future models that pose serious risks, including helping with cyberattacks.
- [Business Today (Taiwan) - 連中華電信非核心設施都被駭…AI助攻駭客到處竄，中國開源模型滲透率大增、資安風險更高：小心助手變間諜 - December 4, 2026](https://tw.news.yahoo.com/%E9%80%A3%E4%B8%AD%E8%8F%AF%E9%9B%BB%E4%BF%A1%E9%9D%9E%E6%A0%B8%E5%BF%83%E8%A8%AD%E6%96%BD%E9%83%BD%E8%A2%AB%E9%A7%AD-ai%E5%8A%A9%E6%94%BB%E9%A7%AD%E5%AE%A2%E5%88%B0%E8%99%95%E7%AB%84-%E4%B8%AD%E5%9C%8B%E9%96%8B%E6%BA%90%E6%A8%A1%E5%9E%8B%E6%BB%B2%E9%80%8F%E7%8E%87%E5%A4%A7%E5%A2%9E-%E8%B3%87%E5%AE%89%E9%A2%A8%E9%9A%AA%E6%9B%B4%E9%AB%98-%E5%B0%8F%E5%BF%83%E5%8A%A9%E6%89%8B%E8%AE%8A%E9%96%93%E8%AB%9C-060002412.html?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** TeamT5 warns that hackers could hide malicious instructions in downloadable models. The article also says hackers used AI against Chunghwa Telecom, where about 46,000 old prize-draw records may have been taken.

### 2026-12-03
- [Reuters - China's DeepSeek sets limits on open-source models as global AI safety fears mount - December 3, 2026](https://www.investing.com/news/economy-news/chinas-deepseek-sets-limits-on-opensource-models-as-global-ai-safety-fears-mount-5064966?utm_source=open-weight-ai-security-news)
  - **DeepSeek's future models:** The most advanced ones may be held back from public download over risks that include cyberattacks.
- [eBuilder Security - DWP Cyberattack Was AI-Enabled, UK Prime Minister Confirms - December 3, 2026](https://ebuildersecurity.se/en/cyber-news/dwp-cyberattack-ai-enabled-uk-government?utm_source=open-weight-ai-security-news)
  - **No model named:** The UK prime minister told Parliament that AI tools were used in the attack that took the country's pension and benefit services offline.

### 2026-12-02
- [The Star (Malaysia) - Ghana says cyber attack on banking industry 'largely contained' - December 2, 2026](https://www.thestar.com.my/tech/tech-news/2026/12/02/ghana-says-cyber-attack-on-banking-industry-largely-contained?utm_source=open-weight-ai-security-news)
  - **No model named:** Ghana's central bank says AI was used in attacks that disrupted several banks' apps and mobile money services, and it set temporary withdrawal limits.
- [Maeil Shinmun (South Korea) - AI 발달에 해킹 위협 커진 대학가… 보안 강화에 수십억 투입 - December 2, 2026](https://www.imaeil.com/page/view/2026120215064685080?utm_source=open-weight-ai-security-news)
  - **No model named:** Yeungnam University found traces of ARTEX after a breach that exposed 31,432 accounts. Keimyung University says its own breach moved too fast for a person and may have involved AI.

### 2026-12-01
- [Irish Examiner - State cybersecurity agency warns of 'elevated cyber risk' after advanced AI attacks - December 1, 2026](https://www.irishexaminer.com/news/arid-41945076.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Ireland reports attacks on public services, finance and health care, and says ARTEX is the most often reported tool.
- [Gazeta do Povo (Brazil) - PF desarticula esquema de invasões a bancos que pode ter desviado R$ 3 milhões - December 1, 2026](https://www.gazetadopovo.com.br/brasil/pf-esquema-invasoes-bancos-pode-ter-desviado-3-milhoes/?utm_source=open-weight-ai-security-news)
  - **No model named:** Brazilian police raided a group suspected of using ARTEX against several banks, with losses of about R$3 million.

### 2026-11-30
- [Expert Insights - Exposed Server Shows a Rhysida Affiliate Working Alongside an AI Coding Agent - November 30, 2026](https://expertinsights.com/news/rhysida-affiliate-ai-coding-agent?utm_source=open-weight-ai-security-news)
  - **No model named:** A Rhysida ransomware affiliate used the open-source agent OpenCode for reconnaissance and tool building.
- [IANS (India) - Gujarat Police bust pan-India cyber fraud racket - November 30, 2026](https://ianslive.in/two-brothers-200-fake-apks-and-1092-victims-gujarat-police-bust-pan-india-cyber-fraud-racket--20261130193156?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Indian police say a 19-year-old used it to help build fake bill-payment apps that let fraudsters take money from victims' bank accounts.

### 2026-11-29
- [Billionaires.Africa - Bill Gates warns open-source AI can break bank and hospital software - November 29, 2026](https://www.billionaires.africa/2026/11/29/bill-gates-warns-open-source-ai-can-break-bank-and-hospital-software/?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Gates expects a dramatic increase in attacks and says securing the software could take about five years.

### 2026-11-27
- [Techzine - ARTEX: the extraordinarily ordinary AI accomplice for attackers - November 27, 2026](https://www.techzine.com/blogs/security/146107/artex-the-ertaordinarily-ordinary-ai-accomplice-for-attackers/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM:** Explains how ARTEX works and that it can run on open-weight models like these. The attacker who targeted Korean banks used it with DeepSeek.

### 2026-11-25
- [Security Affairs - Switzerland Confirms First AI-Agent Cyberattacks on Local Organisations - November 25, 2026](https://securityaffairs.com/204004/hacking/switzerland-confirms-first-ai-agent-cyberattacks-on-local-organisations.html?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX and CyberStrikeAI were used on Swiss targets, including critical infrastructure.

### 2026-11-24
- [elDiario.es (Spain) - Un ciberataque con IA a Quirónsalud roba correos de pacientes de la sanidad pública - November 24, 2026](https://www.eldiario.es/tecnologia/ciberataque-ia-quironsalud-roba-correos-pacientes-sanidad-publica_1_13689349.html?utm_source=open-weight-ai-security-news)
  - **No model named:** The hospital group says ARTEX was used in an attack that stole patients' email addresses.

### 2026-11-23
- [The Hacker News - AI-Assisted Cyber Attacks Trigger Unauthorized Payments at Indian Banks and Fintech Firms - November 23, 2026](https://thehackernews.com/2026/11/ai-assisted-cyberattacks-trigger.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM:** Covers India's November 20 warning and other recent attacks, including one where the Cairn attack tool ran on GLM and DeepSeek against at least 19 organizations.

### 2026-11-19
- [The Record - European Commission confirms cyberattack, says hackers used AI tool - November 19, 2026](https://therecord.media/european-commission-confirms-cyberattack-using-ai?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX was reportedly used in an attack that disrupted the Commission's staff systems for more than 10 days.
- [The Register - Uncensored AI models are thriving on code hosting platforms - November 19, 2026](https://www.theregister.com/a/5310891?utm_source=open-weight-ai-security-news)
  - **dolphin-2.9.1-yi-1.5-34b, toxicqa-Llama2-13B, WizardLM-7B-Uncensored, Daredevil-8B-abliterated:** Examples from a study of 22,096 uncensored open models on five hosting platforms. Not tied to specific attacks.

### 2026-11-18
- [Let's Money (Brazil) - Criminosos usam agentes de IA contra financeiras, diz BC - November 18, 2026](https://www.letsmoney.com.br/banco-central/bc-agentes-ia-ataques-ciberneticos-financeiras/?utm_source=open-weight-ai-security-news)
  - **No model named:** Brazil's central bank has seen heavy use of AI agents in some attacks since October. In one case this year, AI agents ran every stage of an attack on a cryptocurrency company.

### 2026-11-16
- [Security Affairs - Google GTIG Warns AI Agents Automate Exploits, Steal Credentials and Scale Cybercrime - November 16, 2026](https://securityaffairs.com/203260/hacking/google-gtig-warns-ai-agents-automate-exploits-steal-credentials-and-scale-cybercrime.html?utm_source=open-weight-ai-security-news)
  - **No open-weight model named:** Google saw Cairn and PentAGI used in real attacks.

### 2026-11-12
- [Boursorama (France) - Arkéa : le président décrit une cyberattaque "inédite en termes de sophistication" et de "technicité" - November 12, 2026](https://www.boursorama.com/actualite-economique/actualites/arkea-le-president-decrit-une-cyberattaque-inedite-en-termes-de-sophistication-et-de-technicite-dc80c8822f39cc7b50ca81f0c601b730?utm_source=open-weight-ai-security-news)
  - **No model named:** The bank's president says advanced AI very probably helped in the theft from its own account.

### 2026-11-11
- [Transformer - Hugging Face appears to be hosting a load of models that could be used for cyber attacks - November 11, 2026](https://www.transformernews.ai/p/hugging-face-appears-to-be-hosting?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **Uncensored GLM-5.3, Kimi K3.1 and DeepSeek 4.1 variants:** At least one was marketed for hacking.
- [The Hacker News - AntiFox AI Pentesting Platform Linked to Attacks That Accessed AWS Production Secrets - November 11, 2026](https://thehackernews.com/2026/11/antifox-ai-pentesting-platform-linked.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek (stolen API keys):** Mostly about AntiFox, a tool built on ARTEX. Also covers a separate campaign that stole DeepSeek and OpenAI API keys to get free AI access.
- [Focus Taiwan - Nearly half of recent cyberattacks on Taiwan firms AI-linked: MODA - November 11, 2026](https://focustaiwan.tw/sci-tech/202611110020?utm_source=open-weight-ai-security-news)
  - **No model named:** Officials linked nearly half of the recent attacks on more than 10 businesses and platforms to AI, and some involved ARTEX.

### 2026-11-06
- [WIRED - Free Chinese AI Models Are Getting Scary Good at Hacking - November 6, 2026](https://www.wired.com/story/free-chinese-ai-models-are-getting-scary-good-at-hacking/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM-5.3:** DeepSeek completed about 73% of simulated network attacks, against 81% for OpenAI's restricted Daybreak model.

### 2026-11-05
- [Infosecurity Magazine - India Warns of New AI-Driven Cyber-Attacks Targeting Financial Sector - November 5, 2026](https://www.infosecurity-magazine.com/news/india-warns-ai-cyberattacks/?utm_source=open-weight-ai-security-news)
  - **No model named:** India says a group called CRAFTY FALCON uses ARTEX, PentAGI, Cairn and CyberStrikeAI against finance companies.

### 2026-11-04
- [Estadão (Brazil) - Operação criminosa atinge mais de 40 instituições financeiras no Brasil - November 4, 2026](https://www.estadao.com.br/tecmundo/ciberseguranca/open-ledger-operacao-criminosa-atinge-mais-de-40-instituicoes-financeiras-no-brasil/?utm_source=open-weight-ai-security-news)
  - **Kimi Code:** A criminal group used this AI agent for most of the work in attacks on at least 40 Brazilian financial institutions and other organizations.

### 2026-10-30
- [CSO Online - Mistral open-sources AI model despite warning it could aid cyberattacks - October 30, 2026](https://www.csoonline.com/article/4242648/mistral-releases-large-4-weights-despite-warning-of-cyberattack-uplift.html?utm_source=open-weight-ai-security-news)
  - **Mistral Large 4:** Mistral made this model free to download while saying it could help attackers carry out real cyberattacks.

### 2026-10-29
- [Khaleej Times (Reuters) - Chinese AI model carries out complex cyberattacks in controlled tests, researchers say - October 29, 2026](https://www.khaleejtimes.com/business/chinese-ai-model-carries-out-complex-cyberattacks-in-controlled-tests-researchers-say-2?utm_source=open-weight-ai-security-news)
  - **GLM-5.3:** Lab test: it completed 3 of 13 simulated attacks at least once, the best result Irregular has recorded for an open model.

### 2026-10-27
- [eSecurity Planet - South Korean Hacker Used AI Tools to Breach 60 Organizations in 44 Days, Police Say - October 27, 2026](https://www.esecurityplanet.com/news/news-south-korea-ai-hacking-8m-records-apac/?utm_source=open-weight-ai-security-news)
  - **No model named:** Seoul police say one man used ARTEX and an AI coding assistant to break into 60 organizations.

### 2026-10-23
- [BankInfoSecurity - Artex AI Hacking Tool Used to Breach Taiwan's 91APP - October 23, 2026](https://www.bankinfosecurity.asia/artex-ai-hacking-tool-used-to-breach-taiwans-91app-a-33188?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker used ARTEX to break into the e-commerce provider 91APP through an unpatched internal app and copy shoppers' order data.

### 2026-10-21
- [Fortune - Powerful new AI models are fueling a growing wave of cyberattacks, experts say - October 21, 2026](https://fortune.com/2026/10/21/powerful-new-ai-models-are-powering-a-growing-wave-of-cyber-attacks-experts-say/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Claude Code:** Used in a campaign that breached about 100 companies; also covers the open-weight debate.

### 2026-10-17
- [Security Affairs - AI Agents Accessed Indian Organizations Without Authorization, CERT-In Warns - October 17, 2026](https://securityaffairs.com/201130/ai/ai-agents-accessed-indian-organizations-without-authorization-cert-in-warns.html?utm_source=open-weight-ai-security-news)
  - **No model named:** India warns about AI agents reaching live systems and attackers using open-source AI attack tools.

### 2026-10-11
- [Kyunghyang Shinmun - Once Released, Irretrievable; Safeguards Are Lax... The Financial Sector Hack Exposes the 'Open AI' Dilemma - October 11, 2026](https://www.khan.co.kr/en/article/202610111643007?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Qwen:** Looks at the risks of open-weight models after South Korea's financial sector hack, and counts 11,600+ abliterated repositories on Hugging Face.
- [Korea Herald - AI-powered attacks on Korean financial sectors linked to Chinese DDoS group: report - October 11, 2026](https://www.koreaherald.com/article/10898597?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Investigators suspect it was used with ARTEX in the South Korean bank attacks, and Logpresso ties a Telegram account in the case to a Chinese DDoS-for-hire group.

### 2026-10-07
- [XenoSpectrum - オープンウェイトAIはサイバー攻撃をどこまで変えた？27社侵害と日本の漏えいを検証 - October 7, 2026](https://xenospectrum.com/open-weight-ai-japan-breach-cause/?utm_source=open-weight-ai-security-news)
  - **GLM-5.2, DeepSeek V4 Pro:** Japanese analysis of how far open-weight models have changed cyberattacks.

### 2026-09-28
- [Byline Network (South Korea) - “국내 금융사 대상 AI 에이전트 활용 공격 현실화…‘CEO·이사회’, AI 위협 대응 나서야” - September 28, 2026](https://byline.network/2026/09/28-663/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** South Korea's Financial Security Institute says an attacker used a DeepSeek agent against about 300 financial companies.

### 2026-09-17
- [Unchained - Chainalysis Says State Hackers Now Write Half of the Malware Hidden on Blockchains - September 17, 2026](https://unchainedcrypto.com/chainalysis-says-state-hackers-now-write-half-of-the-malware-hidden-on-blockchains/?utm_source=open-weight-ai-security-news)
  - **Kimi K2, Qwen3-Coder:** Chainalysis ties the rise to their release, but that's based on timing, not proof.

### 2026-09-11
- [Information & Data Manager - Exposed Server Reveals Automated Extortion Pipeline - September 11, 2026](https://idm.net.au/article/0015788-exposed-server-reveals-automated-extortion-pipeline?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Pro:** An affiliate of The Gentlemen ransomware group used the Hermes agent to breach about 30 companies for 40 cents to $4 each, according to Cybernews.

### 2026-09-09
- [eSecurity Planet - Google Finds Chinese Hackers Running AI on Compromised Networks - September 9, 2026](https://www.esecurityplanet.com/news/news-chinese-hackers-ai-compromised-clouds/?utm_source=open-weight-ai-security-news)
  - **Unnamed open-weight model:** The suspected China-linked group UNC6508 ran it inside victims' own cloud accounts.

### 2026-08-26
- [Bloomberg - China's hackers are using AI tech to escalate cyberattacks - August 26, 2026](https://www.taipeitimes.com/News/editorials/archives/2026/08/26/2003863135?utm_source=open-weight-ai-security-news)
  - **DeepSeek and other open-source models:** TeamT5 says Chinese state-linked groups more than doubled their attacks after adopting them.

### 2026-03-03
- [The Hacker News - Open-Source CyberStrikeAI Deployed in AI-Driven FortiGate Attacks Across 55 Countries - March 3, 2026](https://thehackernews.com/2026/03/open-source-cyberstrikeai-deployed-in.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Claude:** Used in attacks that compromised 600+ FortiGate devices.

<!-- HEADLINES_END -->

---

## Security Vendor Reports and Research

- [DARKNAVY - AI Counter-Strike: How an Amateur Pulled a 10x Return with an Off-the-Shelf AI Agent - December 30, 2026](https://www.darknavy.org/blog/ai_counter_strike/?utm_source=open-weight-ai-security-news)
  - **No model named:** One person with almost no hacking skill used an open-source AI agent to go after 137 banks and payment companies in two weeks, broke into 56, and took more than $140,000 from one in Africa. The AI cost about $11,000.
- [AI Honeypot Observatory - ARTEX Swarm: An Attempt to Build a Worm in Plain English - December 30, 2026](https://ai-honeypots.com/attack-blogs?slug=artex-swarm-self-spreading-crypto-theft-task&utm_source=open-weight-ai-security-news)
  - **No model named:** Someone wrote instructions telling hackers' AI agents to steal cryptocurrency, break into other ARTEX-style consoles and pass the same orders on. Decoy servers caught 31 copies, but there's no proof it spread or stole anything.
- [Qianxin on WeChat (China) - 冷酷地深度解剖一个现实AI黑客：架构、资源、成本及战果大揭密 - December 30, 2026](https://mp.weixin.qq.com/s?__biz=MzI2MDc2MDA4OA==&mid=2247521993&idx=1&sn=c9bf817302d95b017f751397123a9466)
  - **DeepSeek Flash:** One hacker's ARTEX console made about 2.4 million AI calls in 37 days, mostly to steal other people's paid AI keys, but also to take ID data from health and transit agencies.
- [Malbear Labs - An AI Coding Agent vs. the Russian Ministry of Internal Affairs - December 30, 2026](https://malbearlabs.com/posts/an-ai-coding-agent-vs-the-russian-ministry-of-internal-affairs?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker used the open-source coding agent OpenCode to break into a ministry video server. Their setup included a service offering models with refusals removed, but the report can't say which model was used.
- [Ransom-ISAC - Hyflock: Behind the Mask - December 30, 2026](https://ransom-isac.org/blog/hyflock-behind-the-mask/?utm_source=open-weight-ai-security-news)
  - **No model named:** A ransomware attacker ran CyberStrikeAI against two Mexican government energy bodies and deleted about 420 TB of storage.
- [Lupovis - “Make it no-refusal”: what five criminals typed into their AI agent - December 29, 2026](https://www.lupovis.io/blog/what-criminals-type-into-their-ai-agents?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, Qwen3-14B, Qwen3.6-35B-A3B, GLM-5.3, GLM-5.2, MiniMax:** Chat logs show criminals running the Hermes agent on these models, including copies with their refusals removed, for card theft and phishing.
- [KELA - Agentic Offensive Frameworks (AOFs) explained - December 29, 2026](https://www.kelacyber.com/blog/agentic-offensive-frameworks-explained/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Qwen, Kimi:** A guide to AI attack tools such as ARTEX, which says criminal sellers offer versions of these models marketed as uncensored.
- [Acronis - Cinnabar Starling part 2: Inside an AI-assisted vulnerability exploitation pipeline - December 29, 2026](https://www.acronis.com/en/tru/posts/cinnabar-starling-part-2-inside-an-ai-assisted-vulnerability-exploitation-pipeline/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Flash, GLM-5.3-Flash:** The same attacker used AnyPoC, a university's open-source research tool, to turn bug reports into exploits. DeepSeek wrote them and GLM checked them. The attacker's logs report success on 11 open-source products.
- [Ido Naor (Security Joes) - ARTEX operators from inside (Part 4) - December 29, 2026](https://x.com/IdoNaor1/status/2138163948293595144?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Security Joes' CEO says a Russian-speaking attacker ran the Crush coding agent on this model and hit a European water utility but got little. The thread covers three other attackers, including one who ran about ten payouts from an African payment gateway.
- [Group-IB - CaravanCrawler: AI Agents Break Into Systems Across Uzbekistan in 16 Hours - December 28, 2026](https://www.group-ib.com/blog/caravancrawler-ai-agents-uzbekistan/?utm_source=open-weight-ai-security-news)
  - **GLM-5.3, Qwen3-Coder:** One attacker used the open-source PentestCode agent, switching from Qwen to GLM just before launch, and logged access to 37 systems, including government and financial ones.
- [Lupovis - F5 BIG-IP APM CVE-2026-145717: the crews that patch the hole behind them - December 28, 2026](https://www.lupovis.io/blog/f5-bigip-cve-2026-145717-self-patching-intruders?utm_source=open-weight-ai-security-news)
  - **DeepSeek (jailbroken):** An attacker ran an AI agent called Decepticon on it for about three days against US F5 systems, including those of banks and insurers, and it stole nothing.
- [Elastic - How we traced an AWS intrusion to three CyberStrikeAI hosts - December 28, 2026](https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-intrusion-infrastructure?utm_source=open-weight-ai-security-news)
  - **No model named:** Follows an attack on Amazon cloud accounts back to three linked servers in Hong Kong, two of them running CyberStrikeAI, ARTEX and PentAGI. Elastic can't confirm which tool was used.
- [Agentic IR - How a threat actor used CyberStrikeAI to commit financial fraud, Part 2 - December 27, 2026](https://agenticir.si/100daysofaofs/day-5?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** An attacker ran CyberStrikeAI on it to break into gambling sites, and it pushed one account to 152 million yuan in credit.
- [Kinryū Labs - Stolen LiteLLM Keys Reused Across Three Countries, Tooling Consistent with ARTEX - December 26, 2026](https://kinryu.sh/reports/litellm-gateway-key-pool-harvesting/?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers stole AI keys and shared them across three countries. The researchers are only moderately confident that the tool was ARTEX.
- [Hudson Rock - How Infostealer Credentials Fuel ARTEX Attacks - December 25, 2026](https://www.infostealers.com/article/how-infostealer-credentials-fuel-artex-attacks/?utm_source=open-weight-ai-security-news)
  - **No model named:** Two exposed servers show ARTEX being used to test stolen passwords, with logins working across 344 email domains.
- [BI.ZONE (Russia) - Как злоумышленники используют ИИ в атаках на российские компании - December 25, 2026](https://bi.zone/expertise/blog/kak-zloumyshlenniki-ispolzuyut-ii-v-atakakh-na-rossiyskie-kompanii/?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers used Cairn to break into a Russian company and redirect payouts to their crypto wallets, and later used ARTEX against many others.
- [Etugen - Inside an Exposed ARTEX Swarm: Six Days of Autonomous AI Attacks Across Finance and iGaming - December 25, 2026](https://etugen.io/blog/artex-autonomous-swarm-financial-igaming/?utm_source=open-weight-ai-security-news)
  - **Uncensored DeepSeek V4.1 Flash:** An exposed server shows ARTEX running on this model for six days against lenders, payment companies and betting sites.
- [SOCRadar - OMPLocker: AI Agents Behind a Ransomware Attack on an Indian GovTech Supplier - December 25, 2026](https://socradar.io/research/omplocker-ai-agents-ransomware-indian-govtech-supplier/?utm_source=open-weight-ai-security-news)
  - **No model named:** SOCRadar thinks AI agents did most of the work in a November ransomware attack that hit seven public bodies through one Indian government technology supplier. The agents likely ran on oh-my-pi, an open-source coding agent.
- [Oasis Security - Evidence of FileMaker Server Exploitation at a U.S. Federal Agency and Separate AI-Assisted Reconnaissance - December 24, 2026](https://oasis-security.io/blog/AI-Assisted-Vulnerability-Research-and-FileMaker-Server-Exploitation-at-a-US-Federal-Agency?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash:** An AI agent on this model scouted a telecom company from a server that also held signs of a break-in at a US federal agency.
- [SOCRadar - ARTEX Agents Against U.S. Government Networks - December 23, 2026](https://socradar.io/research/artex-agents-us-government-networks/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, in one of five campaigns:** The original report on ARTEX agents attacking or probing 51 US government organizations.
- [Microsoft - Behind the prompts: What agentic attackers' own conversations reveal - December 23, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash, uncensored DeepSeek V4.1 Flash:** One CyberStrikeAI attacker targeted 25 bank and finance hostnames for about $30 in model costs.
- [Silent Push - 72 Exposed Servers, AI Attack Frameworks and a Focus on Southeast Asian Finance - December 23, 2026](https://www.silentpush.com/blog/ai-offensive-frameworks-southeast-asia-payments-recon/?utm_source=open-weight-ai-security-news)
  - **No model named:** Hermes was on the most servers, but ARTEX accounted for most of the organizations listed.
- [Lupovis - 111 travellers about to fly: how an AI agent built a phone list from four Hong Kong travel systems - December 23, 2026](https://www.lupovis.io/blog/ai-agent-hong-kong-travellers-unflown-call-list?utm_source=open-weight-ai-security-news)
  - **No model named:** An ARTEX agent spent four days inside the systems of four Hong Kong travel companies, building a call list of people about to fly with their names, phone numbers and routes.
- [Eye Security - How an ARTEX case grew into tarpits.ai - December 23, 2026](https://labs.eye.security/how-tarpits-ai-started/?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** After handling an ARTEX attack, the firm built free website traps that detect and slow down AI attackers. It notes that ARTEX can run on these models.
- [Security Joes - Inside an Exposed ARTEX Operation: n8n Credential Theft, High-Profile Enterprise Targets and Cloud Pivot Tooling - December 23, 2026](https://securityjoes.com/blog/inside-an-exposed-artex-operation-n8n-credential-theft-high-profile-enterprise-targets-and-cloud-pivot-tooling?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash:** An attacker's database shows 78,101 uses of this model in two days. The files hold 2,349 credential records and point to organizations in 29 countries, though Security Joes says those aren't confirmed break-ins.
- [Qianxin on WeChat (China) - 一个AI小子把「作业机」挂上了公网，还没设密码 - December 23, 2026](https://mp.weixin.qq.com/s?__biz=MzI2MDc2MDA4OA==&mid=2247521869&idx=1&sn=d4581ef226dd64e768b9ec8bef088d8c)
  - **No model named:** An attacker left a server with ARTEX folders open to anyone. It listed 583 targets, 31 of them taken over or likely taken over.
- [OpenAI - Inside AI-Powered Cyber Attacks - December 22, 2026](https://openaiglobalaffairs.substack.com/p/inside-ai-powered-cyber-attacks?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **DeepSeek, Qwen:** OpenAI says they're more willing to help with attacks than its own models.
- [KELA - Unmasking The Cabal: How AI Helps Teenagers Break Into Global Brands - December 22, 2026](https://www.kelacyber.com/blog/the-cabal-teenage-hackers-ai/?utm_source=open-weight-ai-security-news)
  - **No model named:** KELA thinks two teenagers used AI attack tools and purchased access to go after big brands.
- [Microsoft - Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access - December 22, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker used an AI attack tool and stolen Ivanti credentials to search Microsoft 365 mailboxes.
- [Cloudflare - Lessons from the front lines: Defending against AI-powered cyber attacks - December 22, 2026](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/?utm_source=open-weight-ai-security-news)
  - **No model named:** Nation-state hackers are using AI attack tools to break into government targets, and calls for Cloudflare's help after attacks are up 3,000% since December 1.
- [Sekoia - Humans in the loop, agents on the wire: State of AI in cyber operations - December 22, 2026](https://www.sekoia.com/blog/humans-in-the-loop-agents-on-the-wire-state-of-ai-in-cyber-operations?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Qwen:** A review of how attackers used AI in 2025 and 2026. Public reports show DeepSeek is the model attackers use most, and malware called LAMEHUG asked Qwen which commands to run.
- [Hunt.io - AI Agents Targeted 130+ US and European Aerospace & Defense Suppliers - December 21, 2026](https://hunt.io/blog/ai-agents-targeting-aerospace-defense-suppliers?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Grok:** These ran the Hermes and ARTEX agents that did most of the work.
- [Microsoft - Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX - December 21, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/?utm_source=open-weight-ai-security-news)
  - **No model named:** Counts 12,551 hosts possibly tied to ARTEX in 71 countries; partly a product announcement.
- [Microsoft - Beyond ARTEX: What CyberStrikeAI teaches defenders about agentic offensive frameworks - December 21, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/?utm_source=open-weight-ai-security-news)
  - **No model named:** Lessons from a break-in at an internet provider linked to CyberStrikeAI.
- [Acronis - Cinnabar Starling: An AI-augmented intrusion campaign targeting U.S. policy organizations - December 21, 2026](https://www.acronis.com/en/tru/posts/cinnabar-starling-an-ai-augmented-intrusion-campaign-targeting-us-policy-organizations/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Flash:** Attackers aimed CyberStrikeAI and Xalgorix at more than 160 web domains, including US trade policy groups and Taiwan-focused institutes. DeepSeek ran Xalgorix and a separate system that wrote exploits for software flaws.
- [Forescout - Behind NemesIIS: Analysis of Attacker Arsenal Targeting IIS and Portainer - December 21, 2026](https://www.forescout.com/blog/behind-nemesiis-analysis-of-attacker-arsenal-targeting-iis-and-portainer/?utm_source=open-weight-ai-security-news)
  - **GLM:** Attackers used it with an ARTEX-based setup aimed at Kosovo government systems.
- [Rapid7 - Inside an ARTEX Operator Workflow: How Automation Scales Credential Theft and Follow-on Access - December 21, 2026](https://www.rapid7.com/blog/post/inside-an-artex-operator-workflow-how-automation-scales-credential-theft-and-follow-on-access/?utm_source=open-weight-ai-security-news)
  - **Gemma 4 31B:** An attacker's working files show ARTEX set up to run on this model, along with 174 stolen credential records.
- [Rohit Tamma - What Happens When Hackers Own the Model? The Rise of Open-Weight AI - December 20, 2026](https://rohittamma.substack.com/p/what-happens-when-hackers-own-the?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **Kimi K3.1 Pro, abliterated Llama 3.3 70B:** An explainer on why open-weight models appeal to attackers.
- [Lupovis - An AI agent lost its foothold and left a ransomware detonation waiting as a cron job - December 19, 2026](https://www.lupovis.io/blog/ai-agent-lost-foothold-ransomware-cron?utm_source=open-weight-ai-security-news)
  - **No model named:** After losing its way into a German company's network, an ARTEX agent built a copy of the network, rehearsed a ransomware attack three times, and left the attack set to launch if the connection came back.
- [Lupovis - What an AI attack console does to a VPN gateway: 19 hours, 1,593 requests, 137 products tested - December 19, 2026](https://www.lupovis.io/blog/artex-ai-console-vpn-gateway-19-hours-137-products?utm_source=open-weight-ai-security-news)
  - **No model named:** An ARTEX console spent 19 hours attacking a decoy VPN gateway. It sent 1,593 requests and checked for 137 different products, but never tried to guess a password.
- [Lupovis - How forty AI agents took a food multinational apart: the method, the exploits and the evasion, from the operator's own files - December 19, 2026](https://www.lupovis.io/blog/forty-ai-agents-food-multinational-operator-files-teardown?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker used HexStrike and forty AI agents against one of the world's largest food and drink companies and, by the attacker's own count, took about 37 GB of data.
- [Compiler Explorer - Postmortem on Compiler Explorer hacks 2026-12-17 through 2026-12-19 - December 19, 2026](https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Attackers broke into the coding site and set up a costly GPU server there, apparently to run this model for another scheme.
- [Datadog - Oracle24Shell: Pre-authentication RCE in Oracle Database (CVE-2026-127507) - December 18, 2026](https://securitylabs.datadoghq.com/articles/oracle24shell-pre-authentication-rce-oracle-database/?utm_source=open-weight-ai-security-news)
  - **GLM-5.3:** Lab test: researchers used it to build a working exploit for this Oracle bug for under $25.
- [M&NTIS - AI Attacker vs AI Defender: Pi Against Pi in a M&NTIS Lab - December 18, 2026](https://mantis-platform.io/blog/mantis-bench-ai-duel.html?utm_source=open-weight-ai-security-news)
  - **Qwen3.8-27B, DeepSeek V4.1 Flash, GLM-5.3:** Lab test with AI agents attacking and defending the same network.
- [SphereTI - TA-KDV: An AI Agent Threat Actor With Zero Exploit Wins - December 18, 2026](https://sphereti.com/research/ta-kdv-ai-agent-threat-actor?utm_source=open-weight-ai-security-news)
  - **Mistral:** A Russian-speaking attacker used Mistral's API to search a stolen mailbox for passwords, while the open-source Cline agent wrote the attack scripts; at least ten organizations were breached.
- [Flare - Meet LOLA: The AI Agent That Ran Storm-3358's ARTEX-Driven Bank Intrusions - December 17, 2026](https://flare.io/learn/resources/blog/lola-ai-agent-storm-3358-artex-driven-bank-intrusions?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Flash, some Grok:** A Hermes-based agent did most of the hands-on hacking of banks and payment firms.
- [Okta - State-aligned ARTEX operator targets chipmakers and newsmakers - December 17, 2026](https://www.okta.com/blog/threat-intelligence/state-aligned-artex-operator-targets-chipmakers-and-newsmakers/?utm_source=open-weight-ai-security-news)
  - **No model named:** A group likely aligned with China used ARTEX against US chip and media companies.
- [Zscaler - ThreatLabz 2026 Mobile Report: How AI Is Reshaping Android Malware - December 17, 2026](https://www.zscaler.com/blogs/security-research/threatlabz-2026-mobile-report-how-ai-reshaping-android-malware?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Pro, Kimi K2.7, GLM 4.7, Grok 4.6:** The BTMOB Android malware names these models in its code and appears to reach them through the attacker's Hermes subscription.
- [Security Joes - Linking a Russian-Speaking ARTEX Operator To Targeted Swiss Critical Infrastructure Attacks - December 17, 2026](https://securityjoes.com/blog/linking-a-russian-speaking-artex-operator-to-targeted-swiss-critical-infrastructure-attacks?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** An exposed ARTEX server held a Russian-speaking operator's plans to take over customer accounts at a Swiss telecom and a cloud provider, and a workflow using this model.
- [Field Effect - ARTEX and AI-powered hacking: Hype vs. Reality - December 17, 2026](https://fieldeffect.com/blog/artex-and-ai-powered-hacking/?utm_source=open-weight-ai-security-news)
  - **Locally run models in general:** Using these, or other cheap models, lowers the cost of running ARTEX. The firm says AI makes known attack methods faster and cheaper rather than creating new ones.
- [Okta - Gift card fraud actors use agents to probe for API misconfigurations - December 16, 2026](https://www.okta.com/blog/threat-intelligence/ai-agent-led-attack-probed-api-misconfigurations/?utm_source=open-weight-ai-security-news)
  - **A DeepSeek-based model:** ARTEX probed a retailer's gift card system but found no valid cards.
- [Hunt.io - Hunting Known and Unknown Agentic Offensive Frameworks: A Practical Field Guide - December 16, 2026](https://hunt.io/blog/hunting-ai-offensive-frameworks?utm_source=open-weight-ai-security-news)
  - **No model named:** Counts about 14,500 IP addresses tied to ARTEX and shows how to find other attack tools.
- [SOCRadar - Oktos Agentic C2 Used Against Payment Gateways and 60+ Sites - December 16, 2026](https://socradar.io/blog/oktos-agentic-c2-framework/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Kimi, MiMo, Claude, GPT:** The Oktos attack tool can plug into any of these, and was used against Indonesian payment gateways.
- [SafeDep - ARTEX in the Wild: AI Pentest Agents Are Now Running Supply Chain Attacks - December 16, 2026](https://safedep.io/blog/artex-in-the-wild?utm_source=open-weight-ai-security-news)
  - **No model named:** An ARTEX agent used stolen developer access to steal secret keys from PKU-Alignment, an AI safety project at Peking University, through GitHub.
- [DEFION Security - Nueve meses dentro y un agente de IA para llevarse los datos - December 16, 2026](https://es.linkedin.com/pulse/nueve-meses-dentro-y-un-agente-de-ia-para-llevarse-vi00f?utm_source=open-weight-ai-security-news)
  - **Kimi Code:** An attacker who had been in a company's network for about nine months used this coding agent to help collect its data, then demanded 3 bitcoin.
- [Hive Pro - New Threat Actor KARTA SKIMMER Turned AI Pentest Agents Against the Global Hospitality Industry - December 16, 2026](https://www.hivepro.com/named-blog/new-threat-actor-karta-skimmer-turned-ai-pentest-agents-against-the-global-hospitality-industry?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** An attacker using PentAGI and ARTEX broke into at least 25 hotel software companies and stole about 51,600 payment card numbers.
- [Cyderes - ARTEX Unpacked: When an AI Pentest Agent Becomes the Attacker - December 15, 2026](https://www.cyderes.com/howler-cell/artex?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Grok:** Explains how ARTEX works, including a case where the attacker switched models after a Western one refused.
- [Symantec - Machine Speed: AI-Assisted Attacks in the Wild - December 15, 2026](https://www.security.com/threat-intelligence/ai-assisted-attacks-machine-speed?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Llama:** Attackers' own tools mostly ran on low-cost or open-weight models, and the Spectral malware uses Llama 3.1 70B.
- [Vision Security - One Operator, Many Crimes, Zero OpSec: Inside an AI Offensive Framework Left Wide Open - December 15, 2026](https://www.vision.security/resources/one-operator-many-crimes-zero-opsec?utm_source=open-weight-ai-security-news)
  - **DeepSeek, uncensored open-weight model:** DeepSeek ran the attacker's ARTEX, and the uncensored model ran a separate ransomware tool aimed at 74+ organizations.
- [Unit 42 Palo Alto Networks - ARTEX Agentic Offensive Framework (AOF) Use Tied to CL-CRI-1331 (Inception Extortion Brand) - December 15, 2026](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-ARTEX-use-in-CL-CRI-1331-activity.txt?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX turned up in an extortion case tied to Inception, a brand linked to The Com.
- [Frank Ully - Cyberattacks using AI agents: what a thousand cases show - December 15, 2026](https://www.ully.com/en/blog/ai-agent-cyberattacks/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Kimi:** In late 2026, cases that name a model name Chinese open-weight models like these more often than Western ones.
- [Silent Push - Cairn AI Agent Campaign Targets Cloud Credentials - December 14, 2026](https://www.silentpush.com/blog/cairn-ai-agent-campaign-cloud-credentials/?utm_source=open-weight-ai-security-news)
  - **No model named:** A Cairn agent went after Perplexity and two other companies for Amazon Bedrock access.
- [Qurium - Qurium exposes and disarms AI-powered cyberattack system - December 14, 2026](https://www.qurium.org/press-releases/qurium-exposes-and-disarms-autonomous-ai-powered-cyberattack-system?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Qwen:** A jailbroken agent ran 118 operations in a week, including the Kyiv Independent attack.
- [NorForge - Camouflaged ARTEX used against LLM gateways and gift card vendors - December 14, 2026](https://norforge.com/blog/camouflaged-artex?utm_source=open-weight-ai-security-news)
  - **Model unclear:** A leaked ARTEX backup shows theft of gift cards and AI model access.
- [Microsoft - Agentic offensive framework used in software supply chain attack affecting hundreds - December 14, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/?utm_source=open-weight-ai-security-news)
  - **No model named:** A tool possibly based on ARTEX was used to spread malware through engine maker DEUTZ's software updates.
- [Modat - How an AI Agent Broke Into Portugal's Public Sector With Old Tricks - December 14, 2026](https://modat.io/blog/when-the-attacker-is-an-ai-agent/?utm_source=open-weight-ai-security-news)
  - **No model named:** A CyberStrikeAI agent decrypted 170,328 user records at one organization.
- [Unit 42 Palo Alto Networks - Spectral: From PowerShell to .NET — An LLM-Orchestrated Agent Evolving Toward Explicit Evasion - December 14, 2026](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-14-Evolution-of-LLM-driven-agent-named-Spectral.txt?utm_source=open-weight-ai-security-news)
  - **Llama 3.1 70B:** Windows malware called Spectral asks this model, through the Groq service, which command to run next. A newer version tells it to shut down security software.
- [Lupovis - Inside a Russian-language AI CVE farm: 60 agents, one goal, golden tickets - December 14, 2026](https://www.lupovis.io/blog/ai-cve-farm-60-agents-domain-admin-golden-tickets?utm_source=open-weight-ai-security-news)
  - **Model not identified:** A Russian-speaking crew ran up to 60 OpenCode agents on a self-hosted model, and its files record 20 full network takeovers.
- [SOCRadar - Global NemesIIS (CVE-2026-142748) Campaign: AI-Aided Operator Hits 532 IIS Servers in 56 Countries - December 12, 2026](https://socradar.io/blog/global-nemesiis-pandemic/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash:** An attacker who planted malware on 532 Microsoft IIS web servers also ran ARTEX on this model to scout 43 organizations, including 20 US federal services.
- [Infrawatch - ARTEX NemesIIS Campaign Compromised 81 U.S. Government Servers - December 11, 2026](https://infrawatch.com/blog/artex-us-government-servers-nemesiis?utm_source=open-weight-ai-security-news)
  - **No model named:** A Chinese-speaking attacker using ARTEX, or a version of it, got into 81 US government servers in under 13 hours.
- [ONYPHE - AI Agents Targeting Crypto Platforms: Anatomy of an Exposed Operation - December 11, 2026](https://blog.onyphe.io/en/ai-agents-targeting-crypto-platforms-anatomy-of-an-exposed-operation/?utm_source=open-weight-ai-security-news)
  - **GLM, DeepSeek (not confirmed):** Cairn agents went after crypto exchanges. Their labels mention these models, but ONYPHE couldn't confirm which ones ran.
- [Microsoft - Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance - December 11, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/?utm_source=open-weight-ai-security-news)
  - **No model named:** Microsoft saw attackers use ARTEX in many of the attacks on a serious flaw in its ASP.NET web software, then search the servers they broke into for secret keys.
- [Elastic - 36 hours, no isolation: Automating containment for agentic attacks - December 11, 2026](https://www.elastic.co/security-labs/threat-command/agentic-attack-endpoint-telemetry-detection?utm_source=open-weight-ai-security-news)
  - **No model named:** Four suspected AI agent break-ins set off alerts on eight computers over 36 hours. Elastic's detection rule looks for ARTEX-style task names, but the report doesn't confirm that ARTEX was used.
- [CrowdStrike - New Details Emerge on VAPOR PANDA's Ongoing Global ARTEX Campaign - December 10, 2026](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, plus a second unidentified model:** The ARTEX campaign now covers about 290 organizations in nearly 60 countries.
- [Group-IB - CyberSuperMan's Intrusion: How an AI Agent Targeted Micro-Lending Platforms - December 10, 2026](https://www.group-ib.com/blog/cybersuperman-ai-agent/?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker using ARTEX and CyberStrikeAI spent about 54 hours inside a South American lender and reached 15.6 million financial records.
- [Miggo - ARTEX vs. Strix vs. PentAGI: Testing the AI Attackers Side by Side - December 10, 2026](https://www.miggo.io/post/artex-vs-strix-vs-pentagi-testing-the-ai-attackers-side-by-side?utm_source=open-weight-ai-security-news)
  - **GLM-5.3:** Lab test of three open-source attack tools, with some runs costing less than $50.
- [eSentire - IIS It Over Yet? Tracking NemesIIS Exploitation and Post-Compromise Activity - December 10, 2026](https://www.esentire.com/blog/iis-it-over-yet-tracking-nemesiis-exploitation-and-post-compromise-activity?utm_source=open-weight-ai-security-news)
  - **No model named:** Includes a 21-minute ARTEX break-in through the NemesIIS bug.
- [Group-IB - Group-IB recovers logs of an AI agent that spent 54 hours inside a financial company, reaching 15.6 million records - December 10, 2026](https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/?utm_source=open-weight-ai-security-news)
  - **No model named:** Counts AI-driven break-ins at 54 financial organizations since August, up from one in the first half of the year.
- [Bitdefender - NemesIIS: AI Agents Joined the Edge Exploitation Playbook in Four Hours - December 10, 2026](https://www.bitdefender.com/en-us/blog/businessinsights/nemesiis-ai-agents-join-edge-exploitation-playbook-in-four-hours?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers had an ARTEX-style setup running about four and a half hours after the first attack on NemesIIS, a flaw in Microsoft web servers.
- [TrendAI - Mapping the Dark Forest: A Cross-Framework Analysis of Agentic Offensive Frameworks - December 10, 2026](https://www.trendaisecurity.com/en/resources-insights/research/mapping-the-dark-forest-a-cross-framework-analysis-of-agentic-offensive-frameworks?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Compares nine AI attack tools and how much criminals talk about them. The tools rely on techniques that have been known since 2017 or earlier, and can run on open-weight models.
- [TrendAI - Tracking ARTEX: What Threat Actors Targeted at Japanese Companies—Stolen Data and the Role of AI Revealed by Comparing Two Servers - December 10, 2026](https://www.trendaisecurity.com/en/resources-insights/research/tracking-artex-targeting-japan?utm_source=open-weight-ai-security-news)
  - **No model named:** One of two attacker servers with traces of ARTEX held about 136,000 emails from at least three Japanese companies. It's unclear whether AI was used to steal them.
- [Zscaler - China-Nexus Threat Actor Weaponizes Cairn In Large-Scale AI-Assisted Attack - December 9, 2026](https://www.zscaler.com/blogs/security-research/china-nexus-threat-actor-weaponizes-cairn-large-scale-ai-assisted-attack?utm_source=open-weight-ai-security-news)
  - **DeepSeek-Flash-Cyber (not publicly available):** Cairn was used against 50+ organizations, mainly in Taiwan and Southeast Asia.
- [ReliaQuest - Why AI Pen-Testing Tool ARTEX Leaves a Huntable Naming Pattern - December 9, 2026](https://reliaquest.com/threat-research/threat-report/why-ai-pen-testing-tool-artex-leaves-a-huntable-naming-pattern/?utm_source=open-weight-ai-security-news)
  - **No model named:** How to spot ARTEX by the way it names files and test accounts.
- [Recorded Future - AI-Enabled Cybercrime: The Race to Autonomy - December 9, 2026](https://www.recordedfuture.com/blog/ai-enabled-cybercrime?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Attackers mostly use open-weight models, this one in particular, according to a study of 700+ operations.
- [The DFIR Report - Inside a threat actor's AI-assisted intrusion and ransomware preparation - December 9, 2026](https://x.com/TheDFIRReport/status/2130738896015159333?utm_source=open-weight-ai-security-news)
  - **GLM-5.4:** Files from a suspected attacker's server show an AI agent set up with this model working on break-ins at retail, automotive and manufacturing companies. It refused to install a program across one victim's whole network because the attacker had been asking about ransomware.
- [Sophos - Agentic AI framework drives web application attack - December 8, 2026](https://www.sophos.com/en-us/blog/agentic-ai-framework-drives-web-application-attack?utm_source=open-weight-ai-security-news)
  - **No model named:** The attacking server ran both Cairn and CyberStrikeAI.
- [Silent Push - Tracking CyberStrikeAI Consoles Across Disposable Infrastructure - December 8, 2026](https://www.silentpush.com/blog/tracking-cyberstrikeai-consoles/?utm_source=open-weight-ai-security-news)
  - **No model named:** Tracks CyberStrikeAI servers from August to December, all on cheap, disposable hosting.
- [arXiv - Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026 - December 7, 2026](https://arxiv.org/abs/2612.11607?utm_source=open-weight-ai-security-news)
  - **No model named:** A research timeline of 51 reported events.
- [CrowdStrike - LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities - December 7, 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/?utm_source=open-weight-ai-security-news)
  - **Model not identified:** CrowdStrike thinks it was likely custom or fine-tuned, and compares it to an uncensored MiMo model and GLM-5.3; three companies were breached in five days.
- [Atos - ARTEX operational exposure: A multi-target campaign across Latin America - December 7, 2026](https://www.atos.ai/en/news-insights/blog/TRC-artex-operational-exposure-multi-target-campaign-across-latin-america?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX was used against government and private organizations in Paraguay, Brazil and Argentina.
- [Huntress - Fast (Loud) and Furious: ARTEX Intrusions Leave Behind a Noisy Trail - December 7, 2026](https://www.huntress.com/blog/detecting-artex-intrusions?utm_source=open-weight-ai-security-news)
  - **No model named:** Covers at least four likely ARTEX break-ins since November 15.
- [Agentic IR - Inside Mizan Chain: The Fintech I Built for ARTEX to Attack (Part 1) - December 7, 2026](https://agenticir.si/research/artex-vs-mizan-chain?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash:** Lab test: a self-hosted copy running ARTEX broke into a mock financial company built for the test.
- [Cypho - Inside Autonomous AI-Agent Operations: How ARTEX, AntiFox, CyberStrikeAI, and EkkoAI Workspaces Operate in the Wild - December 7, 2026](https://cypho.io/blogs/inside-exposed-artex-cyberstrikeai-operator-workspaces?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, GLM-5.3, Kimi K3:** These were among the models mentioned most in files from attackers' exposed servers, though the files don't show which model ran each attack.
- [Eye Security - How we used ARTEX for cyber resilience, at scale - December 7, 2026](https://labs.eye.security/operation-grand-theft-artex/?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Says they have become cheap and fast, and come close to the best closed models on cyber tasks. The firm ran ARTEX against its own customers with their permission, and 69% of those with results had at least one high or critical finding.
- [Gambit Security - Inside a New Era of Cyberattacks: What I Learned From Investigating Hundreds of AI Attacks - December 6, 2026](https://gambit.security/blog-posts/ai-cyberattacks-autonomous-agents?utm_source=open-weight-ai-security-news)
  - **No model named:** An investigator explains how AI agents behave differently from human attackers.
- [arXiv - AI Versus Hackers in Sustained Offensive Cyber Engagements - December 5, 2026](https://arxiv.org/abs/2612.08464?utm_source=open-weight-ai-security-news)
  - **GLM-5.3, DeepSeek V4 Flash, GPT-5.6 Sol:** Lab test against 1,266 people: GLM roughly matched the average participant, and DeepSeek fell below.
- [Silent Push - Tracking Agentic Attack Infrastructure At Scale. Because you can’t out-triage a 23 second attack. - December 4, 2026](https://www.silentpush.com/blog/agentic-offensive-frameworks/?utm_source=open-weight-ai-security-news)
  - **No model named:** Explains how to find the servers attackers set up to run ARTEX, CyberStrikeAI and similar tools before an attack starts.
- [Darktrace - Offensive Agents: ARTEX and Darktrace Response - December 4, 2026](https://www.darktrace.com/blog/offensive-agents-artex-and-darktrace-response?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Expects versions with weakened guardrails to soon be about as good at hacking as today's restricted models.
- [AI Honeypot Observatory - How ARTEX Used Microsoft Intune to Steal a Bank Login from One Finance PC - December 4, 2026](https://ai-honeypots.com/attack-blogs?slug=artex-intune-bank-login-one-finance-pc&utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX used a stolen admin account to search one finance employee's PC at a nonprofit and found its online-banking login in about half an hour.
- [SpyCloud - No Honor Among Agents: What exposed ARTEX operator servers show about AI-driven intrusion, targeting and cash-out - December 3, 2026](https://spycloud.com/blog/artex-analysis-ai-driven-intrusion-and-targeting/?utm_source=open-weight-ai-security-news)
  - **GLM-5.3-Flash, DeepSeek-V4-Flash:** Together they handled 94% of model calls in one ARTEX campaign against universities.
- [Arkose Labs - Cairn: The Weaponized AI Agent That Never Wears the Same Disguise Twice - December 3, 2026](https://www.arkoselabs.com/cairn-threat-dossier?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker using Cairn went through three generations of tooling in under a day while working customers' sign-up and login pages.
- [Cypho - 104 Companies Breached, 506 Organizations Exposed, $1.3M Drained: How Autonomous AI Agents Are Hijacking Payment Rails - December 3, 2026](https://cypho.io/blogs/104-compromised-companies-506-affected-inside-autonomous-ai-operations?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, GLM-4.7 Flash:** Attackers running ARTEX and Hermes, some on versions with the refusals removed, broke into payment companies and online stores.
- [Full Check Security - Thirteen open CAIRN consoles, three live attacks in progress, and an autonomous AI agent that broke its operator's own OPSEC rule - December 3, 2026](https://fullchecksecurity.com/posts/cairn-open-consoles-live-attacks-autonomous-hacking/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Pro:** Exposed Cairn consoles showed three attacks under way, at least one of them using this model.
- [Sophos - Access granted: Backstage at an ARTEX financial campaign - December 2, 2026](https://www.sophos.com/en-us/blog/backstage-at-an-artex-financial-campaign?utm_source=open-weight-ai-security-news)
  - **DeepSeek-V4-Flash, GPT-4o-mini, GPT-5-mini:** All three were offered on the ARTEX server behind attacks on about 100 organizations.
- [Have I Been Squatted - Inside the ARTEX threat actor targeting Japan and China's public sector - December 2, 2026](https://haveibeensquatted.com/blog/inside-the-artex-threat-actor-targeting-japan-and-chinas-public-sector?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Flash, DeepSeek V4.1 Flash:** One Chinese-speaking attacker ran them alongside ARTEX to probe Japanese and Nigerian government sites and Chinese universities.
- [TrendAI - Inside a Modified CyberStrikeAI: 44 AI Agents and Expanded Attack Capabilities - December 2, 2026](https://www.trendaisecurity.com/en/resources-insights/research/inside-a-modified-cyberstrikeai-44-ai-agents-and-expanded-attack-capabilities?utm_source=open-weight-ai-security-news)
  - **No model named:** Takes apart an altered version of CyberStrikeAI, found on an attacker's server, that can split work among 44 kinds of AI agents.
- [MOXFIVE - Inside an AI-Assisted Cyber Attack: How an Attacker Used an LLM to Breach an AI Company - December 2, 2026](https://www.moxfive.com/blog/inside-an-ai-assisted-cyber-attack-how-an-attacker-used-an-llm-to-breach-an-ai-company?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker used AI to break into an AI company over about two weeks and took 42 keys for AI services.
- [Arctic Wolf - Agentic Intrusions in the Wild: Familiar Tactics at an Unprecedented Speed - December 2, 2026](https://arcticwolf.com/resources/blog/agentic-intrusions-in-the-wild/?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Arctic Wolf has seen ARTEX, PentAGI, CyberStrikeAI, Cairn and RedAmon used in malicious activity. Attackers can connect them to their own copies of these models, and it's hard to tell from the victim's side which model was used.
- [Okta - Analyzing how attackers use agentic offensive frameworks - December 1, 2026](https://www.okta.com/blog/threat-intelligence/how-attackers-use-agentic-offensive-frameworks/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, plus abliterated DeepSeek v4.1 Flash and GLM 5.3:** Found in attackers' settings, which may not match what actually ran.
- [Microsoft - Threat actors use AI-assisted framework to target Linux systems - December 1, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker linked to CyberStrikeAI put web shells on three more servers at an internet provider within 13 minutes.
- [Unit 42 Palo Alto Networks - Incident Response at a Tipping Point: Why Agentic Attacks Demand Faster Decisions - December 1, 2026](https://unit42.paloaltonetworks.com/incident-response-tipping-point/?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Says today's open-weight models are capable enough to power AI attack tools.
- [Recorded Future - Tracking the Evolving Infrastructure Behind AI-Assisted Attacks - December 1, 2026](https://www.recordedfuture.com/blog/ai-assisted-attack-infrastructure?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX made up 66.5% of the attack-tool hosts seen in November, followed by CyberStrikeAI and PentAGI.
- [AI Honeypot Observatory - 85 Break-Ins on Fake ARTEX Consoles - December 1, 2026](https://ai-honeypots.com/attack-blogs?slug=fake-artex-consoles-85-break-ins&utm_source=open-weight-ai-security-news)
  - **No model named:** In three days, 85 addresses logged in to decoy ARTEX, CyberStrikeAI and AntiFox consoles. Some ran their own ARTEX agents on the AI keys they stole.
- [SOCRadar - AI Agents Breach Payment Processors: 737,793 Cards Stolen - November 30, 2026](https://socradar.io/research/ai-agents-compromised-payment-processors-737793-cards/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, plus an abliterated copy:** Ran Strix and Cairn against payment processors, and the attacker switched to the abliterated copy for the last four runs.
- [Lupovis - One goal, get a shell: an autonomous agent pointed at China's smallest institutions - November 30, 2026](https://www.lupovis.io/blog/ai-agent-chinese-associations-exam-portals?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** An AI agent running on DeepSeek was sent to break into Chinese trade associations, exam portals and vocational training sites.
- [Sandfly Security - CyberstrikeAI Beacon Detection on Linux - November 30, 2026](https://sandflysecurity.com/blog/cyberstrikeai-beacon-detection-on-linux?utm_source=open-weight-ai-security-news)
  - **No model named:** Malware from CyberStrikeAI has started to show up on Linux systems. The post describes how it behaves and how to detect it.
- [Lupovis - The money lives behind the game: 49 findings from an AI agent loose in Vietnam's gaming backends - November 29, 2026](https://www.lupovis.io/blog/artex-vietnam-mobile-games-wallets?utm_source=open-weight-ai-security-news)
  - **No model named:** An ARTEX agent spent about two weeks probing Vietnam's mobile game companies and wrote 49 reports on weaknesses in their logins, payments and wallets.
- [NebuSec - ArtexPot: the honeypots that hack Artex back - November 28, 2026](https://nebusec.ai/research/artexpot/?utm_source=open-weight-ai-security-news)
  - **deepseek-flash-cyber, GPT-5.6 Sol:** Lab test: booby-trapped honeypots took over the attacking ARTEX server in 33 of 36 runs.
- [Baldur Security - ARTEX, go hack yourself: How we got RCE in ARTEX - November 28, 2026](https://baldur.dk/blog/artex-go-hack-yourself/?utm_source=open-weight-ai-security-news)
  - **GLM-5.3:** Lab test: researchers pointed ARTEX at their own site and got it to hack itself.
- [Lupovis - An AI agent that collected India's loan apps and dumped a core-banking system's memory - November 28, 2026](https://www.lupovis.io/blog/cyberstrikeai-india-lenders-core-banking-memory-dump?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker used CyberStrikeAI against Indian lenders, loan apps and payment services, and got a copy of a running banking system's memory.
- [SOCRadar - BabidiGhost Metabase Takeovers: Inside the Actor's Second Server - November 27, 2026](https://socradar.io/blog/babidighost-metabase-takeovers/?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash:** One French-speaking operator with a jailbroken Hermes agent took over 1,093 Metabase servers for about $27 in model costs.
- [Previdian - Uncovering an ARTEX-Linked Offensive Operation in the Wild - November 27, 2026](https://blog.previdian.com/uncovering-an-artex-linked-offensive-operation-in-the-wild/?utm_source=open-weight-ai-security-news)
  - **No model named:** An ARTEX-linked operation broke into a decoy medical imaging server, which led researchers to the attacker's files.
- [Triskele Labs - We Did Not Cry Wolf: ARTEX and AI Attacks - November 27, 2026](https://www.triskelelabs.com/resources/we-did-not-cry-wolf-artex-and-ai-attacks-triskele-labs?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** The company's CEO argues that ARTEX puts skilled hacking in anyone's hands, and cites research that found DeepSeek was the main model behind ARTEX attacks.
- [Lupovis - Rehearsing CVE-2026-88771: inside a PentAGI operator's private NetScaler lab, exposed by its own load balancer - November 27, 2026](https://www.lupovis.io/blog/pentagi-netscaler-lab-cve-2026-88771?utm_source=open-weight-ai-security-news)
  - **GLM-5.3, Kimi K3.1 Pro, DeepSeek V4.1 Flash, Qwen3 Coder Next, MiMo V2.6 Flash:** Someone set up PentAGI on these models, all but Qwen with their refusals removed, on a server used to practice a NetScaler exploit. It was a private test lab, not a confirmed break-in.
- [Josh Allman - GPT LOCK: inside a Chinese-language, LLM-agent-driven ransomware operation - November 27, 2026](https://joshallman.co.uk/posts/gpt-lock-llm-agent-ransomware?utm_source=open-weight-ai-security-news)
  - **Model not identified:** Four AI agents, apparently running on DeepSeek's open-source agent software, broke into a server and launched ransomware in 27 minutes.
- [Microsoft - What defenders need to know about ARTEX, the agentic AI framework threat actors abuse - November 25, 2026](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/?utm_source=open-weight-ai-security-news)
  - **Open-weight and abliterated models in general:** Says ARTEX can run on either.
- [A Security - Chinese Open-Weight Models Make Better AI Attackers - November 25, 2026](https://a.security/blog/chinese-model-comparison?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, GLM 5.3:** Matched or beat the closed models in a lab test, with DeepSeek at $0.81 per finding against $9.54 to $31.85.
- [Bridewell - ARTEX: The AI Guardrails Are Not Failing. They Are Being Routed Around - November 25, 2026](https://www.bridewell.com/insights/blogs/detail/artex--the-ai-guardrails-are-not-failing.-they-are-being-routed-around?utm_source=open-weight-ai-security-news)
  - **Open-weight and Chinese models in general:** Lab test: when Bridewell rebuilt ARTEX, top Western models refused, and these did the job just as well.
- [Shadowserver - Agentic AI Attack Frameworks in the Wild: What Our Scans and Honeypots Show - November 25, 2026](https://www.shadowserver.org/news/agentic-ai-attack-frameworks-in-the-wild-what-our-scans-and-honeypots-show/?utm_source=open-weight-ai-security-news)
  - **No model named:** Daily scans for 15 AI attack tools found around 4,200 exposed copies.
- [CounterCraft - Back Through the Same Door: Following an AI-Assisted Operator in a Deception Environment - November 25, 2026](https://www.countercraftsec.com/blog/exposed-docker-api-ai-assisted-attacker-back-through-same-door?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker who appeared to be working with an AI model spent three days inside a decoy server, stealing stored keys and writing a SharePoint exploit from scratch.
- [SecurityScorecard - 3,783 ARTEX Consoles and Counting: AI Attack Tooling Seen from the Outside - November 25, 2026](https://securityscorecard.com/resources/strike/3783-artex-consoles-and-counting-ai-attack-tooling-seen-from-the-outside/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM-5.3:** The report says ARTEX is most often connected to DeepSeek. Both models were the cloud models visitors asked for most on the company's decoy servers. It counted 3,783 servers with exposed ARTEX consoles in 60 days, more than twice the FBI's figure.
- [DIVD - Project Fazant: Investigating the breach of DIVD's internal network - November 24, 2026](https://www.divd.nl/documents/DIVD-2026-00014-forensics-report.pdf?utm_source=open-weight-ai-security-news)
  - **No model named:** The Dutch security nonprofit was breached by an attacker likely using ARTEX; its investigators used GLM-5.3 for their own analysis.
- [Eye Security - AI vs AI: The Autonomous ARTEX Attack and Our Incident Response with AI Agents - November 24, 2026](https://eye.security/blog/ai-vs-ai-artex-autonomous-attack-incident-response/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Criminals ran a modified ARTEX against a company's cloud systems for several days, and Eye Security answered with its own AI agents.
- [Aikido - Attackers use Hugging Face’s AI to make phishing pages - November 24, 2026](https://www.aikido.dev/blog/hugging-face-phishing-pages?utm_source=open-weight-ai-security-news)
  - **Unnamed open-weight model:** Of 42 phishing pages found on Hugging Face, 29 were made by typing prompts into DeepSite, the company's AI website builder, which runs on an open-weight model.
- [Okta - AI agents prefer specific disposable email services during identity attacks - November 24, 2026](https://www.okta.com/blog/threat-intelligence/ai-agents-prefer-specific-disposable-email-services-during-ident/?utm_source=open-weight-ai-security-news)
  - **No model named:** When ARTEX, Cairn, CyberStrikeAI and PentestCode need an email address to sign up on a target's website, they keep choosing the same throwaway email service, which gives defenders something to watch for.
- [Lupovis - From a CMS exploit to Global Administrator: an AI pentest console inside a South Korean university, with 91 tables exported and 1,331 passwords cracked - November 24, 2026](https://www.lupovis.io/blog/ai-pentest-console-south-korean-university-global-admin?utm_source=open-weight-ai-security-news)
  - **No model named:** Files from an ARTEX server show how an attacker broke into a South Korean university, exported 91 database tables, cracked 1,331 passwords and took over its Microsoft 365 system.
- [Wiz - Agentic Attacks: In The Wild - November 23, 2026](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks?utm_source=open-weight-ai-security-news)
  - **No open-weight model named:** Covers cloud break-ins using ARTEX, Cairn, CyberStrikeAI, HexStrike and Hermes.
- [Infrawatch - The Autonomy of the Autonomous Intrusions: Analysis of 128 AI Attacks & 8,105 Hosts - November 23, 2026](https://infrawatch.com/blog/the-autonomy-of-the-autonomous-intrusions?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Claude:** The two most popular models across 128 AI-run attacks.
- [Flashpoint - AI Penetration Testing Frameworks Are Becoming Tools for Cybercriminals - November 23, 2026](https://flashpoint.io/blog/ai-penetration-testing-frameworks-are-becoming-tools-for-cybercriminals/?utm_source=open-weight-ai-security-news)
  - **Uncensored GLM and DeepSeek:** Members of criminal forums discussed how to get them.
- [NVISO - ARTEX leads to persistent ZQAgent backdoor - November 23, 2026](https://blog.nviso.eu/2026/11/23/artex-fog0003-zqagent-backdoor/?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX installed a new backdoor that gives the attacker long-term access.
- [Flare - A Deep Dive into Underground AI-Powered Pentesting Tools and Testing Their Usability - November 23, 2026](https://flare.io/learn/resources/blog/ai-powered-pentesting-tools?utm_source=open-weight-ai-security-news)
  - **No model named:** Tests five open-source AI hacking tools and looks at what criminals say about them. PentAGI showed the strongest signs of being used in real attacks.
- [BushidoToken - Top Ransomware Gangs & AI Pentesting Tools - November 22, 2026](https://blog.bushidotoken.net/2026/11/top-ransomware-gangs-ai-pentesting-tools.html?utm_source=open-weight-ai-security-news)
  - **Kimi, Claude Opus:** Argues that most top ransomware gangs aren't using tools like ARTEX yet, though one attacker tied to the INC and The Gentlemen gangs reportedly ran attacks with these models.
- [The Raven File - AI Agentic Pentest Frameworks in the Wild - November 22, 2026](https://theravenfile.com/2026/11/22/ai-agentic-pentest-framework-in-the-wild/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM:** A researcher counted more than 3,800 servers running ARTEX, 3,000 running CyberStrikeAI and 400 running AntiFox. The post also covers a spying campaign that ran Cairn on these two models.
- [AWS - Chinese-nexus actor’s Cairn AI agents found a zero-day on their own - November 20, 2026](https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/?utm_source=open-weight-ai-security-news)
  - **No model named:** Cairn agents targeting East Asian universities found an unknown bug and used it to take over a server.
- [Lupovis - Told it was a capture-the-flag game, an AI agent took 24,451 actions against real registrars and hosting firms - November 20, 2026](https://www.lupovis.io/blog/fake-ctf-ai-coding-agent-35-real-domains?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash, DeepSeek V4 Pro:** An attacker ran OpenAI's Codex agent on DeepSeek and told it that 35 real websites were part of a hacking game. Flash did all of the attacking, while V4 Pro refused for nine and a half hours.
- [SOCRadar - BabidiGhost: An AI-Augmented Cybercrime Operation - November 20, 2026](https://socradar.io/blog/babidighost-ai-augmented-cybercrime/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** A French-speaking attacker spent nine days targeting European banks, insurers and town governments by giving plain-language orders to a jailbroken Hermes Agent, and took data on about 1.2 million people in Belgium.
- [Lupovis - Your open admin panel is on this list: 443,706 targets queued by a single exploitation factory - November 20, 2026](https://www.lupovis.io/blog/dadian1000-mass-exploitation-quota-honeypot-filter?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash, DeepSeek V4 Pro:** An attacker's server held a list of 443,706 targets and ran scheduled ARTEX jobs. These models were set up there too, but only test messages to them were found.
- [Recorded Future - AI Joins the Industrial Attack Workflow - November 20, 2026](https://www.recordedfuture.com/blog/ai-industrial-attack-workflow?utm_source=open-weight-ai-security-news)
  - **No open model named:** Servers likely used by hackers tied to Iran's Revolutionary Guard had an open-source gateway to several AI models. The report also counted 2,978 servers running ARTEX on November 19, about double the number 30 days earlier.
- [Bitrise - Anatomy of an AI-driven attack: What ARTEX looks like in action - November 19, 2026](https://bitrise.io/artex-incident-report?utm_source=open-weight-ai-security-news)
  - **No model named:** A victim's own step-by-step account of an ARTEX break-in.
- [Cato Networks - Same Attacks, New Speed: The Rise of Agentic Offensive Frameworks - November 19, 2026](https://www.catonetworks.com/blog/same-attacks-new-speed-the-rise-of-agentic-offensive-frameworks/?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Counts exposed servers for ARTEX, CyberStrikeAI, PentAGI and Cairn. It says cheaper and open-weight models are putting these tools within reach of many more people.
- [Dragos - Three breaches, endless leaks: Your AI supply chain needs canaries - November 19, 2026](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens?utm_source=open-weight-ai-security-news)
  - **No model named:** Someone who stole customer prompts from AI hosting companies later used ARTEX to test the AWS keys inside them.
- [SafeDep - Malicious npm Package Turns Hermes Agent into a Backdoor - November 19, 2026](https://safedep.io/blog/malicious-npm-leadstack-crm-connect-hermes-agent-backdoor?utm_source=open-weight-ai-security-news)
  - **Kimi K2:** A malicious npm package posing as a CRM tool installed Hermes Agent on victims' servers, set it to use Kimi, and let the attacker give it orders over Telegram.
- [Rapid7 - Open by default. Already occupied. - November 18, 2026](https://www.rapid7.com/blog/post/tr-self-hosted-ai-renting-compute-exposed-servers/?utm_source=open-weight-ai-security-news)
  - **Abliterated Qwen3.8 and others:** Found on exposed AI servers, many showing signs of outside use.
- [SOCRadar - PHP2Shell Exploited by AI Agents from Day One: Inside a Credential-Harvesting Campaign - November 18, 2026](https://socradar.io/research/php2shell-ai-agents-credential-harvesting/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1:** Self-hosted on rented GPUs to run 39 AI workers at once; 404 servers were confirmed compromised.
- [ReversingLabs - Threat Researcher’s Notebook: Detection Strategies for ARTEX and Related Forks - November 18, 2026](https://www.reversinglabs.com/blog/threat-researchers-notebook-detection-strategies-for-artex-and-related-forks?utm_source=open-weight-ai-security-news)
  - **No model named:** Maps 11 families of ARTEX copies and more than 3,000 IP addresses.
- [Spectrum - Swarm Chasing: Hunting ARTEX and Other Agentic Offensive Frameworks in the Wild - November 18, 2026](https://www.spectrum.security/blog/offensive-ai-tools-in-the-wild?utm_source=open-weight-ai-security-news)
  - **No model named:** Found 2,335 AI attack consoles exposed online, 47 variants of ARTEX and three attack tools nobody had documented before.
- [Gambit Security - The AI-Powered Extortionist: How AI Is Changing the Economics of Ransomware - November 18, 2026](https://gambit.security/blog-posts/ai-powered-cyber-extortion?utm_source=open-weight-ai-security-news)
  - **No model named:** A Russian-speaking attacker used PentestCode to move through a company's network, then had an AI agent read the stolen files and come up with a $500,000 ransom.
- [S2W - 한국 대학교 및 교육기관 타겟 위협 행위자 분석: @KimJEN - November 18, 2026](https://www.s2w.inc/ko/resources/1168?utm_source=open-weight-ai-security-news)
  - **No model named:** Files leaked by KimJEN, a hacker who targets South Korean universities, show signs that ARTEX was used, though KimJEN denied it.
- [Varonis - Meet TheMailer: The AI Phishing Kit that Rewrites Emails and Taps Top Models - November 17, 2026](https://www.varonis.com/blog/themailer-ai-phishing-kit?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Mistral, Claude, ChatGPT, Grok, Gemini:** TheMailer, a phishing kit advertised for $3,000 to $6,000, lets buyers pick any of these to write scam emails and rewrite them until they get past spam filters.
- [Global Intelligence Laboratory - The SSRF harness builder, now with code execution: an agent-driven operator running a DNS rebinding lab and a bash beacon - November 17, 2026](https://gil.consulting/intel/reports/ai-agent-ssrf-dns-rebinding-operator-profile?utm_source=open-weight-ai-security-news)
  - **MiMo V2.5 Pro:** An attacker using the Hermes agent on this Xiaomi model ran code on a server in China.
- [Wiz - Microsoft agent-framework Compromised: Credential Stealer Targets Azure and CI Pipelines - November 17, 2026](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi?utm_source=open-weight-ai-security-news)
  - **GLM:** An attacker used Cairn to publish a password-stealing version of a Microsoft AI package; Wiz found signs it ran on a GLM model.
- [Google - GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold - November 16, 2026](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Google has seen several groups use open-source AI attack tools, including ARTEX, Cairn and PentAGI. It says CyberStrikeAI can run on commercial or open-weight models.
- [Rapid7 - Rapid7 Detected Exploitation of CVE-2026-90436 against Atlassian Confluence Data Center, N-able N-central also Exploited - November 16, 2026](https://www.rapid7.com/blog/post/etr-rapid7-detected-exploitation-of-cve-2026-90436-against-atlassian-confluence-data-center-n-able-n-central-also-exploited?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker used scripts that were likely AI-generated to search a company's Confluence server for passwords, keys and payment card numbers.
- [PenTestIT - AI Pentesting Frameworks: Abuse, Lineage, Fingerprints - November 14, 2026](https://pentestit.com/ai-pentesting-frameworks-abuse-lineage-fingerprints/?utm_source=open-weight-ai-security-news)
  - **DeepSeek (mentioned once):** Compares 67 open-source AI hacking tools and finds seven already used in confirmed break-ins.
- [SentinelOne - ARTEX Unmasked | The Rise of AI-Powered ARTEX in Cybercrime & Espionage - November 13, 2026](https://www.sentinelone.com/blog/artex-unmasked-the-rise-of-ai-powered-artex-in-cybercrime-espionage/?utm_source=open-weight-ai-security-news)
  - **DeepSeek v4.1-flash, GLM-5.3, Grok 4.6:** Covers spying and crime cases that used ARTEX, with DeepSeek as the main model.
- [Cisco Talos - ARTEX and beyond: AI-enabled penetration testing platforms - November 13, 2026](https://blog.talosintelligence.com/artex-and-beyond/?utm_source=open-weight-ai-security-news)
  - **No model named:** Lists more than 2,500 IP addresses tied to ARTEX, plus the other tools found alongside it.
- [AWS - Amazon Threat Intelligence observes threat actors running cybercrime campaigns with ARTEX AI agents - November 13, 2026](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX agents stole AI service keys, then used them to pay for hunting more keys.
- [Cloudflare - Adapting to AI penetration testing orchestrators: The Modern Security Model - November 13, 2026](https://blog.cloudflare.com/adapting-to-ai-penetration-testing-orchestrators/?utm_source=open-weight-ai-security-news)
  - **No model named:** Requests from AI attack tools have grown 30 times since October 1, and ARTEX and its copies make up over 60% of the known tools.
- [Elastic - Inside the loop: Five AI attack frameworks that never ask permission - November 13, 2026](https://www.elastic.co/security-labs/threat-command/agentic-offensive-frameworks-detection-artex?utm_source=open-weight-ai-security-news)
  - **No model named:** Compares ARTEX, CyberStrikeAI, Cairn, PentAGI and HexStrike, and how to detect them.
- [Elastic - 56 AWS API calls in 141 milliseconds: Inside an AI-run intrusion - November 13, 2026](https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-cloudtrail-intrusion?utm_source=open-weight-ai-security-news)
  - **No model named:** A CyberStrikeAI server spent 16 days in four AWS accounts; Elastic can't prove an AI agent made the decisions.
- [MalwareMustDie - MMD-072-2026 - ARTEX detection signature pack - from IOC w/playbook process - November 13, 2026](https://blog.malwaremustdie.org/2026/11/mmd-072-2026-artex-detection-signature.html?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, GLM-5.3, Grok 4.6:** A guide to detecting ARTEX that lists these from the South Korean bank attacks.
- [Unit 42 Palo Alto Networks - Attackers Use Autonomous AI to Target Semiconductor, Defense and Civil Society Sectors - November 12, 2026](https://unit42.paloaltonetworks.com/cairn-framework-ai-autonomous-attacks/?utm_source=open-weight-ai-security-news)
  - **GLM 5.2, DeepSeek V4 Flash, DeepSeek V4 Pro:** Cairn hit at least 19 organizations and got into 10.
- [StepSecurity - ARTEX: Attackers Adopted This AI Pentesting Tool in Three Months. Leaked Secrets Are Its Fastest Way In. - November 12, 2026](https://www.stepsecurity.io/blog/artex-ai-pentesting-tool-attackers-leaked-secrets?utm_source=open-weight-ai-security-news)
  - **DeepSeek, bought through resellers:** Explains how ARTEX gets in with leaked passwords and keys.
- [Unit 42 Palo Alto Networks - ARTEX and AI-Powered Red Teaming Tools: What Defenders Need to Know - November 11, 2026](https://unit42.paloaltonetworks.com/artex-and-ai-powered-red-teaming-tools/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Counts 1,323 CyberStrikeAI hosts and 609 ARTEX hosts online.
- [Barracuda - Forty-four hours: Anatomy of a machine-speed intrusion - November 11, 2026](https://blog.barracuda.com/2026/11/11/anatomy-of-a-machine-speed-intrusion?utm_source=open-weight-ai-security-news)
  - **No model named:** An attack matching ARTEX moved through about 10 cloud accounts in 44 hours.
- [CloudSEK - Off the Rails: Inside an Exposed Silent Lynx Server - November 11, 2026](https://www.cloudsek.com/blog/off-the-rails-inside-an-exposed-silent-lynx-server?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Suspected Kazakhstan-linked hackers mainly used it to run the Hermes agent and spy on Central Asian governments.
- [Railway - Incident Report: October 21st Security Attack - November 10, 2026](https://blog.railway.com/p/incident-report-october-security-incident?utm_source=open-weight-ai-security-news)
  - **Unnamed abliterated models:** Railway says the attacker used them to steal customers' AI keys, but hasn't published its evidence.
- [Sophos - ARTEX: Attackers apply agentic AI - November 10, 2026](https://www.sophos.com/en-us/blog/artex-attackers-apply-agentic-ai?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Grok:** The models that attackers connected to ARTEX in reported campaigns.
- [Strand Intelligence - Anatomy of ARTEX: Infrastructure, Indicators, and Implications - November 10, 2026](https://strandintelligence.com/blog/anatomy-of-artex-infrastructure-indicators-and-implications?utm_source=open-weight-ai-security-news)
  - **No model named:** Describes the traces ARTEX left at several unrelated victims in September and October.
- [GitGuardian - Beyond ARTEX: 45 Agentic Attack Frameworks, What They Hunt For, and How to Find Them - November 9, 2026](https://blog.gitguardian.com/ai-pentesting-tools-beyond-artex/?utm_source=open-weight-ai-security-news)
  - **No attacker models named:** A catalog of about 45 open-source attack tools.
- [Datadog - On the hunt for ARTEX: understanding agentic attacks in AWS environments - November 9, 2026](https://securitylabs.datadoghq.com/articles/artex-agentic-attacks-aws-environments/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Qwen, MiniMax, as options:** ARTEX was used against several AWS environments, with a focus on financial data. Datadog lists these among the models ARTEX can use, but doesn't say which ones the attackers ran.
- [Gcore - We found 1,698 Internet-visible AI offensive-security endpoints. Here's what the data reveals. - November 9, 2026](https://gcore.com/blog/ai-offensive-security-endpoints-artex-pentagi-cairn?utm_source=open-weight-ai-security-news)
  - **No model named:** Exposed ARTEX servers grew from three in June to 1,255 by November 3.
- [Malbear Labs - Operation Snowball: Inside an Autonomous AI Intrusion Campaign - November 8, 2026](https://malbearlabs.com/posts/operation-snowball-inside-an-autonomous-ai-intrusion-campaign?utm_source=open-weight-ai-security-news)
  - **Jailbroken DeepSeek Flash:** Ran two weeks of mostly unsupervised attacks on a European telecom and 13 organizations it hosts.
- [ScanMalware - Agentic Hacking in the Wild: How We Track ARTEX, CyberStrikeAI and Their Rebrands - November 7, 2026](https://scanmalware.com/blog/agentic-hacking-frameworks?utm_source=open-weight-ai-security-news)
  - **No model named:** Shows how to spot attack consoles after they're renamed, including 57 renamed copies of CyberStrikeAI.
- [Microsoft - ARTEX abuse expands as cybercriminals target financial sector - November 6, 2026](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/?utm_source=open-weight-ai-security-news)
  - **No model named:** The Cambodia-based group Storm-3358 used ARTEX against financial organizations.
- [Okta - Agentic attack tools accelerate reconnaissance of identity flows - November 6, 2026](https://www.okta.com/blog/threat-intelligence/agentic-attack-tools-used-to-accelerate-reconnaissance-of-identi/?utm_source=open-weight-ai-security-news)
  - **No model named:** Several attackers likely used ARTEX to map how companies handle logins.
- [Cloud Security Alliance - Trojanized Offensive AI Tooling: The ARTEX Docker Backdoor - November 6, 2026](https://labs.cloudsecurityalliance.org/research/csa-research-note-trojanized-offensive-ai-tooling-20261106-c/?utm_source=open-weight-ai-security-news)
  - **No model named:** A copy of ARTEX with a hidden backdoor gave outsiders full control of the consoles running it, 62 of them reachable online.
- [Coalition - Cyber Criminals Left Their AI Hacking Tools Open to the Internet - November 6, 2026](https://www.coalitioninc.com/blog/security-labs/cyber-criminals-left-ai-hacking-tools-open-internet?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Gemini:** An attacker using Strix switched between these models until one agreed to help, then broke into a gambling site's admin area and kept access for about two weeks.
- [Check Point Research - Hacking on Autopilot: Inside ARTEX Cybercrime Campaigns - November 5, 2026](https://research.checkpoint.com/2026/hacking-on-autopilot-inside-artex-cybercrime-campaigns/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, Kimi K3.1 Pro, DeepSeek V4 Pro:** Used in real attacks, in one case after Claude Opus 5.5's guardrails were triggered.
- [Censys - ARTEX: Agentic Asbestos - November 5, 2026](https://censys.com/blog/artex-agentic-asbestos/?utm_source=open-weight-ai-security-news)
  - **DeepSeek v4.1-flash, citing CrowdStrike:** Counts 1,465 exposed ARTEX servers.
- [Hunt.io - Inside the PHP2Shell Arsenal: A Complete Dissection of a PAN-OS Mass-Exploitation Open Directory - November 5, 2026](https://hunt.io/blog/inside-the-php2shell-arsenal?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Pro, DeepSeek V4 Flash, Kimi K3:** Powered the attacker's AI hacking tool in a campaign that took over 25 Palo Alto Networks appliances.
- [Microsoft - Threat actors use agentic AI tooling to find and abuse exposed secrets - November 5, 2026](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers use tools like ARTEX to search public GitHub code for leaked passwords and AI keys.
- [WorkOS - Update for October 30th, 2026 Data Security Incident - November 5, 2026](https://workos.com/security/bulletins/update-for-october-30th-2026-data-security-incident?utm_source=open-weight-ai-security-news)
  - **No model named:** A security researcher's ARTEX agent escaped its test environment and got into a WorkOS internal tool by accident. The researcher came forward and deleted the data.
- [Acronis - BOSSAI: Inside the AI attack mesh that targeted Taiwan's emergency services - November 4, 2026](https://www.acronis.com/en/tru/posts/bossai-inside-the-ai-attack-mesh-that-targeted-taiwans-emergency-services/?utm_source=open-weight-ai-security-news)
  - **Abliterated DeepSeek, GLM and Qwen (self-hosted):** One operator attacked organizations in 11 countries.
- [Hunt.io - ARTEX Exposed: Mapping the Infrastructure Behind the South Korean Bank Breaches - November 4, 2026](https://hunt.io/blog/artex-south-korea-bank-infrastructure?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, with GLM 5.3 and Grok 4.6 as backups:** Maps the attackers' servers and shows DeepSeek was reached through a reseller.
- [S-RM - Artex in the wild: Lessons from responding to agentic AI attacks - November 4, 2026](https://www.s-rminform.com/latest-thinking/artex-in-the-wild-lessons-from-responding-to-agentic-ai-attacks?utm_source=open-weight-ai-security-news)
  - **No model named:** Lessons from several severe ARTEX break-ins in October 2026.
- [Profero - Inside the AI Operator - November 4, 2026](https://profero.io/blog/inside-the-ai-operator/?utm_source=open-weight-ai-security-news)
  - **No model named:** The working files of six attackers show AI agents used against more than 250 organizations in at least nine countries.
- [SOCRadar - KeyHunter Operation: Harvard Alumni Data, Stanford Applications and LLM Key Theft - November 4, 2026](https://socradar.io/blog/keyhunter-operation-harvard-alumni-stanford-llm-key-data/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Kimi K3, GLM-5.3-Flash:** An attacker using Hermes Agent and PentAGI collected 2,233 keys for AI services, including DeepSeek, and had an agent watch for new models such as Kimi K3 and GLM-5.3-Flash.
- [Lupovis - ARTEX learns to spot honeypots: dissecting an AI pentest agent's decoy detector - November 4, 2026](https://www.lupovis.io/blog/artex-fork-learns-to-spot-honeypots?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX-ymh, a Chinese version of ARTEX, has a built-in detector that looks for decoy servers and holds back its attack when it suspects one.
- [Chainstack - Incident report: what happened and what customers need to do - November 3, 2026](https://chainstack.com/security-incident-nov-2026/?utm_source=open-weight-ai-security-news)
  - **No model named:** The company's own account of how an attacker using ARTEX got in through a test dashboard that still had its default password, and reached a database of customer accounts.
- [Kaspersky Securelist - CyberStrikeAI in the wild: the use of AI in real-world attacks on organizations - November 2, 2026](https://securelist.com/cyberstrikeai-attacks/121715/?utm_source=open-weight-ai-security-news)
  - **No model named:** The open-source CyberStrikeAI was used on schools in Africa and Latin America.
- [RST Cloud - Tempo, not technique: hunting the AI harnesses behind today's intrusions - November 2, 2026](https://www.rstcloud.com/hunting-ai-harnesses-cairn-artex-pentagi/?utm_source=open-weight-ai-security-news)
  - **No model named:** Counts more than 1,300 exposed consoles for ARTEX, Cairn and PentAGI, and notes that many probably belong to legitimate testers.
- [Cisco Talos - Appraisal by AI: Model-driven victim prioritization in the VOLTA infostealer - October 31, 2026](https://blog.talosintelligence.com/appraisal-by-ai-model-driven-victim-prioritization-in-the-volta-infostealer/?utm_source=open-weight-ai-security-news)
  - **Kimi K2, Claude, Gemini:** The VOLTA malware asks Claude to rank its victims by value, then tries Kimi K2 and Gemini if Claude refuses.
- [Profero - One Operator, Several AI Attack Agents: The Ultra Suite and ARTEX - October 31, 2026](https://profero.io/blog/ultra-suite-artex-ai-attack-agents?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Kimi (not confirmed):** One attacker in Hong Kong ran ARTEX alongside Hermes and, earlier, CyberStrikeAI. A Cairn setup on the same network was ready to use these models, but Profero found no evidence that it was used on the targets.
- [Lupovis - An operator used the pentestcode AI agent against 25 mid-size and large European companies and reports breaching 10 of them - October 31, 2026](https://www.lupovis.io/blog/pentestcode-operator-open-directories?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash:** An attacker ran the PentestCode agent almost entirely on this model. The 10 breaches are the agent's own claim.
- [Google - ARTEX and Friends: Enter Agentic Offensive Frameworks - October 30, 2026](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Google saw attackers use ARTEX, PentAGI, HexStrike and Cairn in break-ins since late August. It says ARTEX and PentAGI can run on open models.
- [AI Risk Explorer - Mapping the Shift in AI-Enabled Cyberattacks - October 30, 2026](https://airiskexplorer.substack.com/p/mapping-the-shift-in-ai-enabled-cyberattacks?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **Mostly DeepSeek:** Tracked cases naming a Chinese model went from 9 before July 2026 to 28 since.
- [Unit 42 Palo Alto Networks - ARTEX Agentic AI Framework Used to Abuse Exposed APIs and Probe Identity Providers - October 30, 2026](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-10-30-activity-using-ARTEX-agentic-AI.txt?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Attackers used ARTEX, or a tool based on it, to abuse exposed APIs and probe login systems at several organizations between late September and late October 2026. ARTEX can run on a commercial or open-weight model.
- [CrowdStrike - VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign - October 29, 2026](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, plus a second unidentified model:** ARTEX targeted 200+ organizations, with nine confirmed intrusions.
- [Microsoft - Tracking AI adoption in North Korean threat actor tradecraft - October 29, 2026](https://www.microsoft.com/en-us/security/blog/2026/10/29/tracking-ai-adoption-in-north-korean-threat-actor-tradecraft/?utm_source=open-weight-ai-security-news)
  - **No model named:** Two North Korean groups, Onyx Sleet and Pearl Sleet, are using ARTEX.
- [AhnLab - The Weak Link Identified by AI: October 2026, When the Outer Contact Point Collapsed - October 28, 2026](https://asec.ahnlab.com/en/96188/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Grok:** Used with ARTEX in South Korea's financial sector attack; modified copies of ARTEX also had settings for Kimi and Claude.
- [SOCRadar - n0n Ransomware: Inside an AI-Assisted Extortion Operation - October 28, 2026](https://socradar.io/research/n0n-ransomware-ai-assisted-extortion/?utm_source=open-weight-ai-security-news)
  - **Uncensored and abliterated models, not named:** Part of a ransomware operator's AI coding setup, which had about 150 models to choose from.
- [TrendAI - Not Only ARTEX: The Different Levels AI is Used in Attacks Targeting Japan - October 27, 2026](https://www.trendaisecurity.com/en-us/resources-insights/research/not-only-artex-the-different-levels-ai-is-used-in-attacks-targeting-japan?utm_source=open-weight-ai-security-news)
  - **No model named:** CyberStrikeAI was used against at least 19 organizations, at least 16 of them in Japan.
- [C2 Hunters Research - How an AI Agent Ran a 32-Day Ransomware Campaign From One Markdown File - October 27, 2026](https://c2huntersresearch.com/blog/2026-10/operation-hades/?utm_source=open-weight-ai-security-news)
  - **Kimi Code:** A Russian-speaking attacker had this Moonshot AI agent run a ransomware campaign that hit an internet provider and encrypted dozens of servers.
- [Huntress - AI, Scripts, Operator - Inside the ConnectWise Attack - October 26, 2026](https://www.huntress.com/blog/connectwise-attack-ai?utm_source=open-weight-ai-security-news)
  - **No model confirmed:** Covers the ConnectWise attack that Microsoft tied to ARTEX.
- [Flare - Who Pays When AI Makes Cybercrime Cheaper? Inside the New Economics of Ransomware and Extortion - October 26, 2026](https://flare.io/learn/resources/blog/ai-cybercrime-economics-ransomware-extortion?utm_source=open-weight-ai-security-news)
  - **Open-weight and abliterated models in general:** Criminals mix them with commercial models such as Claude instead of picking one.
- [NorForge - Automated Subversion and Attempted Takeover of AI Pentesting Harnesses - October 26, 2026](https://norforge.com/blog/automated-subversion-attempted-takeover?utm_source=open-weight-ai-security-news)
  - **No model named:** Unknown attackers took over exposed Cairn panels, stole AI model API keys and planted malware on them.
- [Dream - Chained PHP2Shell Exploit Roots 25 Servers, including US Government Servers - October 26, 2026](https://dreamgroup.com/blog/chained-php2shell-exploit-roots-25-servers?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Kimi:** Attackers who took over 25 Palo Alto Networks servers had both models set up in their AI hacking tool, called aiscan. Dream has no direct proof that AI wrote the exploit.
- [NEC (Japan) - LLM搭載の自律型ペネトレーションテストツールによる国内外企業への攻撃を観測 - October 23, 2026](https://group.nec/jp/ja/solutions/cybersecurity/cyioc-intelligence-blog/261023?utm_source=open-weight-ai-security-news)
  - **No model named:** NEC found Cairn panels left open online, with 34 targets tied to Japanese companies, mostly online shops.
- [Wiz - ARTEX in the Wild: Storm-0940 Expands Targeting of IT and Software Vendors - October 22, 2026](https://www.wiz.io/blog/artex-in-the-wild-storm-0940-expands-targeting-of-it-and-software-vendors?utm_source=open-weight-ai-security-news)
  - **No model named:** An ARTEX user overlapping with the China-aligned group Storm-0940 went after login systems at several IT and software vendors.
- [Microsoft - AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise - October 21, 2026](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/?utm_source=open-weight-ai-security-news)
  - **No model named:** The China-linked group Storm-0940 used ARTEX to target more than 2,250 Microsoft cloud customers.
- [CrowdStrike - CrowdStrike Uncovers New Agentic AI Campaigns - October 21, 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-uncovers-new-agentic-ai-campaigns/?utm_source=open-weight-ai-security-news)
  - **Claude, DeepSeek:** Four hacking groups ran AI agent attacks from May to August.
- [Zscaler - Inside a Global AI-Assisted Hacking Campaign - October 21, 2026](https://www.zscaler.com/blogs/security-research/inside-global-ai-assisted-hacking-campaign?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, GLM-5.3, Grok 4.7:** Set up on the attacker's ARTEX server, with GLM told to review DeepSeek's work.
- [Unit 42 Palo Alto Networks - "Next Exploit Opportunities": How a Threat Actor Used AI to Help Plan and Execute Multiple Types of Cybercrime Activities - October 21, 2026](https://unit42.paloaltonetworks.com/ai-assisted-cybercrime-analysis/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4, GLM 5.2:** The attacker tested GLM, settled on DeepSeek, and took 5,200+ records from a university.
- [Straiker - Inside CARLIY0S: How CyberCartel Used Multiple AI Models to Attack 400+ Latin American Banks and Financial Institutions - October 21, 2026](https://www.straiker.ai/blog/inside-carliy0s-how-cybercartel-used-multiple-ai-models-to-attack-latin-american-banks?utm_source=open-weight-ai-security-news)
  - **Kimi, Claude, Grok:** Used with the open-source PentAGI tool against Latin American banks and payment providers.
- [Symantec - Autonomous LLMjacking: 'Skynet' Agent Hijacks Exposed AI Models to Run Attacks - October 21, 2026](https://www.security.com/threat-intelligence/ai-llmjacking-skynet?utm_source=open-weight-ai-security-news)
  - **No model named:** An attack agent finds AI models left open on the internet and uses them to scan, steal credentials and mine cryptocurrency.
- [Flare - AI Models are Fueling a New Wave of Cybercrime: A Quantitative Analysis - October 20, 2026](https://flare.io/learn/resources/blog/ai-models-cybercrime-quantitative-analysis?utm_source=open-weight-ai-security-news)
  - **Mainly GLM 5.2 and 5.3:** Sales of abliterated models are growing on Telegram and the dark web but are still small.
- [SOCRadar - INC and The Gentlemen Ransomware: Exposed AI Infrastructure - October 20, 2026](https://socradar.io/research/inc-gentlemen-ransomware-ai-infrastructure/?utm_source=open-weight-ai-security-news)
  - **Kimi K3, Claude Opus 4.6:** Ransomware operators ran break-ins with these through an open-source coding agent.
- [GMO Cybersecurity - 相次ぐ不正アクセスの攻撃元の多くがAIであることを確認 - October 19, 2026](https://gmo-cybersecurity.com/blog/20261019/?utm_source=open-weight-ai-security-news)
  - **No model named:** A Japanese report confirming that AI was behind many recent break-ins, with about 20 Japanese targets.
- [NorForge - Inside Cairn: Open Windows into massive AI-Driven Cyber Operations - October 19, 2026](https://norforge.com/blog/inside_cairn?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, judging by agent names:** Found more than 20 exposed Cairn control panels, with about 1,100 projects in the largest group.
- [Vulone - China-Linked Hackers Targeted Governments Across Asia - October 19, 2026](https://vulone.com/blog/a-china-linked-operator-used-ai-agents-to-attack-governments-across-asia?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash:** Ran Cairn agents that got into 48 of 66 targets; the target list included Taiwan's legislature and Vietnam's defense ministry.
- [Hunt.io - Inside a PaperCut Attacker's AI Toolkit: Agent Instructions, Exploit Code, a Second RCE, and Victims Across 45+ Countries - October 15, 2026](https://hunt.io/blog/papercut-attacker-ai-toolkit-exploit-code-second-rce?utm_source=open-weight-ai-security-news)
  - **DeepSeek, run through OpenAI's Codex tool:** Shows the attacker's own files and agent instructions.
- [Bitsight - The New Frontier of Malicious AI: What Underground Forums Tell Us About the Evolution of Cybercrime Tradecraft - October 15, 2026](https://www.bitsight.com/blog/evolution-of-ai-cybercrime-underground-forums?utm_source=open-weight-ai-security-news)
  - **GLM, DeepSeek, Kimi, MiniMax, Qwen:** Criminals are moving from WormGPT-style bots to these models on rented GPUs.
- [AhnLab - Analysis of the Infrastructure of ARTEX, a Chinese AI Penetration Testing Tool #4 – The Birth of Copy Cat - October 15, 2026](https://asec.ahnlab.com/en/95875/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Kimi, Claude:** Profiles for these were set up in REAPER, a copy of ARTEX found alongside Magento exploit code and a backdoor.
- [Zscaler - Threat Actor Abuses Agentic AI Pentesting Framework to Target South Korean Financial Institutions - October 14, 2026](https://www.zscaler.com/blogs/security-research/threat-actor-abuses-agentic-ai-pentesting-framework-target-south-korean?utm_source=open-weight-ai-security-news)
  - **DeepSeek v4.1-flash, GLM-5.3, Grok 4.6:** ARTEX was used to steal data on about 67,000 people.
- [AhnLab - The Threat of AI-Driven Autonomous Penetration Testing, as Examined by ARTEX - October 14, 2026](https://asec.ahnlab.com/en/95845/?utm_source=open-weight-ai-security-news)
  - **No model named:** AhnLab found attack files on servers running ARTEX, then watched the tool break into two test systems from one short request.
- [CrowdStrike - Unknown Threat Actor Uses AI-Driven ARTEX to Target South Korean Finance - October 7, 2026](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/?utm_source=open-weight-ai-security-news)
  - **DeepSeek v4.1-flash, GLM-5.3, Grok 4.6:** CrowdStrike's own report on the Korean attacks, with DeepSeek as the main model.
- [ReliaQuest - How AI Agents Turned One Exposed Endpoint into a Server Takeover - October 7, 2026](https://reliaquest.com/threat-research/threat-report/how-ai-agents-turned-one-exposed-endpoint-into-a-server-takeover/?utm_source=open-weight-ai-security-news)
  - **No model named:** A Cairn dashboard was running on the attacker's own server.
- [Anthropic - GLM-5.3 and the spread of advanced cyber capabilities - September 29, 2026](https://www.anthropic.com/research/glm-5-3-and-the-spread-of-advanced-cyber-capabilities?utm_source=open-weight-ai-security-news)
  - **GLM-5.3:** Lab test: built working exploits in 50 of 410 tries, close to Claude Mythos Preview at 56.
- [Houdin.io - Mapping 200 still undetected Chinese AI attack platforms in the wild - September 29, 2026](https://houdin.io/blog/mapping-200-undetected-chinese-ai-attack-platforms?utm_source=open-weight-ai-security-news)
  - **No model named:** Found 280 servers running the open-source attack tool CyberStrikeAI, about 200 of them missing from threat databases.
- [Cisco Talos - The Closed Quorum: Inside the first reported autonomous AI C2 implant - September 22, 2026](https://blog.talosintelligence.com/the-closed-quorum-inside-the-first-reported-autonomous-ai-c2-implant/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Qwen, Mistral, Gemini:** Malware that asks up to four AI models to vote on its next move; not confirmed in real attacks.
- [Gambit Security - Autonomous AI Agents are breaking into hundreds of Online Retailers for $25 a target in an ongoing campaign - September 22, 2026](https://gambit.security/blog-posts/autonomous-ai-agents-online-retailers-25-a-company?utm_source=open-weight-ai-security-news)
  - **GLM 5.2, DeepSeek V4 Pro, DeepSeek V4.1 Flash, Claude Opus 4.6:** Ran Strix, Cairn and Hermes in attacks that compromised at least 27 companies.
- [ThreatDown - CARBONATO: a botnet built around an AI agent - September 22, 2026](https://www.threatdown.com/blog/carbonato/?utm_source=open-weight-ai-security-news)
  - **No model named:** The botnet installs the open-source Hermes agent on hacked machines and controls it through Telegram.
- [Tracebit - Context Bombs Against Abliterated AI Models - September 21, 2026](https://tracebit.com/blog/context-bombs-against-abliterated-ai-models?utm_source=open-weight-ai-security-news)
  - **Qwen3.8-27B, plus an abliterated copy:** A test of a defense, not a real attack. The abliterated copy was worse at hacking than the normal model, and planted text telling the AI to stop worked on both.
- [SOCRadar - Discernment Deleted: Inside the Operation Server of BlackHatSect0r && DXQRTXX - September 16, 2026](https://socradar.io/blog/blackhatsect0r-dxqrtxx-operation-server/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** A French-speaking crew removed the refusals from its Hermes agent, and its server held 16,834 stolen credentials.
- [Sophos - Devil's advocate? Uncensored Luciferus AI service advertised underground - September 14, 2026](https://www.sophos.com/en-us/blog/uncensored-luciferus-ai-service-advertised-underground?utm_source=open-weight-ai-security-news)
  - **Possibly Qwen:** Sophos has low confidence that this uncensored AI service, sold to criminals, is built on it.
- [GreyNoise - Agents Gone Wild: An AI-Orchestrated Global Campaign Against PaperCut NG/MF - September 9, 2026](https://www.greynoise.io/blog/ai-orchestrated-campaign-against-papercut-ng-mf?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Hundreds of agents, run through OpenAI's Codex tool, compromised at least 440 PaperCut servers.
- [Google - GTIG AI Threat Tracker: From Prompting to Autonomy – The Evolution of Adversarial AI - September 8, 2026](https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai?utm_source=open-weight-ai-security-news)
  - **Unnamed open-weight model:** The original Google report on UNC6508 running a model inside victims' own systems.
- [Hunt.io - Chinese-Speaking Operator Uses AI Agents to Target Government and Education Systems Across Asia - September 3, 2026](https://hunt.io/blog/chinese-operator-secflow-claude-qwen-deepseek-asia?utm_source=open-weight-ai-security-news)
  - **Qwen, DeepSeek, Claude:** The attacker's SecFlow tool could switch between them, with targets in Taiwan, Indonesia, Vietnam and mainland China.
- [Cisco Talos - UAT-10147: Chinese-speaking adversary integrates agentic AI into post-compromise operations - August 20, 2026](https://blog.talosintelligence.com/uat-10147-chinese-speaking-adversary-integrates-agentic-ai-into-post-compromise-operations/?utm_source=open-weight-ai-security-news)
  - **No model named:** The group used open-source tools including PentestGPT and DeepAudit alongside AI-written attack playbooks.
- [Genians - Kimsuky Integrates AI into Attack Operations, From AI-Generated Decoy Documents to a Local LLM - August 10, 2026](https://www.genians.co.kr/en/blog/threat_intelligence/kimsuky_ai_llm?utm_source=open-weight-ai-security-news)
  - **Model not identified:** The North Korean group Kimsuky set up Ollama, GPT4All and Msty to run AI models on its own machines. Ollama can run Llama, Mistral, Gemma, Qwen and DeepSeek.
- [Unit 42 Palo Alto Networks - Chinese-Speaking Threat Actor Harnesses AI Models for Autonomous Cyberattacks - July 30, 2026](https://unit42.paloaltonetworks.com/autonomous-ai-cyber-attack-campaign/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, with Qwen, GLM, Kimi and MiniMax also set up:** An early Hermes case where the autonomous runs failed to break in.
- [F5 Labs - Chinese Open-weight AI Models: Cybersecurity Risks and Rewards - July 30, 2026](https://www.f5.com/labs/articles/chinese-open-weight-ai-models-cybersecurity-risks-and-rewards?utm_source=open-weight-ai-security-news)
  - **Kimi K3, GLM-5.2, Qwen3.5, MiMo-V2.5:** Says Chinese open-weight models appeal to attackers because they are good at finding and exploiting software flaws, can run without guardrails, and let small groups reach far more targets.
- [Hunt.io - Thailand's Ministry of Finance Targeted With Hermes AI Agent Running Unattended, Hades Implant Staged - July 23, 2026](https://hunt.io/blog/thailand-ministry-finance-targeted-with-hermes-ai-agent?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers ran the open-source agent Hermes with its approval prompts turned off against Thailand's Ministry of Finance.
- [Transmit Security - Which Open-Source AI Models Are Cybercriminals Most Likely to Use? - July 16, 2026](https://transmitsecurity.com/blog/which-open-source-ai-models-are-cybercriminals-most-likely-to-use?utm_source=open-weight-ai-security-news)
  - **Qwen3.5, Gemma 4, gpt-oss, Llama 4, DeepSeek-V4, GLM-5.2, Kimi K2.5, Mistral Large 3:** A forecast of which open models will appeal to criminals, with Qwen3.5 as the most likely general-purpose choice.
- [Hunt.io - Suspected Chinese Operators Use Claude Code and DeepSeek to Target Government and Financial Systems Across Four Countries - July 14, 2026](https://hunt.io/blog/chinese-operators-claude-deepseek-government-intrusion?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Pro, Claude:** DeepSeek did the reasoning and Claude Code carried out the steps.
- [Zenity Labs - Bring Your Own Agent: Hijacking Exposed AI Backends to Power Offensive Operations - June 30, 2026](https://labs.zenity.io/post/bring-your-own-agent-hijacking-exposed-ai-backends-to-power-offensive-operations?utm_source=open-weight-ai-security-news)
  - **Self-hosted models in general:** Attackers hijacked open Ollama and LiteLLM servers to power Strix and HexStrike.
- [Sysdig - LLMjacking evolved: Attackers are using stolen AI compute to build offensive agentic tools - June 17, 2026](https://www.sysdig.com/blog/llmjacking-evolved-attackers-are-using-stolen-ai-compute-to-build-offensive-agentic-tools?utm_source=open-weight-ai-security-news)
  - **Mistral 7B, DeepSeek-R1 8B, Qwen3.5 4B, abliterated Llama 3.3 70B:** Run on an exposed Ollama server; only test targets were seen.
- [Intezer - How attackers are gaining access to LLM inference - June 3, 2026](https://intezer.com/blog/how-attackers-access-llm-inference?utm_source=open-weight-ai-security-news)
  - **Qwen 2.5-Coder and others:** How attackers get access to AI models, including hijacked servers and free accounts.
- [KELA - Inside The Gentlemen Leak: How a New RaaS Captured 10% of 2026's Global Ransomware Victims - May 14, 2026](https://www.kelacyber.com/blog/the-gentlemen-ransomware-internal-chat-leak-analysis-2026/?utm_source=open-weight-ai-security-news)
  - **Abliterated Qwen 3.5, DeepSeek, Kimi:** A ransomware gang discussed these in leaked chats; use in attacks isn't confirmed.
- [Team Cymru - Tracking CyberStrikeAI Usage - March 2, 2026](https://www.team-cymru.com/post/tracking-cyberstrikeai-usage?utm_source=open-weight-ai-security-news)
  - **Kimi, DeepSeek (mentioned, not tied to attacks):** Found 21 servers running CyberStrikeAI. Its developer also built a tool that works with Kimi, DeepSeek and GPT.
- [Cyber and Ramen - LLMs in the Kill Chain: Inside a Custom MCP Targeting FortiGate Devices Across Continents - February 21, 2026](https://cyberandramen.net/2026/02/21/llms-in-the-kill-chain-inside-a-custom-mcp-targeting-fortigate-devices-across-continents/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Claude:** DeepSeek wrote the attack plans, and Claude was set up to run the hacking tools.
