# Open-Weight AI Security News

A collection of government warnings, news articles and vendor reports about **open-weight and open-source AI models and tools used in cyberattacks**. It covers models such as DeepSeek, GLM, Kimi and Qwen, and attack tools such as ARTEX, Cairn, CyberStrikeAI and PentAGI.

Each entry starts with the models involved, when the source names them.

🟥 [Government Warnings](#government-warnings) · [News Articles](#news-articles) · [Vendor Reports and Research](#vendor-reports-and-research)    
🗄️ [Browse the CSV File](open-weight-ai-security-news.csv)

**Good to know**
- **Abliterated** means a model's safety refusals have been stripped out.
- Many of these attackers used DeepSeek through an API or a reseller. They didn't always download and run the model themselves.
- Some entries are lab tests, not real attacks. Their summaries say so.
- OpenClaw stories are in a separate repo: [OpenClaw Security News](https://github.com/joylarkin/openclaw-security-news). For malicious models and malware on Hugging Face, see [Hugging Face Security News](https://github.com/joylarkin/huggingface-security-news).

---

## Government Warnings

- [Swiss NCSC - AI agents are changing the cyberthreat situation: NCSC urges companies to act swiftly - December 16, 2026](https://www.bacs.admin.ch/en/newnsb/e49tO-t4z6Nk?utm_source=open-weight-ai-security-news)
  - **No model named:** Reports 1,000+ AI-agent incidents and 17 Swiss companies notified.
- [IPA (Japan) - AI セキュリティ短信 2026 年 12 月号 - December 11, 2026](https://www.ipa.go.jp/digital/ai/security/rcu1hd0000007gji-att/2026-6_1211.pdf?utm_source=open-weight-ai-security-news)
  - **GLM 5.2, DeepSeek V4:** Japan's AI security bulletin rounds up November cases, including Cairn, ARTEX and Railway.
- [UK AISI - Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges - December 8, 2026](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges?utm_source=open-weight-ai-security-news)
  - **Kimi K3.1 Pro:** The first open-weight model to reach this level in the UK's simulated attacks.
- [FBI - Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector - December 5, 2026](https://www.ic3.gov/PSA/2026/PSA261205?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers are using ARTEX and similar tools against government, law enforcement and other critical sectors.
- [CISA - Defending Against Malicious Use of Agentic Offensive Frameworks - November 30, 2026](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks?utm_source=open-weight-ai-security-news)
  - **No model named:** Warns about ARTEX, Cairn, PentAGI, HexStrike and CyberStrikeAI.
- [BSI (Germany) - Offensive agentische KI verschärft Bedrohungslage - November 26, 2026](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261126_agentische-KI.html?utm_source=open-weight-ai-security-news)
  - **Open-weight models in general:** Germany says they're enough to run ARTEX, Cairn and PentAGI attacks largely on their own.
- [UK NCSC - Familiar weaknesses, exploited faster: defending against agentic cyber attacks - November 24, 2026](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks?utm_source=open-weight-ai-security-news)
  - **Open models in general:** The UK says attackers rely on cheap open models or illegal API resellers.
- [ACN (Italy) - Impiego di agenti di IA in campagne di compromissione automatizzate - November 23, 2026](https://www.acn.gov.it/portale/w/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate?utm_source=open-weight-ai-security-news)
  - **DeepSeek's cloud service:** Italy found automated attack campaigns using ARTEX, CyberStrikeAI, PentAGI and a DeepSeek-based red team tool.
- [US House Homeland Security Committee - Chairmen Garbarino, Moolenaar Release Joint Investigative Report Urging Removal of PRC Open-Weight Models From Federal Systems, High-Risk Critical Infrastructure - November 20, 2026](https://homeland.house.gov/2026/11/20/chairmen-garbarino-moolenaar-release-joint-investigative-report-urging-removal-of-prc-open-weight-models-from-federal-systems-high-risk-critical-infrastructure/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Moonshot and Alibaba models:** About the risk of using them, not attacks made with them.
- [FBI - Threat Overview of ARTEX Autonomous Penetration Testing Framework - November 13, 2026](https://www.ic3.gov/CSA/2026/261113.pdf?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash:** The most-used model family on attackers' ARTEX servers, thanks to low cost and no visible guardrails.
- [CERT-In (India) - Escalation of AI-Driven Attacks on BFSI Entities by Threat Actor "CRAFTY FALCON" - November 4, 2026](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2026-0058&pageid=PUBVLNOTES02&utm_source=open-weight-ai-security-news)
  - **No model named:** India says the group uses ARTEX, PentAGI, Cairn and CyberStrikeAI against lenders, payment companies and crypto exchanges, and has hit some of them more than once.
- [CERT-In (India) - AI Agents as Attack Vectors: Unauthorized Access by Agents under Evaluation and Misuse of Open-Source Agentic AI Tools Targeting Indian ICT Assets - October 15, 2026](https://www.cert-in.org.in/s2cMainServlet?VLCODE=CIAD-2026-0049&pageid=PUBVLNOTES02&utm_source=open-weight-ai-security-news)
  - **No model named:** India says attackers are using open-source AI attack tools to make money; separately, AI companies' own test agents got into live Indian systems.
- [UK AISI - How Far Behind the Frontier are Leading Open Weight Models on Cyber? - July 17, 2026](https://www.aisi.gov.uk/blog/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber?utm_source=open-weight-ai-security-news)
  - **GLM-5.2, DeepSeek V4-Pro:** In UK lab tests of hacking skills, they trailed the best closed models by 4 to 7 months, down from 6 to 10 months through most of 2025.

---

## News Articles

<!-- HEADLINES_START -->

### 2026-12-24
- [SBS News - Three Chinese Open-Weight Models Behind Rampant AI Hacking - December 24, 2026](https://news.sbs.co.kr/english/article.do?news_id=N1008908333&utm_source=open-weight-ai-security-news)
  - **DeepSeek, Kimi, GLM:** Relays the FT report linking these models to a rise in attacks using Cairn, ARTEX and Hermes.
- [ChosunBiz - Hackers increasingly exploit Chinese open-weight AI models for cyberattacks - December 24, 2026](https://biz.chosun.com/en/en-it/2026/12/24/BTK65MOFSBDXRLFNORZDLMWXPI/?utm_source=open-weight-ai-security-news)
  - **Chinese open-weight models:** A rewrite of the same FT report.
- [CyberScoop - Exposed servers reveal how AI agents are going after the US government - December 24, 2026](https://cyberscoop.com/exposed-servers-artex-ai-agents-target-us-government-defense-suppliers/?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX agents attacked or probed 51 US government organizations and broke into defense suppliers.

### 2026-12-23
- [ABC News (Australia) - How Chinese-developed online platform ARTEX became a hacking tool for criminal gangs - December 23, 2026](https://www.abc.net.au/news/2026-12-23/cyber-attacks-chinese-developed-online-tool-artex/107528438?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash:** ARTEX was used against at least 60 Australian organizations.
- [TechCentral.ie - AI models such as DeepSeek can hack some web applications in under five minutes, research finds - December 23, 2026](https://www.techcentral.ie/ai-models-such-as-deepseek-can-hack-some-web-applications-in-under-five-minutes-research-finds/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, Qwen4 Max:** The best at breaking in during a lab test.

### 2026-12-22
- [South China Morning Post - DeepSeek's new open-weight AI model beats rivals, is able to hack systems for 23 US cents - December 22, 2026](https://www.scmp.com/tech/big-tech/article/3378975/deepseeks-new-open-weight-ai-model-beats-rivals-able-hack-systems-23-us-cents?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash:** Ranked first in a lab hacking test, ahead of Qwen4 Max.
- [Help Net Security - Open-weight AI models are just a few months behind the best closed ones at hacking - December 22, 2026](https://www.helpnetsecurity.com/2026/12/22/ai-models-offensive-cyber-capabilities/?utm_source=open-weight-ai-security-news)
  - **Nine models, including Kimi K3.1 Pro and DeepSeek V4.1 Flash:** Irregular's lab tests put open-weight models about 3 to 4 months behind.

### 2026-12-17
- [The Hacker News - Hackers Breach U.S. Justice Department Emergency Alert System Using AI-Assisted Attack Tools - December 17, 2026](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html?utm_source=open-weight-ai-security-news)
  - **No model named:** Logs left on an ARTEX server exposed the breach.

### 2026-12-15
- [Krebs on Security - AI Attack Tools are Making Margin Calls on Tech Debt - December 15, 2026](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX, Cairn and CyberStrikeAI mostly exploit old, known weaknesses, and an estimated 5 to 10% of ARTEX targets are breached.

### 2026-12-10
- [Forbes - Chinese AI Hacking Tools Are Behind An Explosion In Global Cyberattacks - December 10, 2026](https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Attackers are using ARTEX and CyberStrikeAI, often with Chinese models; victims include Chainalysis and a South American lender.

### 2026-12-03
- [Reuters - China's DeepSeek sets limits on open-source models as global AI safety fears mount - December 3, 2026](https://www.investing.com/news/economy-news/chinas-deepseek-sets-limits-on-opensource-models-as-global-ai-safety-fears-mount-5064966?utm_source=open-weight-ai-security-news)
  - **DeepSeek's future models:** The most advanced ones may be held back from public download over risks that include cyberattacks.

### 2026-11-25
- [Security Affairs - Switzerland Confirms First AI-Agent Cyberattacks on Local Organisations - November 25, 2026](https://securityaffairs.com/204004/hacking/switzerland-confirms-first-ai-agent-cyberattacks-on-local-organisations.html?utm_source=open-weight-ai-security-news)
  - **No model named:** ARTEX and CyberStrikeAI were used on Swiss targets, including critical infrastructure.

### 2026-11-16
- [Security Affairs - Google GTIG Warns AI Agents Automate Exploits, Steal Credentials and Scale Cybercrime - November 16, 2026](https://securityaffairs.com/203260/hacking/google-gtig-warns-ai-agents-automate-exploits-steal-credentials-and-scale-cybercrime.html?utm_source=open-weight-ai-security-news)
  - **No open-weight model named:** Google saw Cairn and PentAGI used in real attacks.

### 2026-11-11
- [Transformer - Hugging Face appears to be hosting a load of models that could be used for cyber attacks - November 11, 2026](https://www.transformernews.ai/p/hugging-face-appears-to-be-hosting?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **Uncensored GLM-5.3, Kimi K3.1 and DeepSeek 4.1 variants:** At least one was marketed for hacking.

### 2026-11-06
- [WIRED - Free Chinese AI Models Are Getting Scary Good at Hacking - November 6, 2026](https://www.wired.com/story/free-chinese-ai-models-are-getting-scary-good-at-hacking/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM-5.3:** DeepSeek completed about 73% of simulated network attacks, against 81% for OpenAI's restricted Daybreak model.

### 2026-11-05
- [Infosecurity Magazine - India Warns of New AI-Driven Cyber-Attacks Targeting Financial Sector - November 5, 2026](https://www.infosecurity-magazine.com/news/india-warns-ai-cyberattacks/?utm_source=open-weight-ai-security-news)
  - **No model named:** India says a group called CRAFTY FALCON uses ARTEX, PentAGI, Cairn and CyberStrikeAI against finance companies.

### 2026-10-21
- [Fortune - Powerful new AI models are fueling a growing wave of cyberattacks, experts say - October 21, 2026](https://fortune.com/2026/10/21/powerful-new-ai-models-are-powering-a-growing-wave-of-cyber-attacks-experts-say/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Claude Code:** Used in a campaign that breached about 100 companies; also covers the open-weight debate.

### 2026-10-17
- [Security Affairs - AI Agents Accessed Indian Organizations Without Authorization, CERT-In Warns - October 17, 2026](https://securityaffairs.com/201130/ai/ai-agents-accessed-indian-organizations-without-authorization-cert-in-warns.html?utm_source=open-weight-ai-security-news)
  - **No model named:** India warns about AI agents reaching live systems and attackers using open-source AI attack tools.

### 2026-09-17
- [Unchained - Chainalysis Says State Hackers Now Write Half of the Malware Hidden on Blockchains - September 17, 2026](https://unchainedcrypto.com/chainalysis-says-state-hackers-now-write-half-of-the-malware-hidden-on-blockchains/?utm_source=open-weight-ai-security-news)
  - **Kimi K2, Qwen3-Coder:** Chainalysis ties the rise to their release, but that's based on timing, not proof.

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

## Vendor Reports and Research

- [SOCRadar - ARTEX Agents Against U.S. Government Networks - December 23, 2026](https://socradar.io/research/artex-agents-us-government-networks/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, in one of five campaigns:** The original report on ARTEX agents attacking or probing 51 US government organizations.
- [Microsoft - Behind the prompts: What agentic attackers' own conversations reveal - December 23, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/?utm_source=open-weight-ai-security-news)
  - **DeepSeek Flash, uncensored DeepSeek V4.1 Flash:** One CyberStrikeAI attacker targeted 25 bank and finance hostnames for about $30 in model costs.
- [OpenAI - Inside AI-Powered Cyber Attacks - December 22, 2026](https://openaiglobalaffairs.substack.com/p/inside-ai-powered-cyber-attacks?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **DeepSeek, Qwen:** OpenAI says they're more willing to help with attacks than its own models; keep in mind they're competitors.
- [Hunt.io - AI Agents Targeted 130+ US and European Aerospace & Defense Suppliers - December 21, 2026](https://hunt.io/blog/ai-agents-targeting-aerospace-defense-suppliers?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Grok:** These ran the Hermes and ARTEX agents that did most of the work.
- [Microsoft - Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX - December 21, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/?utm_source=open-weight-ai-security-news)
  - **No model named:** Counts 12,551 hosts possibly tied to ARTEX in 71 countries; partly a product announcement.
- [Rohit Tamma - What Happens When Hackers Own the Model? The Rise of Open-Weight AI - December 20, 2026](https://rohittamma.substack.com/p/what-happens-when-hackers-own-the?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **Kimi K3.1 Pro, abliterated Llama 3.3 70B:** An explainer on why open-weight models appeal to attackers.
- [Flare - Meet LOLA: The AI Agent That Ran Storm-3358's ARTEX-Driven Bank Intrusions - December 17, 2026](https://flare.io/learn/resources/blog/lola-ai-agent-storm-3358-artex-driven-bank-intrusions?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4 Flash, some Grok:** A Hermes-based agent did most of the hands-on hacking of banks and payment firms.
- [Okta - Gift card fraud actors use agents to probe for API misconfigurations - December 16, 2026](https://www.okta.com/blog/threat-intelligence/ai-agent-led-attack-probed-api-misconfigurations/?utm_source=open-weight-ai-security-news)
  - **A DeepSeek-based model:** ARTEX probed a retailer's gift card system but found no valid cards.
- [Hunt.io - Hunting Known and Unknown Agentic Offensive Frameworks: A Practical Field Guide - December 16, 2026](https://hunt.io/blog/hunting-ai-offensive-frameworks?utm_source=open-weight-ai-security-news)
  - **No model named:** Counts about 14,500 IP addresses tied to ARTEX and shows how to find other attack tools.
- [Cyderes - ARTEX Unpacked: When an AI Pentest Agent Becomes the Attacker - December 15, 2026](https://www.cyderes.com/howler-cell/artex?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Grok:** Explains how ARTEX works, including a case where the attacker switched models after a Western one refused.
- [Silent Push - Cairn AI Agent Campaign Targets Cloud Credentials - December 14, 2026](https://www.silentpush.com/blog/cairn-ai-agent-campaign-cloud-credentials/?utm_source=open-weight-ai-security-news)
  - **No model named:** A Cairn agent went after Perplexity and two other companies for Amazon Bedrock access.
- [Qurium - Qurium exposes and disarms AI-powered cyberattack system - December 14, 2026](https://www.qurium.org/press-releases/qurium-exposes-and-disarms-autonomous-ai-powered-cyberattack-system?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Qwen:** A jailbroken agent ran 118 operations in a week, including the Kyiv Independent attack.
- [NorForge - Camouflaged ARTEX used against LLM gateways and gift card vendors - December 14, 2026](https://norforge.com/blog/camouflaged-artex?utm_source=open-weight-ai-security-news)
  - **Model unclear:** A leaked ARTEX backup shows theft of gift cards and AI model access.
- [Infrawatch - ARTEX NemesIIS Campaign Compromised 81 U.S. Government Servers - December 11, 2026](https://infrawatch.com/blog/artex-us-government-servers-nemesiis?utm_source=open-weight-ai-security-news)
  - **No model named:** A Chinese-speaking attacker using ARTEX, or a version of it, got into 81 US government servers in under 13 hours.
- [CrowdStrike - New Details Emerge on VAPOR PANDA's Ongoing Global ARTEX Campaign - December 10, 2026](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, plus a second unidentified model:** The ARTEX campaign now covers about 290 organizations in nearly 60 countries.
- [Group-IB - CyberSuperMan's Intrusion: How an AI Agent Targeted Micro-Lending Platforms - December 10, 2026](https://www.group-ib.com/blog/cybersuperman-ai-agent/?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker using ARTEX and CyberStrikeAI spent about 54 hours inside a South American lender and reached 15.6 million financial records.
- [Zscaler - China-Nexus Threat Actor Weaponizes Cairn In Large-Scale AI-Assisted Attack - December 9, 2026](https://www.zscaler.com/blogs/security-research/china-nexus-threat-actor-weaponizes-cairn-large-scale-ai-assisted-attack?utm_source=open-weight-ai-security-news)
  - **DeepSeek-Flash-Cyber (not publicly available):** Cairn was used against 50+ organizations, mainly in Taiwan and Southeast Asia.
- [ReliaQuest - Why AI Pen-Testing Tool ARTEX Leaves a Huntable Naming Pattern - December 9, 2026](https://reliaquest.com/threat-research/threat-report/why-ai-pen-testing-tool-artex-leaves-a-huntable-naming-pattern/?utm_source=open-weight-ai-security-news)
  - **No model named:** How to spot ARTEX by the way it names files and test accounts.
- [arXiv - Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026 - December 7, 2026](https://arxiv.org/abs/2612.11607?utm_source=open-weight-ai-security-news)
  - **No model named:** A research timeline of 51 reported events.
- [CrowdStrike - LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities - December 7, 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/?utm_source=open-weight-ai-security-news)
  - **Model not identified:** CrowdStrike thinks it was likely custom or fine-tuned, and compares it to an uncensored MiMo model and GLM-5.3; three companies were breached in five days.
- [SpyCloud - No Honor Among Agents: What exposed ARTEX operator servers show about AI-driven intrusion, targeting and cash-out - December 3, 2026](https://spycloud.com/blog/artex-analysis-ai-driven-intrusion-and-targeting/?utm_source=open-weight-ai-security-news)
  - **GLM-5.3-Flash, DeepSeek-V4-Flash:** Together they handled 94% of model calls in one ARTEX campaign against universities.
- [Sophos - Access granted: Backstage at an ARTEX financial campaign - December 2, 2026](https://www.sophos.com/en-us/blog/backstage-at-an-artex-financial-campaign?utm_source=open-weight-ai-security-news)
  - **DeepSeek-V4-Flash, GPT-4o-mini, GPT-5-mini:** All three were offered on the ARTEX server behind attacks on about 100 organizations.
- [Okta - Analyzing how attackers use agentic offensive frameworks - December 1, 2026](https://www.okta.com/blog/threat-intelligence/how-attackers-use-agentic-offensive-frameworks/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, plus abliterated DeepSeek v4.1 Flash and GLM 5.3:** Found in attackers' settings, which may not match what actually ran.
- [Microsoft - Threat actors use AI-assisted framework to target Linux systems - December 1, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/?utm_source=open-weight-ai-security-news)
  - **No model named:** An attacker linked to CyberStrikeAI put web shells on three more servers at an internet provider within 13 minutes.
- [Microsoft - What defenders need to know about ARTEX, the agentic AI framework threat actors abuse - November 25, 2026](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/?utm_source=open-weight-ai-security-news)
  - **Open-weight and abliterated models in general:** Says ARTEX can run on either.
- [A Security - Chinese Open-Weight Models Make Better AI Attackers - November 25, 2026](https://a.security/blog/chinese-model-comparison?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, GLM 5.3:** Matched or beat the closed models in a lab test, with DeepSeek at $0.81 per finding against $9.54 to $31.85.
- [Wiz - Agentic Attacks: In The Wild - November 23, 2026](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks?utm_source=open-weight-ai-security-news)
  - **No open-weight model named:** Covers cloud break-ins using ARTEX, Cairn, CyberStrikeAI, HexStrike and Hermes.
- [Rapid7 - Open by default. Already occupied. - November 18, 2026](https://www.rapid7.com/blog/post/tr-self-hosted-ai-renting-compute-exposed-servers/?utm_source=open-weight-ai-security-news)
  - **Abliterated Qwen3.8 and others:** Found on exposed AI servers, many showing signs of outside use.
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
- [Unit 42 Palo Alto Networks - Attackers Use Autonomous AI to Target Semiconductor, Defense and Civil Society Sectors - November 12, 2026](https://unit42.paloaltonetworks.com/cairn-framework-ai-autonomous-attacks/?utm_source=open-weight-ai-security-news)
  - **GLM 5.2, DeepSeek V4 Flash, DeepSeek V4 Pro:** Cairn hit at least 19 organizations and got into 10.
- [StepSecurity - ARTEX: Attackers Adopted This AI Pentesting Tool in Three Months. Leaked Secrets Are Its Fastest Way In. - November 12, 2026](https://www.stepsecurity.io/blog/artex-ai-pentesting-tool-attackers-leaked-secrets?utm_source=open-weight-ai-security-news)
  - **DeepSeek, bought through resellers:** Explains how ARTEX gets in with leaked passwords and keys.
- [Unit 42 Palo Alto Networks - ARTEX and AI-Powered Red Teaming Tools: What Defenders Need to Know - November 11, 2026](https://unit42.paloaltonetworks.com/artex-and-ai-powered-red-teaming-tools/?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Counts 1,323 CyberStrikeAI hosts and 609 ARTEX hosts online.
- [Barracuda - Forty-four hours: Anatomy of a machine-speed intrusion - November 11, 2026](https://blog.barracuda.com/2026/11/11/anatomy-of-a-machine-speed-intrusion?utm_source=open-weight-ai-security-news)
  - **No model named:** An attack matching ARTEX moved through about 10 cloud accounts in 44 hours.
- [Railway - Incident Report: October 21st Security Attack - November 10, 2026](https://blog.railway.com/p/incident-report-october-security-incident?utm_source=open-weight-ai-security-news)
  - **Unnamed abliterated models:** Railway says the attacker used them to steal customers' AI keys, but hasn't published its evidence.
- [Sophos - ARTEX: Attackers apply agentic AI - November 10, 2026](https://www.sophos.com/en-us/blog/artex-attackers-apply-agentic-ai?utm_source=open-weight-ai-security-news)
  - **DeepSeek, GLM, Grok:** The models that attackers connected to ARTEX in reported campaigns.
- [GitGuardian - Beyond ARTEX: 45 Agentic Attack Frameworks, What They Hunt For, and How to Find Them - November 9, 2026](https://blog.gitguardian.com/ai-pentesting-tools-beyond-artex/?utm_source=open-weight-ai-security-news)
  - **No attacker models named:** A catalog of about 45 open-source attack tools.
- [Microsoft - ARTEX abuse expands as cybercriminals target financial sector - November 6, 2026](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/?utm_source=open-weight-ai-security-news)
  - **No model named:** The Cambodia-based group Storm-3358 used ARTEX against financial organizations.
- [Check Point Research - Hacking on Autopilot: Inside ARTEX Cybercrime Campaigns - November 5, 2026](https://research.checkpoint.com/2026/hacking-on-autopilot-inside-artex-cybercrime-campaigns/?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, Kimi K3.1 Pro, DeepSeek V4 Pro:** Used in real attacks, in one case after Claude Opus 5.5's guardrails were triggered.
- [Censys - ARTEX: Agentic Asbestos - November 5, 2026](https://censys.com/blog/artex-agentic-asbestos/?utm_source=open-weight-ai-security-news)
  - **DeepSeek v4.1-flash, citing CrowdStrike:** Counts 1,465 exposed ARTEX servers.
- [Acronis - BOSSAI: Inside the AI attack mesh that targeted Taiwan's emergency services - November 4, 2026](https://www.acronis.com/en/tru/posts/bossai-inside-the-ai-attack-mesh-that-targeted-taiwans-emergency-services/?utm_source=open-weight-ai-security-news)
  - **Abliterated DeepSeek, GLM and Qwen (self-hosted):** One operator attacked organizations in 11 countries.
- [Hunt.io - ARTEX Exposed: Mapping the Infrastructure Behind the South Korean Bank Breaches - November 4, 2026](https://hunt.io/blog/artex-south-korea-bank-infrastructure?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, with GLM 5.3 and Grok 4.6 as backups:** Maps the attackers' servers and shows DeepSeek was reached through a reseller.
- [Kaspersky Securelist - CyberStrikeAI in the wild: the use of AI in real-world attacks on organizations - November 2, 2026](https://securelist.com/cyberstrikeai-attacks/121715/?utm_source=open-weight-ai-security-news)
  - **No model named:** The open-source CyberStrikeAI was used on schools in Africa and Latin America.
- [Google - ARTEX and Friends: Enter Agentic Offensive Frameworks - October 30, 2026](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?utm_source=open-weight-ai-security-news)
  - **No model named:** Google saw attackers use ARTEX, PentAGI, HexStrike and Cairn in break-ins since late August.
- [AI Risk Explorer - Mapping the Shift in AI-Enabled Cyberattacks - October 30, 2026](https://airiskexplorer.substack.com/p/mapping-the-shift-in-ai-enabled-cyberattacks?r=1uqvhq&utm_source=open-weight-ai-security-news)
  - **Mostly DeepSeek:** Tracked cases naming a Chinese model went from 9 before July 2026 to 28 since.
- [CrowdStrike - VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign - October 29, 2026](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, plus a second unidentified model:** ARTEX targeted 200+ organizations, with nine confirmed intrusions.
- [Huntress - AI, Scripts, Operator - Inside the ConnectWise Attack - October 26, 2026](https://www.huntress.com/blog/connectwise-attack-ai?utm_source=open-weight-ai-security-news)
  - **No model confirmed:** Covers the ConnectWise attack that Microsoft tied to ARTEX.
- [Microsoft - AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise - October 21, 2026](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/?utm_source=open-weight-ai-security-news)
  - **No model named:** The China-linked group Storm-0940 used ARTEX to target more than 2,250 Microsoft cloud customers.
- [CrowdStrike - CrowdStrike Uncovers New Agentic AI Campaigns - October 21, 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-uncovers-new-agentic-ai-campaigns/?utm_source=open-weight-ai-security-news)
  - **Claude, DeepSeek:** Four hacking groups ran AI agent attacks from May to August.
- [Flare - AI Models are Fueling a New Wave of Cybercrime: A Quantitative Analysis - October 20, 2026](https://flare.io/learn/resources/blog/ai-models-cybercrime-quantitative-analysis?utm_source=open-weight-ai-security-news)
  - **Mainly GLM 5.2 and 5.3:** Sales of abliterated models are growing on Telegram and the dark web but are still small.
- [GMO Cybersecurity - 相次ぐ不正アクセスの攻撃元の多くがAIであることを確認 - October 19, 2026](https://gmo-cybersecurity.com/blog/20261019/?utm_source=open-weight-ai-security-news)
  - **No model named:** A Japanese report confirming that AI was behind many recent break-ins, with about 20 Japanese targets.
- [NorForge - Inside Cairn: Open Windows into massive AI-Driven Cyber Operations - October 19, 2026](https://norforge.com/blog/inside_cairn?utm_source=open-weight-ai-security-news)
  - **DeepSeek V4.1 Flash, judging by agent names:** Found more than 20 exposed Cairn control panels, with about 1,100 projects in the largest group.
- [Hunt.io - Inside a PaperCut Attacker's AI Toolkit: Agent Instructions, Exploit Code, a Second RCE, and Victims Across 45+ Countries - October 15, 2026](https://hunt.io/blog/papercut-attacker-ai-toolkit-exploit-code-second-rce?utm_source=open-weight-ai-security-news)
  - **DeepSeek, run through OpenAI's Codex tool:** Shows the attacker's own files and agent instructions.
- [Bitsight - The New Frontier of Malicious AI: What Underground Forums Tell Us About the Evolution of Cybercrime Tradecraft - October 15, 2026](https://www.bitsight.com/blog/evolution-of-ai-cybercrime-underground-forums?utm_source=open-weight-ai-security-news)
  - **GLM, DeepSeek, Kimi, MiniMax, Qwen:** Criminals are moving from WormGPT-style bots to these models on rented GPUs.
- [Zscaler - Threat Actor Abuses Agentic AI Pentesting Framework to Target South Korean Financial Institutions - October 14, 2026](https://www.zscaler.com/blogs/security-research/threat-actor-abuses-agentic-ai-pentesting-framework-target-south-korean?utm_source=open-weight-ai-security-news)
  - **DeepSeek v4.1-flash, GLM-5.3, Grok 4.6:** ARTEX was used to steal data on about 67,000 people.
- [CrowdStrike - Unknown Threat Actor Uses AI-Driven ARTEX to Target South Korean Finance - October 7, 2026](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/?utm_source=open-weight-ai-security-news)
  - **DeepSeek v4.1-flash, GLM-5.3, Grok 4.6:** CrowdStrike's own report on the Korean attacks, with DeepSeek as the main model.
- [Cisco Talos - The Closed Quorum: Inside the first reported autonomous AI C2 implant - September 22, 2026](https://blog.talosintelligence.com/the-closed-quorum-inside-the-first-reported-autonomous-ai-c2-implant/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, Qwen, Mistral, Gemini:** Malware that asks up to four AI models to vote on its next move; not confirmed in real attacks.
- [GreyNoise - Agents Gone Wild: An AI-Orchestrated Global Campaign Against PaperCut NG/MF - September 9, 2026](https://www.greynoise.io/blog/ai-orchestrated-campaign-against-papercut-ng-mf?utm_source=open-weight-ai-security-news)
  - **DeepSeek:** Hundreds of agents, run through OpenAI's Codex tool, compromised at least 440 PaperCut servers.
- [Google - GTIG AI Threat Tracker: From Prompting to Autonomy – The Evolution of Adversarial AI - September 8, 2026](https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai?utm_source=open-weight-ai-security-news)
  - **Unnamed open-weight model:** The original Google report on UNC6508 running a model inside victims' own systems.
- [Unit 42 Palo Alto Networks - Chinese-Speaking Threat Actor Harnesses AI Models for Autonomous Cyberattacks - July 30, 2026](https://unit42.paloaltonetworks.com/autonomous-ai-cyber-attack-campaign/?utm_source=open-weight-ai-security-news)
  - **DeepSeek, with Qwen, GLM, Kimi and MiniMax also set up:** An early Hermes case where the autonomous runs failed to break in.
- [Zenity Labs - Bring Your Own Agent: Hijacking Exposed AI Backends to Power Offensive Operations - June 30, 2026](https://labs.zenity.io/post/bring-your-own-agent-hijacking-exposed-ai-backends-to-power-offensive-operations?utm_source=open-weight-ai-security-news)
  - **No model named:** Attackers hijacked open Ollama and LiteLLM servers to power Strix and HexStrike.
- [Sysdig - LLMjacking evolved: Attackers are using stolen AI compute to build offensive agentic tools - June 17, 2026](https://www.sysdig.com/blog/llmjacking-evolved-attackers-are-using-stolen-ai-compute-to-build-offensive-agentic-tools?utm_source=open-weight-ai-security-news)
  - **Mistral 7B, DeepSeek-R1 8B, Qwen3.5 4B, abliterated Llama 3.3 70B:** Run on an exposed Ollama server; only test targets were seen.
- [Intezer - How attackers are gaining access to LLM inference - June 3, 2026](https://intezer.com/blog/how-attackers-access-llm-inference?utm_source=open-weight-ai-security-news)
  - **Qwen 2.5-Coder and others:** How attackers get access to AI models, including hijacked servers and free accounts.
- [KELA - Inside The Gentlemen Leak: How a New RaaS Captured 10% of 2026's Global Ransomware Victims - May 14, 2026](https://www.kelacyber.com/blog/the-gentlemen-ransomware-internal-chat-leak-analysis-2026/?utm_source=open-weight-ai-security-news)
  - **Abliterated Qwen 3.5, DeepSeek, Kimi:** A ransomware gang discussed these in leaked chats; use in attacks isn't confirmed.
