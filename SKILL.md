---
name: pci-soc2-self-audit
description: "General self-audit for PCI DSS (v4.0.1) and SOC 2 Type II readiness on any project, tiered from a quick scan to a pre-attestation auditor dry-run: confirm scope/SAQ/category via decision tree, map the 12 PCI requirements and 61 SOC 2 criteria to controls with operating evidence, run technical probes, sample like an auditor, and produce a ranked gap report with fillable evidence templates. Use before engaging a QSA/CPA and for repeat audit passes."
---

# PCI DSS + SOC 2 Self-Audit (general, any project)

Purpose: produce an honest **readiness** verdict for PCI DSS and SOC 2 Type II on any software/service project, with evidence an assessor or CPA firm could test. This skill never certifies anything.

Hard limits (state them in every report):
- PCI DSS is set by the PCI SSC (payment brands); whether a validation is owed, and which one, is decided by the acquirer/processor and payment-brand programmes — confirm in writing before assuming a SAQ or ROC route.
- Formal PCI validation = SAQ + Attestation of Compliance (AoC) submitted to the acquirer, or a Report on Compliance (ROC) by a QSA (Qualified Security Assessor); service providers have their own validation levels set by the brands.
- SOC 2 is the AICPA Trust Services Criteria, examined only by an independent **licensed CPA firm** under SSAE 18. Readiness platforms (Vanta/Drata/etc.) prepare evidence; they cannot attest. PCI SSC/QSAs likewise separate design help from assessment (customised-approach conflict of interest).
- Re-verify the current standard version at the start of every audit (Appendix B). As researched (Dec 2026): PCI DSS **v4.0.1** is the only active version (v3.2.1 retired 31 Mar 2024; v4.0 retired 31 Dec 2024; all former future-dated v4 requirements mandatory since 31 Mar 2025). SOC 2 uses the **2017 Trust Services Criteria with revised points of focus (2022)**; a proposed 2027 revision (fewer criteria) was in exposure draft — confirm with the CPA which criteria the engagement will use. Never hard-code a superseded version.

Evidence doctrine (applies everywhere below):
- A control counts only with **operating evidence dated across the period**, not a policy alone. Hierarchy: system-generated logs/records > tool exports > screenshots > signed attestations. Backdated evidence is a Critical integrity failure.
- For every control record: `Control intended → Implementation (code/config/process) → Evidence artefact + date/sample → Test performed → Result/gap`. Use the templates in Appendix D.
- Distinguish three states strictly: **PASS** (tested, evidence seen), **SKIP** (service/tool unavailable — never report as pass), **FAIL/GAP** (tested, control missing or broken).

Stop rules — halt and escalate instead of reporting a verdict when: scope/channel classification is disputed or unwritten; standard versions unverified; evidence appears backdated or fabricated; live secrets/PAN are found in scope (secure first, audit after); the user asks the self-audit to be represented as certification.

## Audit depth — pick a tier first (don't run everything by default)

| Tier | When | Scope | Typical effort |
|---|---|---|---|
| **T1 Quick scan** | New project, pre-MVP, sanity check | Phase 0 scope/SAQ decision tree + §4 probes 1-3,5 core greps + startup/defaults checks. Verdict: exposure summary only, no readiness claim. | Hours |
| **T2 Readiness audit** (default) | Pre-launch, pre-engagement | Phases 0-3 + all applicable §4 probes + evidence inventory vs Appendices D. Verdict: Ready / Ready-with-exceptions / Not ready per framework. | Days |
| **T3 Pre-attestation dry run** | 1-3 months before QSA/CPA fieldwork | T2 + Phase 5 step 6 auditor sampling simulation across the full window + artefact completeness check (Appendix D templates filled). | Days-week |

Escalate T1→T2 when money/PII handling exists or a customer/processor asks. Never downgrade a T3 finding to T1 wording to make a deadline.

## Phase 0 — Applicability, scope, and validation route (do first; wrong scope invalidates everything)

