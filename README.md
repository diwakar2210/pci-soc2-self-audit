# PCI DSS + SOC 2 Self-Audit Skills

Two agent skills for honest **readiness** self-audits — one per framework — kept in one repo
because they share an evidence doctrine, a probe catalogue and templates, while their scopes,
controls and formal routes differ.

**Neither skill certifies anything.** PCI validation is a SAQ + Attestation of Compliance
submitted via your acquirer, or a Report on Compliance by a QSA. SOC 2 examinations are
performed only by an independent licensed CPA firm under SSAE 18. These skills prepare you to
pass those engagements; they do not replace them.

| Skill | Covers | Formal route it prepares you for |
|---|---|---|
| [`skills/pci-dss-self-audit`](skills/pci-dss-self-audit/SKILL.md) | PCI DSS **v4.0.1**: per-channel SAQ decision tree, scope/segmentation confirmation (Req 12.5.2), all 12 requirements with technical probes | SAQ + AoC via acquirer, or ROC by a QSA; ASV scans; pen tests |
| [`skills/soc2-self-audit`](skills/soc2-self-audit/SKILL.md) | SOC 2: category selection (Security / Availability / Processing Integrity / Confidentiality / Privacy), boundary, subservice orgs & CUECs, CC1–CC9 + A1/PI1/C1/P1–P8 across an observation window | Type II examination by an independent CPA firm (§1–§5 report) |

Both skills share: audit tiers (T1 Quick scan → T2 Readiness audit → T3 Pre-attestation dry
run), the evidence doctrine (operating evidence dated across the period; PASS / SKIP / FAIL —
a skip is never a pass), the technical probe catalogue, a cross-framework control matrix for
evidence reuse, auditor-style sampling, and the fillable templates in each skill's
`templates/` folder. Run one skill per framework, or both and merge the two control matrices
(the templates are identical by design so the merged matrix dedupes cleanly).

Re-verify standard versions at the start of every audit (each SKILL.md, Appendix B). As
researched in Dec 2026: PCI DSS v4.0.1 is the only active version; SOC 2 uses the 2017 Trust
Services Criteria with revised points of focus (2022) — confirm the engagement criteria
version with your CPA.

## Install

Copy (or clone) the folder for the skill you want into your agent's skills directory:

```bash
# OpenCode / generic agents — PCI only
git clone --depth 1 https://github.com/diwakar2210/pci-soc2-self-audit /tmp/pci-soc2-skills
cp -R /tmp/pci-soc2-skills/skills/pci-dss-self-audit ~/.config/opencode/skills/

# Muse / compatible agents — SOC 2 only
cp -R /tmp/pci-soc2-skills/skills/soc2-self-audit ~/.agents/skills/
```

Each skill folder is self-contained (`SKILL.md` + `templates/`), so a single-folder copy is a
complete install. Invoke by asking for a PCI DSS readiness audit or a SOC 2 readiness audit,
then pick a tier: **T1 Quick scan**, **T2 Readiness audit** (default), **T3 Pre-attestation dry run**.

## Structure

```
pci-soc2-self-audit/
├── README.md
├── LICENSE
├── skills/
│   ├── pci-dss-self-audit/
│   │   ├── SKILL.md        # Phase 0 (SAQ tree, scope) · Phase 1 (R1–R12) · probes · workflow · Appendices A–D
│   │   └── templates/      # control matrix, TRA one-pager, risk register, access-review pack,
│   │                       # incident tabletop, evidence index (hashed), sampling log
│   └── soc2-self-audit/
│       ├── SKILL.md        # Phase 0 (categories/boundary) · Phase 2 (CC/A/PI/C/P) · probes · workflow · Appendices A–D
│       └── templates/      # identical copies — deliberately, so one skill installs alone
└── .gitignore
```

## License

MIT — see `LICENSE`. The hard limits stated at the top of each `SKILL.md` are part of the
method, not legal boilerplate: confirm your validation route with your acquirer, and engage a
QSA/CPA for any formal attestation.
