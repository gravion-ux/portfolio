<p align="center"><img src="assets/banner.svg" alt="portfolio banner" width="100%"/></p>

# Portfolio — Priyanshu Kumar Thakur

[![CI](https://github.com/gravion-ux/portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/gravion-ux/portfolio/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**🔐 Security engineer | Application security | Security automation.**

**Live site:** https://gravion-ux.github.io/portfolio

🔗 [LinkedIn](https://www.linkedin.com/in/priyanshukumarthakur) ·
🔗 [Fiverr](https://www.fiverr.com/ig_priyanshu) ·
🔗 [GitHub](https://github.com/gravion-ux) ·

---

## About

Priyanshu Kumar Thakur (gravion-ux) is a cybersecurity engineer, penetration tester and bug bounty hunter from Delhi NCR, India, and the builder of Gravion AI. He composes and performs music as OG Thakur.

I am a security engineer focused on web and API security, vulnerability assessment,
and authorized penetration testing. My day-to-day work centers on **OWASP Top 10**
and **OWASP API Top 10**: finding authorization flaws (BOLA and IDOR),
authentication and session-handling weaknesses, injection, and unsafe business logic,
then writing reports that engineers can act on.

Alongside that, I build and maintain **open-source tooling** — 69 authored
projects, 68 of them MIT licensed — covering vulnerability triage, detection-rule
conformance, engagement evidence, and auditing for the AI systems that ship beside
modern applications. I contribute bug fixes upstream to the projects I use.

---

## Flagship three — start here

The three builds hiring teams ask about first: an LLM gateway, a retrieval
pipeline, and agents you can trust. Everything else in this portfolio sits
behind them.

| Flagship | Hiring angle | Proof |
| --- | --- | --- |
| [gravion-ai](https://github.com/gravion-ux/gravion-ai) — **LLM gateway / platform** | One modular platform routing across 19 specialist models and 15 modules (chat, coder, cyber, retrieval, document-QA, agentic and more), bring-your-own-key or fully local, with a signed-licensing core. | Live demo, catalog counted from stored weights, CI-tested |
| [agent-skills](https://github.com/gravion-ux/agent-skills) — **retrieval pipeline** | Deterministic BM25 retrieval over 1,224 agent skills in 42 domains: weighted-field ranking, no network or model calls, same query always returns the same ranking — the retrieval half of RAG, built to be auditable instead of approximate. | Zero-dependency package, `agentskills route` CLI, CI-tested |
| [gravionbot](https://github.com/gravion-ux/gravionbot) — **agents you can trust** | Safety-first GitHub automation running across my own 69 repositories: two-pass PR review with file/line evidence, deterministic security scan, duplicate guards and honest overflow reporting — an agent whose every claim can be checked. | 361 tests, 52-case benchmark at precision/recall 1.0 on the fixture, CI-tested |

---

## The numbers, and where they come from

| Claim | Value | Source |
| --- | --- | --- |
| Authored open-source projects | 69 | 69 authored repositories live on GitHub (contribution forks excluded from the count), verified 31 Dec 2026; test counts below cover the 64 measured projects |
| Test cases across 64 projects | 8,086 passing, 0 failing (64 projects; CI-measured 6 Dec 2026, pycspcage 686 tests run locally 17 Dec 2026, 8 newest flagships CI-measured 18 Dec 2026) | Each repository's latest successful CI run on its default branch, parsed from CI logs on 2026-12-06, plus pycspcage's 686-test suite run locally on 2026-12-17 and the 8 newest flagships' CI logs parsed on 2026-12-18; all 64 repositories ship a suite |
| The five flagship builds | 1,887 + 90 + 46 + 58 + 38 = 2,119 tests | `gravion-ai`, `wp-cve-hunter`, `llm-redteam-kit`, `mcp-shield`, `jwt-auditor` |
| MIT licensed | 68 of 69 projects | GitHub licence detection plus a byte-for-byte comparison with the canonical MIT text on every project repository, re-checked 2026-11-28; `security-research` and `gravion-bot` received MIT licences on 2026-11-27; pycspcage MIT confirmed via GitHub licence detection on 2026-12-17; gravion-web MIT licence confirmed via GitHub licence detection on 2026-12-21; re-checked via the GitHub API on 2026-12-31 — 68 MIT licensed, gravion-chat carries no licence |
| Measured projects with a CI workflow | 64 of 64 measured | The `.github/workflows` directory of each repository; pycspcage workflow verified 2026-12-17 |
| Measured projects whose own test suite runs in CI | 64 of 64 measured | Every workflow file audited on 2026-11-28, pycspcage on 2026-12-17 — each runs that repository's own suite on `push` and `pull_request` |
| Node tools with zero runtime dependencies | 19 of 21 | `package.json` of each repository |
| Python tools with zero runtime dependencies | 32 of 37 | `pyproject.toml` and `requirements.txt` of each repository |
| Web applications reviewed | 20,200+ | Deduplicated research registries across ecommerce, SaaS and goodwill-disclosure hunts, recomputed 2026-12-28 (20,245 unique sites; name-screened-only entries excluded) |
| WordPress plugin versions tested | 32,300+ | Local-lab target registry across three WordPress labs, recomputed 2026-12-28 (32,341 plugin target+version checks, no repeats) |
| Verified vulnerability findings | 110+ | Lab-reproduced findings held for responsible disclosure, audited 2026-12-28 (113 unique plugins with lab-verified drafts) |
| PortSwigger Web Security Academy labs | 66 of 279 solved (23%) | Academy dashboard verified 21 Dec 2026; XSS (30/30), CSRF (11/11) and Clickjacking (5/5) tracks complete; BSCP exam candidate |
Nothing on this site is estimated. The inventory is regenerated from the live GitHub
API by `tools/refresh_projects.py`, and the test counts come from
`tools/verified-tests.json`, which records the exact command used for each count.

---

## Projects

### Red-team and detection engineering

| Project | What it does | Tests |
| --- | --- | --- |
| [iamosiac](https://github.com/gravion-ux/iamosiac) | Offline cloud-IAM policy review and permission-relationship visualization data, with least-privilege remediation hints. | 62 tests |
| [wp-cve-hunter](https://github.com/gravion-ux/wp-cve-hunter) | Match WordPress plugin and theme versions against known CVEs — a defensive, authorised-testing CLI for site owners and bug bounty researchers. | 95 tests |
| [llm-redteam-kit](https://github.com/gravion-ux/llm-redteam-kit) | Authorized LLM red-teaming evaluation toolkit: OWASP LLM Top 10 probe packs, heuristic scoring, CI regression gates. | 48 tests |
| [mcp-shield](https://github.com/gravion-ux/mcp-shield) | Defensive security auditor for MCP server configurations and tool definitions. | 58 tests |
| [jwt-auditor](https://github.com/gravion-ux/jwt-auditor) | Defensive security auditor for JSON Web Tokens: alg=none, weak HMAC secrets, embedded keys, kid injection, lifetime and claim hygiene. | 38 tests |
| [pycspcage](https://github.com/gravion-ux/pycspcage) | Zero-dependency Python Content-Security-Policy (CSP Level 3) firewall, XSS-bypass auditor, and safe header builder. | 686 tests |
| [rulebench](https://github.com/gravion-ux/rulebench) | Sigma rule conformance harness: run rules against events, lint them, and measure coverage against the MITRE knowledge base. | 200 tests |
| [fixqueue](https://github.com/gravion-ux/fixqueue) | Merge SARIF, Trivy, Grype and OSV scanner output into one deduplicated, EPSS and KEV prioritized fix queue. | 159 tests |
| [opsledger](https://github.com/gravion-ux/opsledger) | Tamper-evident evidence ledger for red-team engagements: hash-chained events and a signed manifest. | 138 tests |
| [apishield](https://github.com/gravion-ux/apishield) | Zero-dependency API security gateway: a monitor and enforce reverse proxy that catches BOLA/IDOR ownership flaws, JWT weaknesses and response data exposure before they ship. | 68 tests |
| [secret-sniper](https://github.com/gravion-ux/secret-sniper) | Leaked credential detection with live verification. | 61 tests |
| [accessweave](https://github.com/gravion-ux/accessweave) | Offline identity-relationship and directory-permission review from explicitly exported inventory data. | 35 tests |
| [gravion-revkit](https://github.com/gravion-ux/gravion-revkit) | Read-only triage for PE, ELF, Mach-O, APK, DEX, JavaScript, HAR and PCAP artifacts, turned into one deterministic evidence-linked case file with severity, confidence and offsets. | 34 tests |
| [violet-trace](https://github.com/gravion-ux/violet-trace) | A safe purple-team validation harness for defensive telemetry and detection-rule tests. | 34 tests |
| [kerberos-delegation-chain-analyzer](https://github.com/gravion-ux/kerberos-delegation-chain-analyzer) | Find Kerberos delegation abuse chains to Domain Admin: unconstrained, constrained S4U and RBCD attack paths in Active Directory, offline, with minimum fix-set. | 31 tests |
| [relaygraph-auditor](https://github.com/gravion-ux/relaygraph-auditor) | NTLM relay attack surface auditor: SMB signing, LDAP channel binding and AD CS ESC8 relay paths mapped offline with minimum remediation set. | 31 tests |
| [cipherbench](https://github.com/gravion-ux/cipherbench) | A benchmark and interoperability test harness specification for vetted post-quantum cryptographic providers. | 30 tests |
| [subdangler](https://github.com/gravion-ux/subdangler) | Dangling DNS and subdomain takeover risk checker: resolves CNAME records over DNS-over-HTTPS, matches them against takeover-prone services and reports the ones that look unclaimed. Authorised use only. | 28 tests |
| [gravion-hunter](https://github.com/gravion-ux/gravion-hunter) | Autonomous bug bounty agent framework — scope-locked hunting, a hard 7-question validation gate, dedupe-in-the-loop, and a validity brake on autopilot submission. | 27 tests |
| [aws-deputy-chain](https://github.com/gravion-ux/aws-deputy-chain) | AWS confused deputy and cross-account trust analyzer: transitive AssumeRole trust-laundering paths to admin, ExternalId quality checks, what-if fix ranking. | 26 tests |
| [quanta-sentry](https://github.com/gravion-ux/quanta-sentry) | Cryptographic inventory and post-quantum migration-readiness reporting from source and configuration evidence. | 26 tests |
| [universal-hacker-kit](https://github.com/gravion-ux/universal-hacker-kit) | A Claude Code command kit for bug bounty hunting: write, triage, gotchas and dedupe commands for drafting and validating reports before submission (free edition). | 25 tests |
| [fuzzharbor](https://github.com/gravion-ux/fuzzharbor) | A reproducible local fuzzing campaign manager and crash triage toolkit. | 22 tests |
| [aws-iam-policy-analyzer](https://github.com/gravion-ux/aws-iam-policy-analyzer) | Offline AWS IAM policy analyzer: privilege escalation paths via PassRole and AssumeRole, wildcard admin detection, public S3 bucket policy checks. | 19 tests |
| [ad-attack-path-analyzer](https://github.com/gravion-ux/ad-attack-path-analyzer) | BloodHound-style Active Directory attack-path analyzer in pure Python: shortest path to Domain Admins, Kerberoasting and AS-REP roasting detection, dangerous ACL report. | 16 tests |
| [redteamlabs](https://github.com/gravion-ux/redteamlabs) | Three local WordPress labs for authorised plugin testing: a CLI and a web dashboard that start, stop and health-check three lab instances on fixed ports, with setup scripts and systemd units for a repeatable rig. Binds to localhost only and ships no credentials. | 10 tests |
| [pe-import-lens](https://github.com/gravion-ux/pe-import-lens) | Dependency-free Windows PE import-table triage: lists every imported function and flags the imports tied to process injection, process hollowing, keylogging and anti-analysis checks. The target file is only parsed, never executed. | 5 tests |
| [winapi-sentinel](https://github.com/gravion-ux/winapi-sentinel) | Static source-code triage for risky Windows API usage patterns, flagging single sensitive calls and multi-call injection chains with file and line evidence for every finding. | 5 tests |

### AI and agent security

| Project | What it does | Tests |
| --- | --- | --- |
| [gravion-ai](https://github.com/gravion-ux/gravion-ai) | Gravion AI: a modular AI platform framework — many AI types, four tiers, one module system, with a cryptographic licensing and entitlement layer for commercial deployments. | 2702 tests |
| [gravion-trainner](https://github.com/gravion-ux/gravion-trainner) | Model quality evaluation starter for OpenAI-compatible chat-completions endpoints. | 330 tests |
| [preference-data-doctor](https://github.com/gravion-ux/preference-data-doctor) | Diagnoses and repairs preference datasets: duplicates, contradictions, class imbalance, format drift, leaked secrets. | 147 tests |
| [gravion-harness](https://github.com/gravion-ux/gravion-harness) | A scoped, auditable security-testing harness with a hash-chained audit log. | 143 tests |
| [skill-supply-chain-auditor](https://github.com/gravion-ux/skill-supply-chain-auditor) | Audits agent skill packages for prompt injection, unsafe shell, obfuscated payloads, embedded secrets, unpinned dependencies. | 125 tests |
| [memorytrust](https://github.com/gravion-ux/memorytrust) | Audits an agent memory store for unverified, stale, contradictory and sensitive content and scores how much can be trusted. | 113 tests |
| [local-slm-eval-kit](https://github.com/gravion-ux/local-slm-eval-kit) | Evaluates a local model against a fixed task suite with redaction, timeouts and diffable reports. | 109 tests |
| [gravion-pets](https://github.com/gravion-ux/gravion-pets) | AI pet companion framework — 46 original pets across 10 categories (gods and devils included), personalities, moods, bonds and an actions and movements system. | 71 tests |
| [context-bridge](https://github.com/gravion-ux/context-bridge) | A VS Code extension that writes privacy-conscious Markdown handoffs, with secret redaction built in. | 67 tests |
| [agent-skills](https://github.com/gravion-ux/agent-skills) | A 1200-skill agent skill library with a deterministic master router that selects the right skill for any task. | 49 tests |
| [llm-security-bot](https://github.com/gravion-ux/llm-security-bot) | Pattern-based static analysis for code, configs, log lines and LLM input — deterministic, so the output is a triage list, not proof of exploitability. | 21 tests |
| [ai-model-fingerprint](https://github.com/gravion-ux/ai-model-fingerprint) | Defensive checker for AI model files: detects the container format, computes SHA-256 fingerprints, lists the URLs embedded in the file header and verifies model files against a hash manifest. It never executes model code. | 10 tests |

### Assessment, automation and platform

| Project | What it does | Tests |
| --- | --- | --- |
| [Her--Him](https://github.com/gravion-ux/Her--Him) | Two complete AI-companion personality catalogues with a deterministic, explainable affect engine and mood-driven multilingual voice. | 439 tests |
| [TRISHUL](https://github.com/gravion-ux/TRISHUL) | Authorized-scope, AI-powered security testing platform with real tool integration behind scope gates and an AI policy boundary. | 341 tests |
| [aegis](https://github.com/gravion-ux/aegis) | Multi-agent system core: task lifecycle, persistent memory, provider abstraction, default-deny tool registry, budgets and recovery. | 315 tests |
| [gravion-hacker](https://github.com/gravion-ux/gravion-hacker) | Offline-first authorized security assessment suite: scope-gated, read-only checks over headers, cookies, CORS policy, TLS and DNS snapshots, JWT structure, dependency manifests and local source, with a CLI, a web UI and report-ready evidence. | 304 tests |
| [rasgulla-ai](https://github.com/gravion-ux/rasgulla-ai) | A local-first AI-assisted security research workbench for code understanding and safe test generation. | 161 tests |
| [vulndesk](https://github.com/gravion-ux/vulndesk) | Multi-tenant vulnerability-management and triage platform: tenant-isolated workspaces, RBAC, a real CVSS 3.1 scoring engine, hash-based dedupe and exportable reports. | 61 tests |
| [localshare](https://github.com/gravion-ux/localshare) | Shares a local development server through Cloudflare tunnels, with loopback-only origins. | 56 tests |
| [privacyflow](https://github.com/gravion-ux/privacyflow) | Validates authorized WireGuard profiles and plans safe VPN rotation workflows. | 50 tests |
| [webapp-security-toolkit](https://github.com/gravion-ux/webapp-security-toolkit) | Authorized-only web and API security assessment toolkit: header analysis, TLS posture, scope enforcement, structured findings. | 44 tests |
| [agent-browser](https://github.com/gravion-ux/agent-browser) | Visible Playwright browser starter with an explicit domain allow-list and explicit stop conditions. | 43 tests |
| [openapi-diff](https://github.com/gravion-ux/openapi-diff) | OpenAPI 3.x breaking-change differ with CI-friendly exit codes: resolves local references so schemas are compared by effective shape, then classifies every change as breaking, non-breaking or informational with a location and a reason. | 39 tests |
| [security-automation-scripts](https://github.com/gravion-ux/security-automation-scripts) | Small Node.js and Bash utilities: header analysis, TLS configuration check, log parsing helpers. | 22 tests |
| [api-security-testing](https://github.com/gravion-ux/api-security-testing) | Read-only BOLA and cross-tenant detector with a rate-limit probe, backed by a local mock API for reproducible demos. | 20 tests |
| [gravion-blindshield](https://github.com/gravion-ux/gravion-blindshield) | Blind protection for Python and JavaScript with an equivalence proof - selective transforms, decoy loops, per-build watermarks and a report that the protected build still behaves identically. | 18 tests |
| [pcap-lite-analyzer](https://github.com/gravion-ux/pcap-lite-analyzer) | Raw pcap packet analyzer in pure Python: Ethernet/IP/TCP/UDP/DNS parsing, port-scan detection, DNS tunneling and cleartext credential detection. | 11 tests |
| [osint-footprint-checker](https://github.com/gravion-ux/osint-footprint-checker) | Scores the public footprint of an asset you own from a JSON snapshot: security.txt, security headers, SPF and DMARC, dangling CNAMEs and TLS posture, with the fix for every finding. Offline and snapshot-based. | 7 tests |
| [web-security-labs](https://github.com/gravion-ux/web-security-labs) | Four OWASP-style labs (IDOR, XSS, broken-auth, logic-flaw), each with a vulnerable and a secure variant, loopback-only by design. | 4 tests |

### Mobile security lab

| Project | What it does | Tests |
| --- | --- | --- |
| [android-intent-chain-auditor](https://github.com/gravion-ux/android-intent-chain-auditor) | Android intent redirection and deep-link hijacking auditor: exported component attack chains to private components, cross-app deep-link collisions, SARIF output. | 28 tests |
| [android-emulator-lab](https://github.com/gravion-ux/android-emulator-lab) | Reproducible Android emulator lab for mobile security work - pinned SDK and AVD setup, Frida hooks, mitmproxy capture and scripted deep tests in CI and locally. | 14 tests |
| [apk-static-analyzer](https://github.com/gravion-ux/apk-static-analyzer) | Android APK static analyzer: manifest parsing, exported components, dangerous permissions, hardcoded secrets and cleartext traffic detection, offline. | 10 tests |

### Upstream contribution and other

| Project | What it does | Tests |
| --- | --- | --- |
| [catalog-forge](https://github.com/gravion-ux/catalog-forge) | Crawls a shop catalog and serves it as a storefront. | 156 tests |
| [vocals](https://github.com/gravion-ux/vocals) | Browser voice and song studio: record or clone a voice, generate a procedural beat and mix and master a WAV export, with an optional bring-your-own AI voice endpoint that keeps the key in the browser. | 17 tests |
| [security-research](https://github.com/gravion-ux/security-research) | Responsible-disclosure write-ups from my WordPress plugin security research — concept-level, sanitised, no exploit payloads. | 14 tests |
| [gravion-bot](https://github.com/gravion-ux/gravion-bot) | Terminal-first bot project with a separate web command deck: a TypeScript API server for bot sessions, commands and files, plus a small Python web shell that exposes help, status and pet commands in the browser. | 8 tests |
---

## Services

Starting prices are published so you know the floor before you enquire. Scope is
confirmed in writing before any testing begins.

### 1. Web and API Security Assessment — from $500

An agreed list of targets. OWASP Top 10 and OWASP API Top 10 coverage with emphasis
on authorization and cross-tenant flaws, broken authentication and session handling,
injection, and rate limiting. Five business days. Deliverable is a findings report
with impact, reproduction steps and remediation guidance per finding, plus a retest of
critical findings. No testing outside the agreed scope.

### 2. Secure Code Review and Threat Modelling — from $300

Up to two pull requests or one service. Focus on access control, session handling,
input validation and injection paths, with a short threat model of the changed
surface. Three business days. Deliverable is inline findings with severity and
concrete fix suggestions, plus a written threat-model summary.

### 3. Security Automation Build — from $800

One small CI-friendly tool for your stack: scanner triage, a dependency gate, log
normalization, or detection-rule linting. Built as a repository with a test suite, a
CI pipeline and documentation, delivered with a working demo. Two to three weeks.

**Also quoted on scope:** detection-rule review and coverage analysis, cloud IAM and
permission review, and post-quantum migration-readiness inventory.

📬 [Enquire on Fiverr](https://www.fiverr.com/ig_priyanshu) or
[LinkedIn](https://www.linkedin.com/in/priyanshukumarthakur).

---

## How I work

1. Read the code path first, before running tools.
2. Reproduce the bug with the smallest possible proof.
3. Quantify the impact in the business terms the engineer cares about.
4. Write the fix as a code suggestion, not just an observation.
5. Measure before and after, and quote only the numbers a command produced.

---

## Repository layout

| Path | What it is |
| --- | --- |
| `site/` | The static website served by GitHub Pages |
| `site/assets/projects.json` | Generated project inventory, built from the live GitHub API |
| `tools/refresh_projects.py` | Regenerates the inventory. Run it whenever stars or descriptions change. |
| `tools/sync_project_tables.py` | Regenerates the project tables in this README from the inventory. |
| `tools/verified-tests.json` | Measured test counts, with the command used for each one |
| `docs/launch-checklist.md` | The distribution checklist for launching the profile |
| `resume.md` | The short resume version |

## Licence

MIT. See [LICENSE](LICENSE).


## Bug bounty

Public researcher profiles, with the figures the platforms themselves displayed on the date they
were read - leaderboards move every day, so each one is published with its date:

- [Patchstack](https://patchstack.com/database/researchers/66967096-f18e-4c17-8a48-a739fb8c9c14) — rank #146 with 3.71 XP on 17 Dec 2026, and one report on the public researcher profile.
- [Events Manager Security Hunt](https://wp-events-plugin.com/security/) — rank #13 with 2 points and 1 confirmed Medium finding on 30 Nov 2026; earned 3 months of Events Manager Pro license time.
- [HackerOne](https://hackerone.com/gravion-ux) — researcher profile under the `gravion-ux` handle.
- [Intigriti](https://app.intigriti.com/profile/bugbountypkt143) — researcher profile under the `bugbountypkt143` handle, with one submission on the public profile.
- [YesWeHack](https://yeswehack.com/hunters/bugbountypkt143) — 8 reports and 99 points on YesWeHack (rank 9788, read 28 Dec 2026).

The Booking Activities plugin credited Priyanshu Kumar Thakur by name in its [1.19.9 changelog](https://wordpress.org/plugins/booking-activities/#developers) for a security fix released on 27 Nov 2026. BA Book Everything credited Priyanshu Kumar Thakur by name in its [1.8.39 changelog](https://wordpress.org/plugins/ba-book-everything/#developers) for a reported security issue that allowed manual order confirmation to be skipped for orders with zero amount. WebToffee credited Priyanshu Kumar Thakur by name for two reported security issues fixed in [WP Migration Duplicator 1.6.3](https://wordpress.org/plugins/wp-migration-duplicator/#developers). [XLTab](https://wordpress.org/plugins/xl-tab/#developers) confirmed and fixed a reported security issue with credit to Priyanshu Kumar Thakur. Realtyna confirmed and fixed a reported IDOR issue in [WPL Real Estate Listing 5.6.2](https://wordpress.org/plugins/real-estate-listing-realtyna-wpl/#developers) and paid a $20 reward for the responsible disclosure. ElementsKit credited Priyanshu Kumar Thakur by name in its [4.5.0 changelog](https://wordpress.org/plugins/elementskit-lite/#developers) for a reported Mega Menu content-disclosure security issue fixed on 13 Dec 2026. WPFactory credited Priyanshu Kumar Thakur by name in the [Amount Left for Free Shipping for WooCommerce 3.0.2 changelog](https://wordpress.org/plugins/amount-left-free-shipping-woocommerce/#developers) for the responsible security disclosure behind the live-refresh request-validation fix released on 15 Dec 2026. WP Sunshine credited Priyanshu Kumar Thakur by name in the [Confetti 2.0.4 changelog](https://wordpress.org/plugins/confetti/#developers) for a reported missing-authorization/CSRF security issue fixed in Dec 2026. WPClever credited Priyanshu Kumar Thakur by name in the [WPC Smart Wishlist 6.3.1 changelog](https://wordpress.org/plugins/woo-smart-wishlist/#developers) for the reported unauthenticated legacy guest wishlist takeover issue fixed on 16 Dec 2026. YayCommerce credited Priyanshu Kumar Thakur in the [cf7-multi-step 2.9.3 changelog](https://wordpress.org/plugins/cf7-multi-step/#developers) for responsibly reporting the security issue that allowed changing or deleting other visitors' saved steps. i13 Web Solution credited Priyanshu Kumar Thakur by name in the [Mass Email To Users 1.2.1 changelog](https://wordpress.org/plugins/mass-email-to-users/#developers) for a reported security issue. Iptanus credited Priyanshu Kumar Thakur by name in the [File Upload 5.3.6 changelog](https://wordpress.org/plugins/wp-file-upload/#developers) for a reported security issue where the upload notification email exposed FTP credentials in the file path. WPRio credited Priyanshu Kumar Thakur by name in the [RioVizual 3.1.1 changelog](https://wordpress.org/plugins/riovizual/#developers) for a reported authenticated (Contributor+) stored SSRF issue via the admin preview. SureMembers credited Priyanshu Kumar Thakur by name in the [1.4.6 changelog](https://wordpress.org/plugins/suremembers-core/#developers) for a reported security issue fixed on 18 Dec 2026. WPS Bidouille credited Priyanshu Kumar Thakur by name in the [1.33.7 changelog](https://wordpress.org/plugins/wps-bidouille/#developers) for a reported missing-authorization/CSRF security issue fixed on 18 Dec 2026. ACF: Better Search credited Priyanshu Kumar Thakur by name in its [4.5.2 changelog](https://wordpress.org/plugins/acf-better-search/) for a reported missing-authorization issue in the AJAX handlers used for dismissing admin notices, fixed on 18 Dec 2026. Advanced Form Integration credited Priyanshu Kumar Thakur by name in its [2.13.3 changelog](https://wordpress.org/plugins/advanced-form-integration/#developers) for a reported author-impersonation issue in the Create New Post action, fixed on 19 Dec 2026. WP Dashboard Notes credited gravion-ux in its [1.0.15 changelog](https://wordpress.org/plugins/wp-dashboard-notes/#developers) for a reported incorrect anchor-encoding issue in the 'Open link' popup, fixed on 18 Dec 2026. CusRev credited Priyanshu Kumar Thakur by name in the [Customer Reviews for WooCommerce 5.134.0 changelog](https://wordpress.org/plugins/customer-reviews-woocommerce/#developers) for reported security issues — a role-restricted coupon bypass, private product review disclosure, pending Q&A disclosure and rating clamp — fixed on 26 Dec 2026. ilGhera credited Priyanshu Kumar Thakur by name in the [Support System for WooCommerce 1.3.14 changelog](https://wordpress.org/plugins/wc-support-system/#developers) for a reported ticket access-control issue fixed on 17 Dec 2026.

## Evidence

Reproducible proofs behind the four practice areas above — each one is a
runnable artifact with tests in CI, not a claim:

- **Web & API Security** — [APIShield OWASP API Top 10 case study](https://github.com/gravion-ux/apishield/blob/main/docs/owasp-api-case-study.md): BOLA/IDOR, broken authentication, data-exposure and misconfiguration signals from the attack-replay demo.
- **Offensive Security** — [responsible-disclosure case studies](https://github.com/gravion-ux/security-research): lab-verified WordPress findings, including the Booking Activities 1.19.9 credited fix, two WebToffee-confirmed findings, and the BA Book Everything 1.8.39 credited fix.
- **AI & Agent Security** — [llm-redteam-kit benchmark](https://github.com/gravion-ux/llm-redteam-kit/blob/main/docs/benchmark.md): measured 26-probe offline run (57.7% pass rate), re-verified by a regression test.
- **Engineering** — [rulebench coverage example](https://github.com/gravion-ux/rulebench/blob/main/docs/coverage-example.md): measured ATT&CK coverage of 3/4 techniques (75.0%) from the Sigma conformance harness.
- **Hands-on lab training** — PortSwigger Web Security Academy: 66 of 279 labs solved (23%, dashboard verified 21 Dec 2026), with the XSS (30/30), CSRF (11/11) and Clickjacking (5/5) tracks complete. BSCP exam candidate.