### 0.1 Entity and channel classification (PCI) — SAQ decision tree
Classify **per payment channel** (eligibility is per channel, not per company). Walk top-down; first match wins; confirm the result with the acquirer in writing:
1. Are you a **service provider** (store/process/transmit CHD on behalf of others, or could impact CDE security)? → Only **SAQ D for Service Providers** if SAQ-eligible at all; extra recurring duties (§R11/R12 notes). No short SAQs for service providers.
2. Does account data (PAN/track/CVV-equivalent) reach/storage-log any system you operate, incl. email attachments, analytics, crash dumps? → **SAQ D for Merchants / ROC** — all requirements. (Tokens alone ≠ PAN, but get the ruling in writing.)
3. E-commerce where the customer does not leave your page:
   - Your page/DOM contains the payment form posting browser→processor ("direct post"), **or** your script loads/builds/overlays/embeds the payment interface (even without touching PAN) → **SAQ A-EP** (~139 requirements).
   - Processor-hosted redirect or processor-served iframe, nothing of yours inside the payment element → **SAQ A** (27 applicable requirements; 14 only if you have no access to your own webpage). v4.x SAQ A also carries external-scan reqs 11.3.2/11.3.2.1 and a gate criterion: confirm the site is not susceptible to script attacks affecting the e-commerce system.
4. Manual single-transaction entry into a processor virtual terminal from an isolated device → SAQ C-VT. Standalone PTS-imprint/dial-out terminals → B / B-IP. Internet-connected single-store payment apps not otherwise classified → C. Validated P2PE terminal solution, no clear-text access → P2PE. Validated SPoC (PTS SCRP on COTS phone/tablet, card-present attended) → SPoC.
5. Anything else → SAQ D for Merchants. SAQ filers cannot use the customised approach. Re-run this tree on **every checkout/front-end change** — shipping decisions silently change the SAQ.
Other classification facts to record: CHD vs sensitive authentication data (SAD: full track, CVV/PIN — never store SAD after authorisation, ever); merchant vs processor level set by brands/acquirer (volume-based validation levels decide SAQ-vs-ROC, not revenue/headcount).

### 0.2 PCI scope confirmation (Req 12.5.2)
Document and confirm scope at least every 12 months and on significant change (service providers: every 6 months, Req 12.5.2.1). Coverage: data-flow diagram per channel/stage, every location CHD is stored/processed/transmitted, all systems in the CDE (cardholder data environment), connected systems, systems that can impact CDE security, segmentation controls, third-party connections/subservice orgs. Connected/security-impacting systems are in scope even if they never see CHD.
- Segmentation: if you claim systems are out of scope because of segmentation, plan penetration testing of segmentation controls (Req 11.4.5; service providers 11.4.6 at least every 6 months and after changes). Untested segmentation claims are a standard assessor finding.

### 0.3 SOC 2 scope
Choose categories by **customer commitments**, not habit (criteria are outcomes; one category in scope ⇒ all its criteria are assessed, points of focus are guidance):
- **Security (CC1-CC9, 33 criteria)** — effectively always; common criteria apply under every category.
- **Availability (A1.1-A1.3)** — only if uptime/capacity/recovery commitments are made; the category sets no numeric bar, your commitments do.
- **Processing Integrity (PI1.1-PI1.5)** — if output correctness is the product (payments, billing, calculations): complete, valid, accurate, timely, authorised processing.
- **Confidentiality (C1.1-C1.2)** — information designated confidential by contract/policy, incl. secure disposal.
- **Privacy (P1-P8, 18 criteria)** — personal-information lifecycle: notice (P1), consent (P2), collection (P3), use/retention/disposal (P4), access/correction (P5), disclosure/notification (P6), quality (P7), monitoring/complaints (P8). Heaviest category; add only when buyers/assurance needs require it.
System boundary: product, infra, people, vendors; identify **subservice organisations** (cloud, IdP, processors, email) — inclusive vs carve-out, collect their SOC 2 reports/PCI AoCs and bridge letters for gaps between their period-end and yours. Document **Complementary User Entity Controls (CUECs)** — controls customers must operate for your controls to work.

## Phase 1 — PCI DSS detailed checks (12 requirements, v4.0.1)

Probe method per requirement: inspect code/config/process → collect dated evidence → run the listed technical probe where a codebase exists → judge.

