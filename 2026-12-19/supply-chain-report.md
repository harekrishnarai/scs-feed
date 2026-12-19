# Supply Chain Security Daily Report
**Date:** 2026-12-19
**Total Reports Found:** 10

## Summary

This automated report aggregates supply chain security-related news, vulnerabilities, and research from multiple trusted sources.

## Hacker News

### 1. Show HN: Addrbench, a Geocoder Benchmark

**Link:** [https://github.com/andyfowler/addrbench](https://github.com/andyfowler/addrbench)

**Published:** 12/19/2026

**Summary:** There is a wave of new geocoders being published (probably a good thing). Most seem to focus on speed or RAM (understandable, given how Nominatim and Pelias perform). But I haven't seen any real claims on quality. I've seen a few tests with OpenStreetMap addresses as a test corpus, but since most geocoders are built on OSM data, it's a nonsense test. https://github.com/andyfowler/addrbench uses 7 open data sources for testing a geocoder, local or remte. It's focused on sources where a real human typed an address (i.e. OpenAlex scholarly articles, or applications for trademarks at USPTO or amateur radio licenses at FCC). This also tests a geocoder's address parser, which is a common weakness. It's a global address set, but a bit overweight US. I've published an initial batch of benchmarks at https://andyfowler.github.io/addrbench-results/results/five-... on Nominatim, Pelias, Photon, Tachyon, and OpenGeocoding. Anybody can submit and add to it with their own findings (other geocoders, etc) Comments URL: https://news.ycombinator.com/item?id=50970307 Points: 1 # Comments: 0

---

### 2. Rolex SA confirms data breach including personal information

**Link:** [https://www.letemps.ch/en/cyber/cybersecurity/rolex-the-latest-victim-of-an-unprecedented-wave-of-data-theft-sweeping-switzerland](https://www.letemps.ch/en/cyber/cybersecurity/rolex-the-latest-victim-of-an-unprecedented-wave-of-data-theft-sweeping-switzerland)

**Published:** 12/19/2026

**Summary:** Article URL: https://www.letemps.ch/en/cyber/cybersecurity/rolex-the-latest-victim-of-an-unprecedented-wave-of-data-theft-sweeping-switzerland Comments URL: https://news.ycombinator.com/item?id=50970060 Points: 2 # Comments: 1

---

## Bleeping Computer Security

### 1. Fake fixes in OpenAI Codex, Claude Code GitHub Issues push malware

**Link:** [https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/](https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/)

**Published:** 12/19/2026

**Summary:** Threat actors are replying to GitHub bug reports with tailored fake fixes that trick users into running a PowerShell command that installs malware. The comments have appeared on issues in OpenAI's Codex and Anthropic's Claude Code repositories, among dozens of other projects. [...]

---

## Schneier on Security

### 1. Friday Squid Blogging: Two Hours of Squid

**Link:** [https://www.schneier.com/blog/archives/2026/12/friday-squid-blogging-two-hours-of-squid.html](https://www.schneier.com/blog/archives/2026/12/friday-squid-blogging-two-hours-of-squid.html)

**Published:** 12/18/2026

**Summary:** The Monterey Bay Aquarium has a two-hour video from their squid tank. Perfect background video for whatever you’re doing. One comment: “42:59 Slight traffic accident results in ink explosion and zoomies.” As usual, you can also use this squid post to talk about the security stories in the news that I haven’t covered. Blog moderation policy.

---

## The Hacker News

### 1. New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks

**Link:** [https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html)

**Published:** 12/18/2026

**Summary:** ClickFix social engineering lures served on compromised WordPress sites and delivered via the KongTuke traffic distribution system (TDS) are being used to deploy a new Rust-based backdoor called SUOMIRAT.  "SUOMIRAT is delivered as a malicious loader DLL that decrypts, decompresses, and manually maps an embedded Rust agent into memory," Elastic Security Labs researchers Daniel Stepanic and Jia

---

### 2. Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors

**Link:** [https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html](https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html)

**Published:** 12/18/2026

**Summary:** A suspected Iranian cyber espionage campaign has leveraged fake Atlantic Council and CBS News pages to host macOS and Windows backdoors, according to new findings from Iru.  It's assessed that the goal of the campaign is to target think-tank fellows, former officials, and outside experts. First signs of the activity were recorded in July 2026.  "The July and December infrastructure point to the

---

## GitHub Security Blog

### 1. Adding custom CodeQL queries to Code Scanning

**Link:** [https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/)

**Published:** 12/18/2026

**Summary:** Learn how to configure options in the advanced setup and add custom CodeQL queries. The post Adding custom CodeQL queries to Code Scanning appeared first on The GitHub Blog.

---

## GitGuardian Blog

### 1. The GitHub Security Incident: How One Laptop Token Led to About 4,300 Copied Repositories

**Link:** [https://blog.gitguardian.com/grafana-github-breached-the-code-leak-risk/](https://blog.gitguardian.com/grafana-github-breached-the-code-leak-risk/)

**Published:** 12/18/2026

**Summary:** GitHub's final report on its May 2026 incident confirms that one OAuth token from a developer's laptop led to about 4,300 copied internal repositories, while unauthorized workflows exposed secrets in 11. Here is what security teams should change.

---

### 2. Terraform Secrets Management Best Practices: Secret Managers, State, and Ephemeral Resources

**Link:** [https://blog.gitguardian.com/terraform-secrets-management/](https://blog.gitguardian.com/terraform-secrets-management/)

**Published:** 12/18/2026

**Summary:** In this blog, we will explore Terraform secrets management best practices, ephemeral resources, and some examples of securely orchestrating AWS infrastructure with AWS Secrets Manager.

---

## StepSecurity Blog

### 1. Redis CI Compromise: Secret-Dumping Workflows Pushed From Two Engineer Accounts

**Link:** [https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline)

**Published:** 12/18/2026

**Summary:** 27 workflows pushed to nine Redis repos on Dec 14, 26 of them secret-dumping. Two added a job in an unprotected environment that signs packages.redis.io.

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

**Last Updated:** 2026-12-19T21:32:21.286Z
