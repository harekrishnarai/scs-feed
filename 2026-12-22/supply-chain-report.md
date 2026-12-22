# Supply Chain Security Daily Report
**Date:** 2026-12-22
**Total Reports Found:** 15

## Summary

This automated report aggregates supply chain security-related news, vulnerabilities, and research from multiple trusted sources.

## Sonatype Security Research

### 1. 2026: A Year of Progress, and a Lot of Waste Still to Find

**Link:** [https://www.sonatype.com/blog/2026-a-year-of-progress-and-a-lot-of-waste-still-to-find](https://www.sonatype.com/blog/2026-a-year-of-progress-and-a-lot-of-waste-still-to-find)

**Published:** 12/22/2026

**Summary:** As 2026 comes to a close, Maven Central's sustainability work has reached an important point.

---

### 2. LiteLLM Proxy Vulnerabilities Put AI Credentials at Risk

**Link:** [https://www.sonatype.com/blog/litellm-proxy-vulnerabilities-put-ai-credentials-at-risk](https://www.sonatype.com/blog/litellm-proxy-vulnerabilities-put-ai-credentials-at-risk)

**Published:** 12/21/2026

**Summary:** TL;DR        BerriAI published five security advisories for LiteLLM's proxy. They describe four distinct issues, including a Critical-severity flaw that could let a caller with a valid virtual key expose provider credentials and other proxy secrets.       Upgrade to the patched release for your LiteLLM version branch: 1.108.33, 1.112.9, 1.113.7, or 1.114.1. Inventory deployments, review relevant configurations, and investigate possible exposure. Rotate credentials if compromise is suspected.       The December 2026 advisories reflect a broader trend of LiteLLM security disclosures this year, spanning both malicious PyPI releases and vulnerabilities in the proxy.      On December 18, 2026, BerriAI published five security advisories affecting the LiteLLM proxy. Two are rated critical, including a critical 9.9-rated flaw that could expose credentials stored by the proxy. The issues affect different request-handling and proxy features, so the impact depends in part on how LiteLLM is deployed and configured.   LiteLLM acts as a gateway between applications and model providers. It can hold provider API keys, a master key, database credentials, and cloud credentials in its environment. That position makes the proxy an important system to identify and secure when assessing exposure.   These findings are vulnerabilities in the proxy, not another known malicious LiteLLM package release. Earlier this year, we analyzed malicious LiteLLM PyPI versions that delivered a credential stealer and additional payloads. That incident involved compromised package releases, while these December advisories concern flaws in the proxy itself.   A Request-Parsing Flaw Could Expose Credentials   The most severe issue involves a mismatch in how the proxy reads request bodies. LiteLLM checked a request body during authentication, then read it again in the route handler. For a form Content-Type written with mixed case, the authentication check could see an empty body while the handler later read the body as JSON. As a result, request-body restrictions could be applied to different content than the handler ultimately used.   A caller with any valid virtual key, even one restricted to a single model, could use this flaw to redirect a provider request and expose the provider API key. The advisory also says the caller could read environment variables such as the LiteLLM master key, database URL, and cloud credentials. With the master key, the caller could gain full administrative access to the proxy.   Other LiteLLM Proxy Flaws Affect Admin Access, Spend, and MCP   Another issue starts with request fields written to spend logs without adequate type checking. A crafted value could change a database query and allow a caller with a valid key to create a proxy_admin account. That administrator could then configure a custom-code guardrail that escapes its sandbox and runs code as the proxy process. The impact can include access to secrets in the process environment, but the advisory says the code execution remains inside the LiteLLM container.   One of the critical advisories describes an unauthenticated route to that same spend-log issue. It is an additional path to the escalation, not a separate underlying vulnerability. LiteLLM closed that unauthenticated path earlier in some release branches, but those earlier fixes do not address all of the December advisories.   The remaining advisories cover forged spend records and MCP OAuth requests. In the first, an unauthenticated caller could add arbitrary spend to the proxy's records. Where a proxy-wide budget is configured, that false spend could exhaust the budget and block model requests until the record is corrected or the budget resets.   The MCP issue affects proxies with an OAuth MCP server that relies on discovery. An attacker who controls or compromises that server could cause LiteLLM to send requests to internal or cloud metadata addresses and return the response. Proxies without that MCP configuration are not affected.   Upgrade LiteLLM and Review Exposed Deployments   The advisories list these patched releases:                       LiteLLM Branch      Patched Release                  1.108x      1.108.33                  1.112x      1.112.9                  1.113x      1.113.7                  1.114x      1.114.1                  LiteLLM 1.114.0 is affected, and 1.114.1 is the fixed release on that branch. Versions 1.108.21 and 1.111.1 closed the unauthenticated path to the spend-log issue, but they do not fix the full set of December vulnerabilities. The advisories use GitHub Security Advisory identifiers, and no CVE identifiers were assigned when the advisories were published.   Organizations should:        Inventory LiteLLM deployments. Identify versions, owners, and deployment locations, including containers and services managed by another provider.       Upgrade and verify. Apply the patched version for each branch and confirm that the running proxy uses it.       Review configuration. Check database and logging settings, custom-code guardrails, virtual-key access, and whether MCP OAuth discovery is enabled.       Investigate possible exposure. Review available edge, proxy, and audit logs for unexpected destinations, requests, or administrator changes.       Rotate credentials if compromise is suspected. Assess the master key, provider API keys, database credentials, cloud credentials, and other secrets available to the proxy process.      If an immediate upgrade is not possible, LiteLLM lists temporary workarounds for specific issues. These include rejecting form requests with a Content-Type media type that is not lowercase, disabling relevant spend and error logging while avoiding custom-code guardrails, and explicitly setting OAuth endpoints for MCP servers rather than relying on discovery. These controls have operational costs and do not replace upgrading. Follow the guidance for the specific advisory and configuration in use.   Confirm the Proxy Is Patched and Credentials Are Protected   The December 2026 disclosures describe several ways a vulnerable LiteLLM proxy could expose secrets, elevate privileges, alter spend records, or reach internal services. Organizations should identify the versions and configurations they run, apply the appropriate fixes, and verify the result.   The advisories did not report confirmed exploitation in the wild at publication, though a proof of concept for the critical request-parsing issue was published. Prompt patching and a review of prior exposure are appropriate without treating exploitation as established.   For current update and mitigation guidance, see our Sonatype Guide LiteLLM vulnerability page and our Security Event.

---

## GitGuardian Blog

### 1. How to Vibe Code Securely: A Practical Guide to Vibe Coding Security

**Link:** [https://blog.gitguardian.com/vibe-coding-security/](https://blog.gitguardian.com/vibe-coding-security/)

**Published:** 12/22/2026

**Summary:** A leaked key can't be reverted like a commit. Here is how to vibe code securely, with three layers of controls that keep secrets out of agent sessions.

---

### 2. Coding Agent Security for Developers: Secure the Environment Around the Agent

**Link:** [https://blog.gitguardian.com/coding-agent-security-developers/](https://blog.gitguardian.com/coding-agent-security-developers/)

**Published:** 12/21/2026

**Summary:** AI coding agents do more than write code. Depending on their permissions, they can read local files, run commands, call tools, and use credentials already present in a developer’s environment.

---

## The Hacker News

### 1. Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials

**Link:** [https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)

**Published:** 12/22/2026

**Summary:** Cybersecurity researchers have disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database.   According to reports from Aikido, Endor Labs, JFrog, SafeDep, Socket, and StepSecurity, version 3.0.6 of the PyPI package has been found to ship with a buggy credential stealer through the project's own release pipeline.  The

---

### 2. Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks

**Link:** [https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)

**Published:** 12/22/2026

**Summary:** Apple on Monday released a new version of iOS and iPadOS to address a security flaw that it said may have been exploited in sophisticated attacks.  The vulnerability, tracked as CVE-2026-145459 (CVSS score: 7.0), impacts MobileBackup and could allow arbitrary code execution when processing a maliciously crafted SQLite database.  The iPhone maker said the issue was addressed by restricting

---

### 3. Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks

**Link:** [https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html](https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html)

**Published:** 12/21/2026

**Summary:** A threat actor known for primarily attacking Asian countries and Russia has been observed targeting Belarus, suggesting a possible expansion of the group's victimology footprint.  The activity, observed by Russian security vendor Kaspersky in October 2026, involves the deployment of ValleyRAT (aka Winos 4.0), a remote access trojan (RAT) with broader information gathering capabilities. The

---

### 4. ⚡ Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode Guessing and More

**Link:** [https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html](https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html)

**Published:** 12/21/2026

**Summary:** Somewhere in an old database, a security bug survived for 24 years. That's a long time for something nobody wants to find. And now that it's public, people are already poking at it.  The newer stuff isn't much more reassuring. A job interview can end in a company breach. An official software download can come with malware. Even a simple friend request can put a phone at risk without the owner

---

### 5. Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer

**Link:** [https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)

**Published:** 12/21/2026

**Summary:** Thousands of fake skills for AI coding agents have flooded skills.sh, a skill directory credited to Vercel, software supply chain security company JFrog said today.  The campaign is built to install an information stealer on Windows machines, and it pushed the site's rankings up based on install counts that the researchers say look artificial.  A coding agent that installs one of the skills is

---

## Kiuwan Blog

### 1. Kiuwan vs SonarQube: Compared for SAST, SCA, and Compliance

**Link:** [https://www.kiuwan.com/blog/kiuwan-vs-sonarqube/](https://www.kiuwan.com/blog/kiuwan-vs-sonarqube/)

**Published:** 12/22/2026

**Summary:** Kiuwan and SonarQube are both SAST (static application security testing) tools, meaning both scan source code for security flaws without running the application. Kiuwan offers SAST, software composition analysis (SCA), software bill of materials (SBOM) generation, and compliance reporting on a single platform, with features varying by plan. An SBOM is a structured inventory of […]

---

## Endor Labs Blog

### 1. pymilvus 3.0.6: credential stealer on PyPI via merge bot | Endor Labs

**Link:** [https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow](https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow)

**Published:** 12/22/2026

**Summary:** pymilvus 3.0.6 put an import-time credential stealer on PyPI via the project's own merge bot. A bug stopped the send. IOCs, detection and fixes.

---

## StepSecurity Blog

### 1. pymilvus Compromised on PyPI: Version 3.0.6 Ships a Credential Stealer Through the Project's Own Release Pipeline

**Link:** [https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer](https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer)

**Published:** 12/22/2026

**Summary:** pymilvus 3.0.6 on PyPI carried a credential stealer that runs on import. Two bugs stop it from sending data. Analysis, IOCs, and how to respond.

---

## Krebs on Security

### 1. Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge

**Link:** [https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge/](https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge/)

**Published:** 12/21/2026

**Summary:** The Department of Justice (DOJ) today unsealed an indictment against two French nationals wanted for alleged involvement with ShinyHunters, a prolific data theft and cyber extortion group. Meanwhile, the alleged leader of the cybercrime gang faced murder-for-hire charges in a Netherlands court today, where he was accused of plotting to kill one of the French suspects and a security researcher at Google.

---

## GitHub Security Blog

### 1. Highlights from Git 2.98

**Link:** [https://blog.github.com/open-source/git/highlights-from-git-2-98/](https://blog.github.com/open-source/git/highlights-from-git-2-98/)

**Published:** 12/21/2026

**Summary:** Git 2.98 speeds up pushes into large repositories and improves performance for repositories sharing objects through alternates, while the project prepares for Git 3.0. The post Highlights from Git 2.98 appeared first on The GitHub Blog.

---

## Bleeping Computer Security

### 1. Coinbase discloses vendor data breach exposing KYC verification info

**Link:** [https://www.bleepingcomputer.com/news/security/coinbase-discloses-vendor-data-breach-exposing-kyc-verification-info/](https://www.bleepingcomputer.com/news/security/coinbase-discloses-vendor-data-breach-exposing-kyc-verification-info/)

**Published:** 12/21/2026

**Summary:** Coinbase, one of the world's largest cryptocurrency exchanges, says that attackers who hacked identity verification service provider AU10TIX stole some of its customers' KYC (Know Your Customer) verification information. [...]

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

**Last Updated:** 2026-12-22T23:24:35.954Z
