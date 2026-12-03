# Supply Chain Security Daily Report
**Date:** 2026-12-03
**Total Reports Found:** 21

## Summary

This automated report aggregates supply chain security-related news, vulnerabilities, and research from multiple trusted sources.

## Hacker News

### 1. Show HN: OSS Lakeserve, subsecond SQL on the Iceberg tables you have

**Link:** [https://github.com/contrastdata/lakeserve](https://github.com/contrastdata/lakeserve)

**Published:** 12/3/2026

**Summary:** Hi, I'm Victor one of the co-founders of Contrast. Our team built Lakeserve and open-source analytical database for open table foramts because we kept seeing that realtime (sub-second) analytics options required moving a secondary copy of the data custom formats (Clickhouse MergeTree, StarRocks, etc...) or some sort of proprietary vendor lock-in (Lakehouse//RT, Snowflake native tables). We're super excited to open-source it today! [1] We did a lot of interesting work to get it to the performance numbers which we're super proud of. [2] Just for some highlights on TPC-DS SF-1000 (geomean, 64 vcpu), using their managed formats - 3.55x over Databricks serverless - 2.52x over Snowflake Gen2 - 1.66x over ClickHouse (oss, not cloud) (always take db benchmarks with a grain of salt so please look at our reproduction steps, also open source [3]) - It speaks Spark Connect, so you can point any Spark Connect client at it and run SQL and DataFrame queries against our Rust engine (built on a heavily modified fork of DataFusion at its core). - You can run it single node even on a laptop or scale it across a cluster. - Some optimizations we did to improve efficiency across queries: two users can ask different questions and still do a lot of the same work. If one queries this week’s orders and another queries last week’s, both may build the same hash table for the join against customers. Lakeserve can recognize a recurring join and reuse that hash table across queries. New orders can arrive and the customer build is still useful. [4] - There’s also a lot of work to save before query execution starts (really important for making subsecond on Iceberg a reality). We significantly pipeline and cache Iceberg metadata work. Lakeserve caches the decoded table metadata, manifest lists, and manifests. So even if the next agent asks a completely different question, the planner can apply its new filters to metadata already in memory instead of fetching and decoding the same manifests from S3 again [5]. - There's a lot more cool stuff too, take a look at the repo! If you want to try it, the quickstart walks through creating a local Iceberg table and querying it from PySpark [6]. [1]https://github.com/contrastdata/lakeserve  [2]https://contrastdb.com/bench [3]https://github.com/contrastdata/lakeserve-benchmarks/blob/ma... [4]https://github.com/contrastdata/lakeserve/blob/main/docs/per... [5]https://github.com/contrastdata/lakeserve/blob/main/docs/con... [6]https://github.com/contrastdata/lakeserve#run-a-local-databa... Comments URL: https://news.ycombinator.com/item?id=50751206 Points: 1 # Comments: 0

---

### 2. Open-Source Robots Reshaping the Industry

**Link:** [https://www.botsylvania.com/news/from-desktop-companions-to-humanoids-7-open-source-robots-reshaping-the-industry](https://www.botsylvania.com/news/from-desktop-companions-to-humanoids-7-open-source-robots-reshaping-the-industry)

**Published:** 12/3/2026

**Summary:** Article URL: https://www.botsylvania.com/news/from-desktop-companions-to-humanoids-7-open-source-robots-reshaping-the-industry Comments URL: https://news.ycombinator.com/item?id=50751120 Points: 1 # Comments: 0

---

### 3. Fontliberator – automatic font clean-room reimplementor

**Link:** [https://github.com/robinpie/fontliberator](https://github.com/robinpie/fontliberator)

**Published:** 12/3/2026

**Summary:** Article URL: https://github.com/robinpie/fontliberator Comments URL: https://news.ycombinator.com/item?id=50751085 Points: 1 # Comments: 0

---

## The Hacker News

### 1. 8 Malicious PyPI Packages Use Python Dependencies as Keys to Unlock Hidden Malware

**Link:** [https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html](https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html)

**Published:** 12/3/2026

**Summary:** An "active and evolving" campaign targeting the Python Package Index (PyPI) repository has been found to employ a novel technique dubbed DevGating that uses the victim's Python dependencies as a key to unlock the payload.  The campaign, according to Island, has been active since September 25, 2026, and spans four waves and eight packages, with the attacker progressively iterating its evasion

---

### 2. Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware

**Link:** [https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)

**Published:** 12/3/2026

**Summary:** Malicious MCP servers on GitHub run a stealer and a clipboard hijacker on Windows the moment an AI coding agent starts them, the application-security firm Apiiro reported last week.  The servers pose as tools for the Lighter and Aster crypto exchanges, and a user has to clone one from GitHub and point an agent such as Claude, Cursor, or Cline at it before it runs. In an isolated test, the

---

### 3. Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension

**Link:** [https://thehackernews.com/2026/12/lunex-stealer-targets-european.html](https://thehackernews.com/2026/12/lunex-stealer-targets-european.html)

**Published:** 12/3/2026

**Summary:** Cybersecurity researchers have disclosed details of a new delivery chain that has been used to deliver an information stealer and malware-as-a-service (MaaS) platform known as Lunex in attacks targeting the hospitality sector in Europe.  "Instead of a bogus MSI installer, the infostealer now arrives as a heavily obfuscated JScript file that unpacks a PowerShell stager, a small loader, a

---

### 4. Autonomous AI Hacker Targets Perplexity, Reportedly Breaches Two Other Companies

**Link:** [https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html](https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html)

**Published:** 12/3/2026

**Summary:** Artificial intelligence (AI) company Perplexity has disclosed that its infrastructure was the target of an unsuccessful attack conducted by an autonomous large language model (LLM)-driven agent in late October and early November 2026 with an aim to harvest cloud and AI-service credentials.  "In attempting to breach our systems, the malicious agent rotated through disposable accounts and proxies,

---

### 5. New TZRat Android Malware Silently Hijacks Phones and Streams Victims' Screens

**Link:** [https://thehackernews.com/2026/12/new-tzrat-android-malware-silently.html](https://thehackernews.com/2026/12/new-tzrat-android-malware-silently.html)

**Published:** 12/2/2026

**Summary:** Cybersecurity researchers have disclosed details of a new Android malware family called TZRat that's capable of taking control of infected devices and streaming the victim's screen to a remote server.  Campaigns distributing the malware have targeted Android device users in Romania and the U.A.E. toward the end of September and the beginning of October 2026, according to Slovak cybersecurity

---

## StepSecurity Blog

### 1. CVE-2026-85259: Gemini CLI Triage Flaw Lets Issue Authors Run Code in GitHub Actions

**Link:** [https://www.stepsecurity.io/blog/cve-2026-85259-gemini-cli-triage-flaw-lets-issue-authors-run-code-in-github-actions](https://www.stepsecurity.io/blog/cve-2026-85259-gemini-cli-triage-flaw-lets-issue-authors-run-code-in-github-actions)

**Published:** 12/3/2026

**Summary:** This CVSS 10.0 vulnerability affects legacy Gemini issue-triage workflows. Learn how untrusted issue content reaches a runner, why checkout credentials matter, and what to change in your repositories.

---

### 2. TrojanPony: What 500 Surviving Fake Skill Forks Show

**Link:** [https://www.stepsecurity.io/blog/trojanpony-fake-ai-agent-skill-forks-analysis](https://www.stepsecurity.io/blog/trojanpony-fake-ai-agent-skill-forks-analysis)

**Published:** 12/2/2026

**Summary:** All 500 known TrojanPony skill forks are still on GitHub. 307 of their owners were registered in 100 minutes, and their history holds 11 loader builds.

---

### 3. PolinRider Malware Force-Pushed Into AsyncAPI, CircuitVerse and Open Food Facts Pull Requests

**Link:** [https://www.stepsecurity.io/blog/polinrider-malware-open-source-pull-requests](https://www.stepsecurity.io/blog/polinrider-malware-open-source-pull-requests)

**Published:** 12/2/2026

**Summary:** PolinRider malware was force-pushed into AsyncAPI, CircuitVerse and Open Food Facts pull requests and ran in CircuitVerse's release CI. How it works, IOCs, and how to check your projects.

---

### 4. Fail2Install (CVE-2026-132165): Drupal Installer Flaw Lets Attackers Take Over Sites and Run Code

**Link:** [https://www.stepsecurity.io/blog/fail2install-cve-2026-132165](https://www.stepsecurity.io/blog/fail2install-cve-2026-132165)

**Published:** 12/2/2026

**Summary:** Drupal CVE-2026-132165 (Fail2Install) is an unauthenticated installer flaw that can reinstall a live site and run code. We reproduced the re-entry, confirmed the fix, and show how to detect and block it.

---

### 5. WFX Phantom: The GitHub Actions Secret Stealer That Deletes Its Tracks

**Link:** [https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer](https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer)

**Published:** 12/2/2026

**Summary:** A coordinated botnet of compromised GitHub accounts launched a widespread attack, opening seemingly harmless pull requests before pushing a malicious shell script directly to default branches. The script, dubbed "wfx", executed through GitHub Actions to steal secrets before the attackers quickly reverted their changes, leaving minimal traces.

---

## Endor Labs Blog

### 1. Introducing Continuous Agentic Pentesting | Endor Labs

**Link:** [https://www.endorlabs.com/learn/introducing-continuous-agentic-pentesting](https://www.endorlabs.com/learn/introducing-continuous-agentic-pentesting)

**Published:** 12/3/2026

**Summary:** Continuous Agentic Pentesting validates whether security risks found early in your SDLC can be exploited at runtime, so your team fixes proven findings first.

---

## Schneier on Security

### 1. NSA Urging Rapid Transition to Post-Quantum Cryptography

**Link:** [https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)

**Published:** 12/3/2026

**Summary:** The NSA just published a press release—”NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems”: Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use. This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information. NSS, critical infrastructure, and nearly every other facet of modern technology depend on cryptography for secure communications and trusted systems. Adversaries are already collecting encrypted information to decrypt once the capabilities become available...

---

### 2. Location Detection Using Quantum Mechanics

**Link:** [https://www.schneier.com/blog/archives/2026/12/location-detection-using-quantum-mechanics.html](https://www.schneier.com/blog/archives/2026/12/location-detection-using-quantum-mechanics.html)

**Published:** 12/2/2026

**Summary:** Totally impractical, but interesting: Here’s how that plays out for the new protocol. Imagine you get a call from someone claiming to be your bank, Shalm began, and you want to make sure that this isn’t a phishing scam. You and a trusted second party are the “verifiers,” whereas whoever made the call is the “prover.” Each verifier sends random bits to the location the prover claims they’re at, along with a photon carrying that non-duplicable quantum information. The two verifier-photons become entangled, with correlations that can “only be fully recovered when measuring both particles,” Shalm explained...

---

## Kiuwan Blog

### 1. Java code security: Vulnerabilities, scanning, and best practices

**Link:** [https://www.kiuwan.com/blog/java-code-security/](https://www.kiuwan.com/blog/java-code-security/)

**Published:** 12/3/2026

**Summary:** Java applications face two distinct sources of security risk: vulnerabilities in proprietary code and vulnerabilities in third-party dependencies. The Datadog State of DevSecOps 2026 report found known exploitable vulnerabilities in 59% of the Java services included in its analysis—the highest rate among the languages it evaluated. The report also found that Java dependencies were a […]

---

## GitHub Security Blog

### 1. How do you build securely when AI is writing more of the code?

**Link:** [https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/](https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/)

**Published:** 12/2/2026

**Summary:** AI writes more code, faster, but security still needs your judgment. See how GitHub combines static and AI-powered security analysis, right where you work. The post How do you build securely when AI is writing more of the code? appeared first on The GitHub Blog.

---

## GitGuardian Blog

### 1. Compromised Credentials: How to Find Them Across Your Developer Fleet Before Attackers Do

**Link:** [https://blog.gitguardian.com/compromised-credentials/](https://blog.gitguardian.com/compromised-credentials/)

**Published:** 12/2/2026

**Summary:** Compromised credentials usually start as exposed secrets sitting in plaintext on developer laptops. Here is how to tell exposed, leaked, and compromised apart, why each security tool sees only a slice, and how to find and rotate those credentials across your fleet.

---

## Krebs on Security

### 1. Lawmakers Probe Data Security at ID Verification Firms

**Link:** [https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/](https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/)

**Published:** 12/2/2026

**Summary:** Lawmakers in the House and Senate are investigating the data security and privacy practices of leading ID verification companies, following the recent data breach at IDScan.net that exposed digital scans of more than 153 million drivers licenses from people in the United States and Canada. Meanwhile, a study examining more than two dozen vendors in the ID verification kiosk market finds many do not publish information about their image handling and retention policies, and that these decisions are often left up to commercial customers and system integrators.

---

## Sonatype Security Research

### 1. Federal Zero Trust: Put Repositories on the Diagram

**Link:** [https://www.sonatype.com/blog/federal-zero-trust-put-repositories-on-the-diagram](https://www.sonatype.com/blog/federal-zero-trust-put-repositories-on-the-diagram)

**Published:** 12/2/2026

**Summary:** On October 8, 2026, version 0.5.144 of TensorLake's npm SDK was published with a preinstall hook that searched for GitHub tokens, HashiCorp Vault credentials, and AI-tool configuration files, according to Sonatype Research. Socket reported that it also went after npm tokens and the OpenID Connect (OIDC) token exchange that pipelines use to authenticate. Nobody had to import or run the SDK. Installing it was enough.

---

## About This Report

This report is automatically generated daily by monitoring various cybersecurity news sources, RSS feeds, and research repositories for supply chain security-related content.

**Monitored Sources:**
- Bleeping Computer Security
- The Hacker News
- Schneier on Security
- Krebs on Security
- CISA Advisories
- Endor Labs Blog
- Checkmarx Blog
- GitHub Security Blog
- Cisco Outshift
- JFrog Security Blog
- Kiuwan Blog
- CircleCI Blog
- Socket.dev RSS
- GitGuardian Blog
- StepSecurity Blog
- Hacker News
- Sonatype Security Research

**Keywords Monitored:** supply chain, dependency, package, malicious package, software supply, npm, pypi, backdoor, vulnerability

**Last Updated:** 2026-12-03T19:45:29.089Z
