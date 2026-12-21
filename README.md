# PCI DSS + SOC 2 Self-Audit Skill

An agent skill for honest **readiness** self-audits against PCI DSS and SOC 2 Type II on any
software or service project — tiered from a quick scan (hours) to a pre-attestation dry run
(days), with the evidence discipline an assessor (QSA) or CPA firm will actually test.

**This skill never certifies anything.** PCI validation is a SAQ + Attestation of Compliance
submitted via your acquirer, or a Report on Compliance by a QSA. SOC 2 examinations are
performed only by an independent licensed CPA firm under SSAE 18. This skill prepares you to
pass those engagements; it does not replace them.

## What it does

- **Phase 0 — scope first:** per-channel SAQ decision tree (PCI), scope/segmentation
  confirmation (Req 12.5.2), SOC 2 category selection (Security / Availability / Processing
  Integrity / Confidentiality / Privacy) and boundary/subservice/CUEC documentation.
- **Phase 1 — PCI DSS v4.0.1:** all 12 requirements with technical probes (secrets/defaults,
  stored-CHD negatives, TLS, patching SLAs, logging retention, scans and pen tests).
- **Phase 2 — SOC 2 (2017 TSC, revised points of focus 2022):** CC1–CC9 plus A1, PI1, C1 and
  P1–P8, with the evidence a CPA samples across the observation window.
- **Phase 3 — one control matrix** mapping PCI ↔ SOC so evidence is collected once and reused.
- **Phase 4 — probe catalogue:** authn/authz & IDOR, money/data integrity (idempotency across
  timeouts, retries, restarts), SSRF, platform hardening, log hygiene, supply chain, crypto/keys.
- **Phase 5 — execution workflow:** charter → inventory → matrix → ranked gaps → auditor-style
  sampling dry run → formal QSA/CPA route → continuous cadence calendar.
- **Phase 6 — report format:** dated `SUMMARY.md` + `REPORT.md` with per-finding severity,
  requirement/criteria mapping, evidence, and PASS / SKIP / FAIL discipline (a skip is never
  reported as a pass).

Re-verify standard versions at the start of every audit (SKILL.md Appendix B). As researched in
Dec 2026: PCI DSS v4.0.1 is the only active version; SOC 2 uses the 2017 Trust Services
Criteria with revised points of focus (2022) — confirm the engagement version with your CPA.

## Install

Clone this repo into your agent's skills directory under the name `pci-soc2-self-audit`:

```bash
# OpenCode / generic agents
git clone https://github.com/diwakar2210/pci-soc2-self-audit ~/.config/opencode/skills/pci-soc2-self-audit

# Muse / compatible agents
git clone https://github.com/diwakar2210/pci-soc2-self-audit ~/.agents/skills/pci-soc2-self-audit
```

Or copy `SKILL.md` (and optionally `templates/`) into an existing skills folder.
Invoke it by asking for a PCI DSS / SOC 2 readiness audit or self-audit on a project, and pick a
tier: **T1 Quick scan**, **T2 Readiness audit** (default), or **T3 Pre-attestation dry run**.

## Structure

```
pci-soc2-self-audit/
├── SKILL.md                  # the skill (frontmatter + full audit method, Phases 0–6, Appendices A–D)
├── templates/                # fillable evidence templates extracted from Appendix D
│   ├── control-matrix.csv        # D1 — one row per control (PCI ↔ SOC mapping)
│   ├── targeted-risk-analysis.md # D2 — PCI 12.3.1/12.3.2 one-pager
│   ├── risk-register.csv         # D3 — SOC 2 CC3/CC9 risk register
│   ├── access-review-pack.md     # D4 — access review + joiner/mover/leaver evidence pack
│   ├── incident-tabletop.md      # D5 — 30–45 min tabletop exercise script
│   ├── evidence-index.csv        # D6 — artefact index with SHA-256 hashes
│   └── sampling-log.csv          # D7 — dry-run sampling log (attempt failures count as findings)
├── README.md
└── LICENSE
```

## Evidence doctrine (the short version)

- A control counts only with **operating evidence dated across the period** — a policy alone
  never passes. Hierarchy: system-generated logs > tool exports > screenshots > attestations.
- Backdated evidence is a Critical integrity failure.
- Every control: `intended → implemented → dated artefact/sample → tested → result/gap`.
- Distinguish **PASS** (tested, evidence seen), **SKIP** (unavailable — named, never passed),
  **FAIL/GAP** (tested, missing or broken).

## License

MIT — see `LICENSE`. Use freely; the hard limits in `SKILL.md` are part of the method, not
legal boilerplate: confirm your validation route with your acquirer, and engage a QSA/CPA for
any formal attestation.