**R1 Network security controls.** Current-state network diagram + ruleset inventory; default-deny inbound; unnecessary services/ports/protocols disabled; rule reviews at least quarterly; egress restrictions/proxies for CDE. Probe: exposed ports/services scan vs diagram; dated security-group/firewall exports. Failures: undocumented hosts, stale allow rules, admin interfaces on public IPs.

**R2 Secure configurations.** Hardening standards (CIS or vendor) adopted per system type; **no vendor defaults** (probe: grep shipped code/config/IaC for default passwords, `changeme`, dev secrets, debug flags reachable in prod paths; any fail-open demo/dev mode outside explicit opt-in = Critical); configuration reviews at least every 6 months; insecure services disabled. Evidence: baseline configs + change records.

**R3 Protect stored account data.** First prove negatives: SAD never stored post-authorisation; CHD stored only with documented business need (Req 3.2.1 inventory). If stored: strong-crypto encryption + key management (split knowledge/dual control for manual key ops), PAN masking (first 6/last 4 max displayed), hash/HMAC/truncation alternatives evaluated, retention + secure deletion jobs actually run. Probe: DB/log/backups/analytics grep for PAN regexes and token/secret fields; error paths and crash dumps included.

**R4 Protect CHD in transit.** Strong TLS on open/public networks (current protocol/cipher baselines, no SSL/early TLS), trusted certificates monitored for expiry, HSTS where relevant; wireless encrypted; no CHD over end-user messaging tech. Probe: TLS scan of public endpoints, redirect behaviour, internal hops carrying sensitive data plaintext.

**R5 Malware protection.** Anti-malware/EDR on in-scope systems (document why any system is exempt), kept updated, periodic scans, alerts reviewed. Evidence: agent consoles/enrolment lists dated.

**R6 Secure systems and software.** (a) Inventory of bespoke/custom + third-party components (Req 6.3.2) feeding patch management. (b) Vulnerability identification + risk ranking (Req 6.3.1; CVSS or documented methodology). (c) **Critical patches within 1 month of release** (6.3.3); other patches per targeted-risk-analysis timeline. (d) Secure SDLC: developer training at least annually, code review before release, protection against injected attacks (OWASP) in training/code, WAF or equivalent review for public web apps (6.4.1). (e) Payment-page scripts (6.4.3, mandatory since Mar 2025): inventory per script with written justification, authorisation confirmation, integrity assurance method. Technical probes: dependency audit (lockfile-pinned advisories), SAST/SCA/secrets-scan in CI with failing gates, route-by-route authz/IDOR review, input validation at boundaries, unsafe sinks (`eval`, shell=True, string-built SQL, innerHTML with user data), SSRF (user-influenced URLs: allowlist scheme/host, resolve ALL DNS, reject private/reserved IPs incl. metadata endpoints, forbid/validate redirects, consider IP pinning), upload handling (type/size/content checks).

**R7 Restrict access by business need.** Access model documented; least privilege enforced in code (role/ownership checks on every sensitive endpoint/tool — existence-only checks fail); periodic access reviews (at least every 6 months for CDE accounts); vendor/remote access time-bound and logged. Probe: route/tool inventory → each mapped to authn+authz; IDOR tests across tenants/objects.

