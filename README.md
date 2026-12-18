<p align="center"><img src="assets/banner.svg" alt="portfolio banner" width="100%"/></p>

# Portfolio — Priyanshu Kumar Thakur

[![CI](https://github.com/gravion-ux/portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/gravion-ux/portfolio/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**🔐 Security engineer | Application security | Security automation.**

**Live site:** https://gravion-ux.github.io/portfolio

🔗 [LinkedIn](https://www.linkedin.com/in/priyanshukumarthakur) ·
🔗 [Fiverr](https://www.fiverr.com/ig_priyanshu) ·
🔗 [GitHub](https://github.com/gravion-ux) ·
🔗 [Sponsor](https://github.com/sponsors/gravion-ux)

---

## About

I am a security engineer focused on web and API security, vulnerability assessment,
and authorized penetration testing. My day-to-day work centers on **OWASP Top 10**
and **OWASP API Top 10**: finding authorization flaws (BOLA and IDOR),
authentication and session-handling weaknesses, injection, and unsafe business logic,
then writing reports that engineers can act on.

Alongside that, I build and maintain **open-source tooling** — 64 published
projects, all of them MIT licensed — covering vulnerability triage, detection-rule
conformance, engagement evidence, and auditing for the AI systems that ship beside
modern applications. I contribute bug fixes upstream to the projects I use.

---

## The numbers, and where they come from

| Claim | Value | Source |
| --- | --- | --- |
| Authored open-source projects | 64 | The 78 public repositories minus this profile repository, this website repository, and twelve forks of other maintainers' projects |
| Test cases across 64 projects | 8,077 passing, 0 failing (63 projects CI-measured 6 Dec 2026; pycspcage 686 tests run locally 17 Dec 2026) | Each repository's latest successful CI run on its default branch, parsed from CI logs on 2026-12-06, plus pycspcage's 686-test suite run locally on 2026-12-17; all 64 repositories ship a suite |
| The five flagship builds | 1,887 + 90 + 46 + 58 + 38 = 2,119 tests | `gravion-ai`, `wp-cve-hunter`, `llm-redteam-kit`, `mcp-shield`, `jwt-auditor` |
| MIT licensed | 64 of 64 | GitHub licence detection plus a byte-for-byte comparison with the canonical MIT text on every project repository, re-checked 2026-11-28; `security-research` and `gravion-bot` received MIT licences on 2026-11-27; pycspcage MIT confirmed via GitHub licence detection on 2026-12-17 |
| Repositories with a CI workflow | 64 of 64 | The `.github/workflows` directory of each repository; pycspcage workflow verified 2026-12-17 |
| Repositories whose own test suite runs in CI | 64 of 64 | Every workflow file audited on 2026-11-28, pycspcage on 2026-12-17 — each runs that repository's own suite on `push` and `pull_request` |
| Node tools with zero runtime dependencies | 19 of 21 | `package.json` of each repository |
| Python tools with zero runtime dependencies | 32 of 37 | `pyproject.toml` and `requirements.txt` of each repository |
| Web applications reviewed | 6,300+ | Deduplicated research registries across ecommerce, SaaS and goodwill-disclosure hunts, recomputed 2026-12-14 (6,313 unique sites) |
| WordPress plugin versions tested | 12,500+ | Local-lab target registry across three WordPress labs, recomputed 2026-12-14 (12,546 plugin target+version checks, no repeats) |
| Verified vulnerability findings | 90+ | Lab-reproduced findings held for responsible disclosure, audited 2026-12-14 (91 unique plugins with lab-verified drafts) |
Nothing on this site is estimated. The inventory is regenerated from the live GitHub
API by `tools/refresh_projects.py`, and the test counts come from
`tools/verified-tests.json`, which records the exact command used for each count.

---

## Projects

### Red-team and detection engineering

| Project | What it does | Tests |
| --- | --- | --- |
| [pycspcage](https://github.com/gravion-ux/pycspcage) | Zero-dependency Python Content-Security-Policy (CSP Level 3) firewall, XSS-bypass auditor, and safe header builder. | 686 tests |
| [iamosiac](https://github.com/gravion-ux/iamosiac) | Offline cloud-IAM policy review and permission-relationship visualization data, with least-privilege remediation hints. | 62 tests |
| [wp-cve-hunter](https://github.com/gravion-ux/wp-cve-hunter) | Match WordPress plugin and theme versions against known CVEs — a defensive, authorised-testing CLI for site owners and bug bounty researchers. | 95 tests |
| [llm-redteam-kit](https://github.com/gravion-ux/llm-redteam-kit) | Authorized LLM red-teaming evaluation toolkit: OWASP LLM Top 10 probe packs, heuristic scoring, CI regression gates. | 48 tests |
| [mcp-shield](https://github.com/gravion-ux/mcp-shield) | Defensive security auditor for MCP server configurations and tool definitions. | 58 tests |
| [jwt-auditor](https://github.com/gravion-ux/jwt-auditor) | Defensive security auditor for JSON Web Tokens: alg=none, weak HMAC secrets, embedded keys, kid injection, lifetime and claim hygiene. | 38 tests |
| [rulebench](https://github.com/gravion-ux/rulebench) | Sigma rule conformance harness: run rules against events, lint them, and measure coverage against the MITRE knowledge base. | 200 tests |
| [fixqueue](https://github.com/gravion-ux/fixqueue) | Merge SARIF, Trivy, Grype and OSV scanner output into one deduplicated, EPSS and KEV prioritized fix queue. | 159 tests |
| [opsledger](https://github.com/gravion-ux/opsledger) | Tamper-evident evidence ledger for red-team engagements: hash-chained events and a signed manifest. | 138 tests |
| [apishield](https://github.com/gravion-ux/apishield) | Zero-dependency API security gateway: a monitor and enforce reverse proxy that catches BOLA/IDOR ownership flaws, JWT weaknesses and response data exposure before they ship. | 68 tests |
| [secret-sniper](https://github.com/gravion-ux/secret-sniper) | Leaked credential detection with live verification. | 61 tests |
| [accessweave](https://github.com/gravion-ux/accessweave) | Offline identity-relationship and directory-permission review from explicitly exported inventory data. | 35 tests |
| [gravion-revkit](https://github.com/gravion-ux/gravion-revkit) | Read-only triage for PE, ELF, Mach-O, APK, DEX, JavaScript, HAR and PCAP artifacts, turned into one deterministic evidence-linked case file with severity, confidence and offsets. | 34 tests |
| [violet-trace](https://github.com/gravion-ux/violet-trace) | A safe purple-team validation harness for defensive telemetry and detection-rule tests. | 34 tests |
| [cipherbench](https://github.com/gravion-ux/cipherbench) | A benchmark and interoperability test harness specification for vetted post-quantum cryptographic providers. | 30 tests |
| [subdangler](https://github.com/gravion-ux/subdangler) | Dangling DNS and subdomain takeover risk checker: resolves CNAME records over DNS-over-HTTPS, matches them against takeover-prone services and reports the ones that look unclaimed. Authorised use only. | 28 tests |
| [gravion-hunter](https://github.com/gravion-ux/gravion-hunter) | Autonomous bug bounty agent framework — scope-locked hunting, a hard 7-question validation gate, dedupe-in-the-loop, and a validity brake on autopilot submission. | 27 tests |
| [quanta-sentry](https://github.com/gravion-ux/quanta-sentry) | Cryptographic inventory and post-quantum migration-readiness reporting from source and configuration evidence. | 26 tests |
| [universal-hacker-kit](https://github.com/gravion-ux/universal-hacker-kit) | A Claude Code command kit for bug bounty hunting: write, triage, gotchas and dedupe commands for drafting and validating reports before submission (free edition). | 25 tests |
| [fuzzharbor](https://github.com/gravion-ux/fuzzharbor) | A reproducible local fuzzing campaign manager and crash triage toolkit. | 22 tests |
| [redteamlabs](https://github.com/gravion-ux/redteamlabs) | Three local WordPress labs for authorised plugin testing: a CLI and a web dashboard that start, stop and health-check three lab instances on fixed ports, with setup scripts and systemd units for a repeatable rig. Binds to localhost only and ships no credentials. | 10 tests |
| [memsafety-lab](https://github.com/gravion-ux/memsafety-lab) | Educational memory-safety lab: scans C source for the unsafe functions behind classic buffer overflows and prints the safe replacement for every hit as a fix checklist. | 6 tests |
| [winapi-surface-auditor](https://github.com/gravion-ux/winapi-surface-auditor) | Defensive code review for C and C++ source: scans Windows API usage patterns tied to cross-process injection, input interception and legacy process creation, and explains the safer alternative for each hit. It ships no exploit code. | 6 tests |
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
| [cookie-audit](https://github.com/gravion-ux/cookie-audit) | Pure Python cookie security analyzer: audits Set-Cookie headers for missing or weak security attributes, taking input from a file, a URL or standard input, with text or JSON reports and a severity threshold for CI. | 39 tests |
| [openapi-diff](https://github.com/gravion-ux/openapi-diff) | OpenAPI 3.x breaking-change differ with CI-friendly exit codes: resolves local references so schemas are compared by effective shape, then classifies every change as breaking, non-breaking or informational with a location and a reason. | 39 tests |
| [sri-guard](https://github.com/gravion-ux/sri-guard) | Subresource Integrity checker for HTML pages: finds external scripts and stylesheets whose integrity metadata is missing, malformed or does not match the served content, and reports the missing crossorigin attribute that stops the browser enforcing it. | 32 tests |
| [security-automation-scripts](https://github.com/gravion-ux/security-automation-scripts) | Small Node.js and Bash utilities: header analysis, TLS configuration check, log parsing helpers. | 22 tests |
| [api-security-testing](https://github.com/gravion-ux/api-security-testing) | Read-only BOLA and cross-tenant detector with a rate-limit probe, backed by a local mock API for reproducible demos. | 20 tests |
| [gravion-blindshield](https://github.com/gravion-ux/gravion-blindshield) | Blind protection for Python and JavaScript with an equivalence proof - selective transforms, decoy loops, per-build watermarks and a report that the protected build still behaves identically. | 18 tests |
| [osint-footprint-checker](https://github.com/gravion-ux/osint-footprint-checker) | Scores the public footprint of an asset you own from a JSON snapshot: security.txt, security headers, SPF and DMARC, dangling CNAMEs and TLS posture, with the fix for every finding. Offline and snapshot-based. | 7 tests |
| [web-security-labs](https://github.com/gravion-ux/web-security-labs) | Four OWASP-style labs (IDOR, XSS, broken-auth, logic-flaw), each with a vulnerable and a secure variant, loopback-only by design. | 4 tests |

### Mobile security lab

| Project | What it does | Tests |
| --- | --- | --- |
| [android-emulator-lab](https://github.com/gravion-ux/android-emulator-lab) | Reproducible Android emulator lab for mobile security work - pinned SDK and AVD setup, Frida hooks, mitmproxy capture and scripted deep tests in CI and locally. | 14 tests |

### Upstream contribution and other

| Project | What it does | Tests |
| --- | --- | --- |
| [catalog-forge](https://github.com/gravion-ux/catalog-forge) | Crawls a shop catalog and serves it as a storefront. | 156 tests |
| [expensemate](https://github.com/gravion-ux/expensemate) | ExpenseMate — React Native (Expo) expense tracker in TypeScript: categories, monthly summaries, breakdown charts, AsyncStorage persistence, multi-currency, dark theme. | 37 tests |
| [chatsphere](https://github.com/gravion-ux/chatsphere) | ChatSphere — real-time chat app (direct and group) with Socket.io and MongoDB: JWT-authenticated sockets, presence, typing indicators, unread counts; React frontend. | 25 tests |
| [vocals](https://github.com/gravion-ux/vocals) | Browser voice and song studio: record or clone a voice, generate a procedural beat and mix and master a WAV export, with an optional bring-your-own AI voice endpoint that keeps the key in the browser. | 17 tests |
| [security-research](https://github.com/gravion-ux/security-research) | Responsible-disclosure write-ups from my WordPress plugin security research — concept-level, sanitised, no exploit payloads. | 14 tests |
| [taskforge](https://github.com/gravion-ux/taskforge) | TaskForge — full-stack team task manager (MERN): JWT auth, role-based access, projects, kanban boards with drag-and-drop, tasks, comments. | 14 tests |
| [gravion-bot](https://github.com/gravion-ux/gravion-bot) | Terminal-first bot project with a separate web command deck: a TypeScript API server for bot sessions, commands and files, plus a small Python web shell that exposes help, status and pet commands in the browser. | 8 tests |
| [xerj-ipv6-rate-limit-fix](https://github.com/gravion-ux/xerj-ipv6-rate-limit-fix) | A contribution to xerj-org/xerj fixing the Corpus Hub rate limiter to bucket compressed IPv6 addresses by their /64. Merged upstream as xerj-org/xerj#2872 on 2026-11-17. | 4 tests |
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

## Support the open-source work

Sponsorship pays for the parts nobody sees: issue triage, CI maintenance, dependency
review of my own tools, and the next release. Fourteen tiers are published on GitHub
Sponsors — eight monthly from $5, and six one-time from $25.

🔗 [Sponsor on GitHub](https://github.com/sponsors/gravion-ux)

The tools stay free and free of telemetry whether or not anyone sponsors them.
All 64 published projects carry the MIT licence.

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
| `site/support.html` | The sponsorship page: the tier ladder, what each tier includes, and where a name gets placed |
| `tools/refresh_projects.py` | Regenerates the inventory. Run it whenever stars or descriptions change. |
| `tools/sync_project_tables.py` | Regenerates the project tables in this README from the inventory. |
| `tools/verified-tests.json` | Measured test counts, with the command used for each one |
| `docs/sponsors-setup.md` | The GitHub Sponsors content pack: bio, introduction, tiers and signup steps |
| `docs/launch-checklist.md` | The distribution checklist for launching the profile |
| `resume.md` | The short resume version |

## Licence

MIT. See [LICENSE](LICENSE).

## Games

Free HTML5 games on itch.io: [Neon Reflex Arena](https://gravion-ux.itch.io/neon-reflex-arena) · [Mind Maze](https://gravion-ux.itch.io/mind-maze) · [Gravity Orbit](https://gravion-ux.itch.io/gravity-orbit) · [Color Cascade](https://gravion-ux.itch.io/color-cascade) · [Shield Breaker](https://gravion-ux.itch.io/shield-breaker) · [Rhythm Runes](https://gravion-ux.itch.io/rhythm-runes)

## Bug bounty

Public researcher profiles, with the figures the platforms themselves displayed on the date they
were read - leaderboards move every day, so each one is published with its date:

- [Patchstack](https://patchstack.com/database/researchers/66967096-f18e-4c17-8a48-a739fb8c9c14) — rank #159 with 3.71 XP on 28 Nov 2026, and one report on the public researcher profile.
- [Events Manager Security Hunt](https://wp-events-plugin.com/security/) — rank #13 with 2 points and 1 confirmed Medium finding on 30 Nov 2026; earned 3 months of Events Manager Pro license time.
- [HackerOne](https://hackerone.com/gravion-ux) — researcher profile under the `gravion-ux` handle.
- [Intigriti](https://app.intigriti.com/profile/bugbountypkt143) — researcher profile under the `bugbountypkt143` handle, with one submission on the public profile.
- [YesWeHack](https://yeswehack.com/hunters/bugbountypkt143) — hunter rank 9273 with 99 points and 7 reports on 27 Nov 2026.

The Booking Activities plugin credited Priyanshu Kumar Thakur by name in its [1.19.9 changelog](https://wordpress.org/plugins/booking-activities/#developers) for a security fix released on 27 Nov 2026. BA Book Everything credited Priyanshu Kumar Thakur by name in its [1.8.39 changelog](https://wordpress.org/plugins/ba-book-everything/#developers) for a reported security issue that allowed manual order confirmation to be skipped for orders with zero amount. WebToffee credited Priyanshu Kumar Thakur by name for two reported security issues fixed in [WP Migration Duplicator 1.6.3](https://wordpress.org/plugins/wp-migration-duplicator/#developers). [XLTab](https://wordpress.org/plugins/xl-tab/#developers) confirmed and fixed a reported security issue with credit to Priyanshu Kumar Thakur. Realtyna confirmed and fixed a reported IDOR issue in [WPL Real Estate Listing 5.6.2](https://wordpress.org/plugins/real-estate-listing-realtyna-wpl/#developers) and paid a $20 reward for the responsible disclosure. ElementsKit credited Priyanshu Kumar Thakur by name in its [4.5.0 changelog](https://wordpress.org/plugins/elementskit-lite/#developers) for a reported Mega Menu content-disclosure security issue fixed on 13 Dec 2026. WPFactory credited Priyanshu Kumar Thakur by name in the [Amount Left for Free Shipping for WooCommerce 3.0.2 changelog](https://wordpress.org/plugins/amount-left-free-shipping-woocommerce/#developers) for the responsible security disclosure behind the live-refresh request-validation fix released on 15 Dec 2026. WP Sunshine credited Priyanshu Kumar Thakur by name in the [Confetti 2.0.4 changelog](https://wordpress.org/plugins/confetti/#developers) for a reported missing-authorization/CSRF security issue fixed in Dec 2026. WPClever credited Priyanshu Kumar Thakur by name in the [WPC Smart Wishlist 6.3.1 changelog](https://wordpress.org/plugins/woo-smart-wishlist/#developers) for the reported unauthenticated legacy guest wishlist takeover issue fixed on 16 Dec 2026. YayCommerce credited Priyanshu Kumar Thakur in the [cf7-multi-step 2.9.3 changelog](https://wordpress.org/plugins/cf7-multi-step/#developers) for responsibly reporting the security issue that allowed changing or deleting other visitors' saved steps. i13 Web Solution credited Priyanshu Kumar Thakur by name in the [Mass Email To Users 1.2.1 changelog](https://wordpress.org/plugins/mass-email-to-users/#developers) for a reported security issue. Iptanus credited Priyanshu Kumar Thakur by name in the [File Upload 5.3.6 changelog](https://wordpress.org/plugins/wp-file-upload/#developers) for a reported security issue where the upload notification email exposed FTP credentials in the file path. WPRio credited Priyanshu Kumar Thakur by name in the [RioVizual 3.1.1 changelog](https://wordpress.org/plugins/riovizual/#developers) for a reported authenticated (Contributor+) stored SSRF issue via the admin preview. SureMembers credited Priyanshu Kumar Thakur by name in the [1.4.6 changelog](https://wordpress.org/plugins/suremembers-core/#developers) for a reported security issue fixed on 18 Dec 2026.

## Evidence

Reproducible proofs behind the four practice areas above — each one is a
runnable artifact with tests in CI, not a claim:

- **Web & API Security** — [APIShield OWASP API Top 10 case study](https://github.com/gravion-ux/apishield/blob/main/docs/owasp-api-case-study.md): BOLA/IDOR, broken authentication, data-exposure and misconfiguration signals from the attack-replay demo.
- **Offensive Security** — [responsible-disclosure case studies](https://github.com/gravion-ux/security-research): lab-verified WordPress findings, including the Booking Activities 1.19.9 credited fix, two WebToffee-confirmed findings, and the BA Book Everything 1.8.39 credited fix.
- **AI & Agent Security** — [llm-redteam-kit benchmark](https://github.com/gravion-ux/llm-redteam-kit/blob/main/docs/benchmark.md): measured 26-probe offline run (57.7% pass rate), re-verified by a regression test.
- **Engineering** — [rulebench coverage example](https://github.com/gravion-ux/rulebench/blob/main/docs/coverage-example.md): measured ATT&CK coverage of 3/4 techniques (75.0%) from the Sigma conformance harness.