**R8 Identify users and authenticate access.** Unique IDs; **MFA for all access into the CDE** (8.4.2, non-console; note v4.0.1 phishing-resistant-factor note for non-admin access), MFA for all remote/network access; strong password/passphrase policy (length/complexity or passphrase, lockout after ≤10 attempts, session idle/lifetime limits); authentication mechanisms hardened (token/JWT: pinned alg allowlist, exp/iss/aud/sub verified, hashed token storage, rotation+reuse detection, proof-of-possession where claimed — verify device/API tokens don't silently bypass it); account-inventory reviews. Probe: forged/expired/wrong-audience/alg-confusion tokens, credential stuffing defences/rate limits (shared store, not per-process memory, in multi-instance deploys).

**R9 Physical access.** Media handling/rendering of PAN useless, physical access to sensitive areas restricted/logged, visitor controls, asset inventory/disposal. Cloud-hosted: rely on provider attestations + your pairing controls; laptops/offices: encryption, screen lock, clean desk for anyone touching CDE admin.

**R10 Logging and monitoring.** Audit logs for user access + CHD-relevant events (auth success/failure, privilege changes, config/tool changes, money-moving decisions with before/after facts, admin actions); daily review of critical logs (10.4.2); alerts on anomalies; logs protected from tampering (separate store/append-only/WORM or equivalent); **retain history 12 months with latest 3 months immediately available** (10.5.1); time synchronisation (NTP); failure of logging must fail closed for sensitive actions. Probe: seed each event type, confirm log line + alert; grep logs for secrets/PAN leakage; test log-store outage behaviour.

**R11 Test security regularly.** External ASV scans **at least quarterly + after significant change** (11.3.2/11.3.2.1 — note SAQ A includes these since v4; quarterly must be an ASV, post-change scans by qualified, organisationally independent tester, CVSS ≥4 resolved + rescan); internal scans after significant changes with authenticated scanning where possible (11.3.1.2); penetration tests at least every 12 months and after significant changes, by qualified testers organisationally independent of the team being tested (11.4); segmentation pen tests (see 0.2); **payment-page tamper detection (11.6.1)**: change/tamper alerts on payment pages as received by the browser (script contents + security-impacting HTTP headers), at least weekly or per targeted risk analysis. Evidence: scan/pen-test reports, remediation + retest records, scope notes tying tests to the current CDE.

**R12 Policies and programmes.** Information-security policy set reviewed annually and known to staff; incident-response plan documented **and tested** (tabletop at least annually), with roles, escalation, and lessons-learned loop; targeted risk analyses (12.3.1) for every frequency choice + for customised approaches (12.3.2), reviewed at least every 12 months; acceptable-use, asset handling, onboarding/offboarding (access removed promptly), background checks where legal, training/awareness (developers annually), vendor/service-provider management (Req 12.4: due diligence, inventory, evidence of providers' compliance, incident contacts), service-provider enhanced cycles (scope 6-monthly, quarterly ops reviews by non-operators — 12.4.2/12.5.2.1). Defined vs customised approach (v4): defined = implement as written; customised = entity-designed control meeting the objective, TRA proving equivalent protection, tested + monitored, assessed with bespoke procedures — **not available to SAQ filers** and never a shortcut; flag casual use as risk.

## Phase 2 — SOC 2 detailed checks (2017 TSC, revised points of focus 2022)

Criteria are outcomes; below gives the subject matter + evidence a CPA will sample. Map each to your control matrix (templates, Appendix D).

- **CC1 Control environment (CC1.1-1.5):** integrity/ethics code + whistleblowing, board/owner oversight evidence, structure/reporting lines, competence (job descriptions, hiring, training records), accountability (performance goals tied to controls, consequences). Evidence: org chart, policies with approval dates, training/completion records, meeting minutes.
- **CC2 Information & communication (CC2.1-2.3):** quality information for control operation, internal communication of responsibilities, external communication (customer notices, incident disclosures). Evidence: control matrix, comms logs, customer notices.
- **CC3 Risk assessment (CC3.1-3.4):** objectives defined, risks identified/analysed (dated risk register with owners + treatment), fraud risk considered, significant-change assessment process. Evidence: risk register reviewed periodically, change-risk notes.
- **CC4 Monitoring (CC4.1-4.2):** ongoing + separate evaluations, deficiency escalation to owners with tracking to closure. Evidence: internal audit/self-assessment records, issue tracker ageing.
- **CC5 Control activities (CC5.1-5.3):** controls selected per risk, general technology controls (this is where PCI technicals live), policies/procedures deployed. Evidence: control matrix mapping criteria→controls→owner→frequency.
- **CC6 Logical & physical access (CC6.1-6.8):** boundary protection, access provisioning/deprovisioning SLAs with sampled tickets, least-privilege/role-based access + periodic reviews, physical access, asset disposal/sanitisation, threat protection at boundaries, encryption in transit (CC6.7), malware defence (CC6.8). Probe like PCI R7/R8/R9.
- **CC7 System operations (CC7.1-7.5):** detect configuration changes + new vulnerabilities, monitor anomalies/components, evaluate security events, incident response execution, recovery from incidents. Evidence: monitoring/alerts with tuning records, incident tickets with timelines, vuln-scan cadence + remediation SLAs.
- **CC8 Change management (CC8.1):** changes to infra/data/software authorised, designed, tested, approved, implemented. Evidence: VCS history showing review+approval+tests before release for sampled changes, emergency-change handling, rollback evidence. Single-operator shops: document compensating owner review — absence of segregation is a common exception, not automatically fatal.
- **CC9 Risk mitigation (CC9.1-9.2):** business-disruption mitigation (backups, recovery), vendor/business-partner risk management (vendor inventory, SOC reports collected + reviewed, contracts/DPA, termination/data-return).
- **A1 Availability:** capacity monitoring/forecasting (A1.1); environmental protections, backup + recovery infrastructure (A1.2); recovery plan **tested** (A1.3 — a restore test record, not a plan alone). Measure against your own RTO/RPO/uptime commitments.
- **PI1 Processing integrity:** processing specifications documented/communicated (PI1.1); input controls — authorisation, completeness, accuracy (PI1.2); processing controls incl. error handling and duplicate prevention (PI1.3 — idempotency keys end-to-end incl. timeout/retry/restart paths is the canonical payment probe); output review/delivery/reconciliation (PI1.4); protection/storage of inputs/in-process/outputs (PI1.5). Evidence: reconciliation runs, exception queues cleared, processing tests.
- **C1 Confidentiality:** inventory/classification of confidential information (C1.1); protection + secure disposal when no longer needed incl. at contract end (C1.2). Evidence: data-classification standard, deletion/retention job logs, key management.
- **P1-P8 Privacy:** notice current (P1.1); choice/consent honoured (P2.1); collection limited to stated purposes with consent-first where required (P3.1-3.2); use only for identified purposes, retention as committed, secure disposal (P4.1-4.3); verified access + correction fulfilment (P5.1-5.2); disclosure consent/records, vendor privacy+breach terms, breach notification to people/regulators, disclosure accounting (P6.1-6.7); accuracy/quality (P7.1); inquiries/complaints handling + monitoring (P8.1).

Type II mechanics to self-test: auditor samples evidence across the window (early/mid/late); controls implemented mid-window have no history for earlier months — categories added late appear fully only next period. Report anatomy (know what your CPA will write): §1 auditor opinion, §2 management assertion (your signed claim — never assert beyond evidence), §3 system description (boundary, controls, CUECs, subservice orgs), §4 tests of controls + results/exceptions, §5 other info. Exceptions with management responses are survivable; undisclosed gaps discovered by sampling are not.

## Phase 3 — Cross-framework mapping (evidence reuse)

Build one control matrix (template, Appendix D) with columns: Control ID | PCI req(s) | SOC criteria | Owner | Frequency | Evidence artefact | Last sampled | Status. High-reuse clusters: access/MFA/reviews (PCI 7/8 ↔ CC6); logging/monitoring (10 ↔ CC6/CC7); patching/scanning/pen tests (6/11 ↔ CC7); secure SDLC/change (6 ↔ CC8); vendor mgmt (12 ↔ CC9); incident response (12 ↔ CC7.4); encryption/transit (3/4 ↔ CC6.7/C1); backups/recovery (SOC A1, no PCI twin). Dedupe evidence collection; never let one artefact double-count for two different frequencies.

## Phase 4 — Technical probe catalogue (run what applies; record PASS/SKIP/FAIL)

1. **Secrets & defaults:** grep repo+IaC+CI for default creds, committed keys, dev-only secrets reachable in prod, debug endpoints, unauthenticated admin/demo routes in shipped builds; startup must fail closed on known defaults outside explicit demo modes.
2. **Authn/authz:** route/tool inventory → authn+authz matrix; IDOR cross-tenant tests; token attacks (alg confusion, audience/expiry, replay, bound-token bypass via alternate token classes); session storage (httpOnly/Secure/SameSite where cookies used; token-in-storage risk assessed).
3. **Money/data integrity (if payments):** transaction binding to actor+counterparty+amount+currency at every layer; currency-consistent arithmetic everywhere amounts are compared/summed/fee'd; fail-closed on unknown attributes (categories, prices); concurrency (check-then-act races, TOCTOU spend), idempotency across timeout+retry+restart for every connector, post-commit failure handling that cannot resurrect a completed payment; signed webhooks (HMAC over timestamp+body, constant-time compare, replay window+dedupe covering mutable headers).
4. **Outbound fetch/SSRF:** user-influenced URLs allowlisted; DNS resolved and private/reserved/link-local answers refused at connect time (IP pinning or filtering agent); redirects controlled; webhook delivery re-validated at send time, not only registration.
5. **Platform hardening:** TLS config scan, security headers, CORS (no wildcard-with-credentials; token routes assessed honestly), body-size limits before parsing/auth on raw-body endpoints, batch/loop bounds on unauthenticated endpoints, shared (not per-process) rate limiting for money/auth endpoints, proxy-trust only from explicit allowlisted proxy IPs.
6. **Logging/data hygiene:** seed events → verify logs+alerts; log scrubbing for PAN/secrets/PII; log retention+immutability; state persistence across restart for security-relevant state (revocations, pauses, closed transactions, release gates) — in-memory-only security state is a finding unless proven ephemeral-safe.
7. **Supply chain & SDLC:** lockfiles committed, dependency audits in CI, pinned actions/images, signed artefacts where feasible, secrets scanning, branch protection/review evidence, environment separation (prod data never in test).
8. **Crypto & keys:** encryption at rest/in transit verified in config (not assumed), key location/rotation/custody documented, sealing/encryption keys from environment/KMS with startup refusal on known defaults, key-compromise rotation runbook.

## Phase 5 — Audit execution workflow

1. Charter: tier (above), frameworks+versions, entities/channels, period (PCI assessment date; SOC 2 observation window), exclusions with justification.
2. Inventory + data flows + vendor list (Phase 0 artefacts) — freeze a scope version; changes after freeze trigger re-scope notes.
3. Control matrix drafted (Appendix D template) with owners and frequencies. Frequencies needing justification get a targeted risk analysis each (PCI 12.3.1).
4. Gap assessment per requirement/criterion (Phases 1-2): evidence inspected, probes run, gaps ranked Critical (direct CHD/money/auth exposure or forged-evidence risk) / High (required control absent) / Medium (control partial or unevidenced) / Low (hardening/documentation).
5. Remediation plan: owner + date per gap; evidence-collection begins only after implementation (Type II clock honesty).
6. Dry-run sampling (T3; light version in T2): pretend to be the auditor — pull random samples from early/mid/late window; verify each artefact reproduces without the author's help (open the ticket/log/config cold, follow the trail end-to-end); deliberately sample the boring months and the person who was on leave; fix sampling failures (missing tickets, undated reviews, approver = implementer with no compensating record) before engaging the firm. Log every sample attempted, not only successes.
7. Formal route: PCI → confirm SAQ eligibility with acquirer in writing, complete SAQ/AoC or engage QSA for ROC; schedule ASV scans (quarterly + post-change), pen tests (annual + post-change, segmentation if claimed). SOC 2 → engage independent CPA (licence + SSAE 18; readiness platform ≠ auditor), agree criteria version, period, CUECs/subservice treatment; expect §1-§5 report with possible exceptions + management responses.
8. Continuous: quarterly scans, access reviews, scope re-confirmation (PCI 12.5.2; service providers 6-monthly), annual pen test/policy/risk reviews, bridge letters for vendor reports, change-triggered re-tests. Calendar every recurring duty from the TRA matrix — missed cadence is the most common silent failure.

## Phase 6 — Report format

Write to a dated folder beside the project (`<project>-audit-YYYY-MM-DD/` or the project's docs convention) with `SUMMARY.md` (one-line ranked findings + readiness verdict per framework: Ready / Ready-with-exceptions / Not ready) and `REPORT.md`. Per finding: ID, severity, mapped requirement(s)/criteria, file:line or artefact, problem, concrete failure scenario, evidence seen, confidence (proven/suspicious/latent), recommended fix class. Close with: tier used, scope statement + version rulings, control-evidence table, test execution log (exact commands, PASS/SKIP/FAIL counts — skips named with missing service), remediation order, and the attestation disclaimer. Read-only unless the user asks for fixes; never edit `.env`/secrets.

## Appendix A — Project-specific probes
Derive from the project's own history (prior audit reports, incident records, architecture docs). Generic payment-flow probes live in Phase 4 §3; add project facts (connectors, state stores, release gates, demo surfaces) as dated probes with file:line, and re-run them after every fix wave to prove closure rather than trusting fix notes.

## Appendix B — Primary sources (re-verify versions each audit)
- PCI SSC Document Library — PCI DSS v4.0.1, SAQ Instructions & Guidelines (current rev), QRG, Prioritised Approach, Payment Page Security supplement: https://www.pcisecuritystandards.org/document_library/
- PCI SSC: QSA/ASV directories, validation programmes via acquirer/brands (confirm SAQ eligibility + level before filing).
- AICPA & CIMA — TSP Section 100, 2017 Trust Services Criteria with revised points of focus (2022): https://aicpa.org/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022
- AICPA SOC 2 guide / SSAE 18 for report anatomy and engagement terms; confirm any proposed criteria revision status with the engaged CPA firm.
- OWASP ASVS/WSTG and CIS Benchmarks as testing-depth references (not substitutes for the standards above).

## Appendix C — Common failure patterns (check explicitly)
Scope creep via forgotten test/demo/debug systems · checkout changes silently upgrading SAQ A→A-EP/D · stopping scans/pen-tests after first pass · partial-period evidence claimed as full-window · segmentation asserted, never tested · shared/default/service accounts, MFA gaps on admin paths · logs missing/late/unreviewed/over-retained with PII · critical patches ageing past SLA · vendor SOC/PCI reports expired with no bridge letter · owner-operator approving own changes with no compensating review · in-memory security state lost on restart/deploy · demo secrets/default keys reachable in production builds · idempotency that works on success paths only.

## Appendix D — Fillable evidence templates (copy per control; keep dated)

**D1 Control matrix (CSV header):**
`control_id,title,owner,frequency,implementation,evidence_artefact,evidence_location,first_operating_date,last_sampled,result_PFS,PCI_reqs,SOC_criteria,notes`
Example rows:
- `AC-01,Quarterly user-access review,Head of Eng,Quarterly,IdP access-list export reviewed+signed,access-review-2026Q3.pdf,/evidence/ac/,2026-01-15,2026-10-02,PASS,PCI 7.2.4/8.2; SOC CC6.1/CC6.3,`
- `LG-01,Daily critical-log review,On-call lead,Daily,SIEM queue cleared daily,log-review-log.csv,/evidence/logs/,2026-02-01,2026-10-01,GAP: 2026-08 missing,PCI 10.4.2; SOC CC7.2,`

**D2 Targeted Risk Analysis (PCI 12.3.1/12.3.2) one-pager fields:** requirement + chosen frequency/custom control → objective it must meet → threats/assets → options considered → chosen risk rationale (likelihood×impact, compensating controls) → review date (≤12 mo) → approver signature/date.

**D3 Risk register row:** `risk_id,date_identified,description,assets,threats,likelihood,impact,inherent_rating,controls,treatment(owner+date),residual_rating,review_date,status`. SOC 2 CC3/CC9 auditors sample this — keep reviews dated, not just creation.

**D4 Access review evidence pack:** reviewer (≠ account owner), date, population source (IdP export, not hand-typed), accounts reviewed/removed with tickets, exceptions + remediation dates. Provisioning/deprovisioning: sample joiner/mover/leaver tickets end-to-end with timestamps vs SLA.

**D5 Incident-response tabletop script (30-45 min):** scenario card (e.g. "payment-page script changed without inventory entry" / "IdP admin token suspected stolen" / "processor webhook storm of forged events") → injects at T+0/15/30 → expected artefacts: declaration, containment actions, log preservation, customer/regulator notification decision (PCI: acquirer/brand notification duties; SOC/privacy: contract+law timers), postmortem filed ≤ agreed days. Record attendees, decisions, gaps → tickets. A plan never exercised = High gap.

**D6 Evidence index:** `artefact_id,title,control_ids,period_or_date,location/hash,collector,collected_date`. Hash files (SHA-256) at collection so later substitution is detectable; auditors love this, forgers hate it.

**D7 Sampling log (dry run):** `date,control_id,sample_period,artefact_opened_cold Y/N,trail_reproduced Y/N,gap_found,fix_ticket`. Attempt failures count as findings — log them.
