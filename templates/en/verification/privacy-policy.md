# Privacy & Disclosure Classification Policy

> Classify every new file, outgoing resume, or abstracted public case against this 4-tier policy before saving or sharing.

## Four-tier privacy classification

| Tier | Label | Examples | Storage & sharing rule |
|------|-------|----------|------------------------|
| **L1** | Public | Published papers, granted patents, public talks, open-source work, anonymized methodology | Safe in repo and public-facing artifacts |
| **L2** | Targeted submission | Tailored resumes, cover letters, sanitized project impact, contact info (mask in repo if preferred) | Private repo only; share only with target employers or review panels |
| **L3** | Internal working notes | Comp floor/targets, recruiter/referral notes, unverified drafts, personality assessments, interview postmortems | Private repo only; **never send externally** or leak into outgoing artifacts |
| **L4** | High-sensitivity originals | Government IDs, contracts, pay slips/tax filings, appointment letters, confidential client data/code | **Never commit to Git**; keep in encrypted local/cloud storage and index only via path aliases in `verification/references.md` |

## Pre-export leak checks

- No local filesystem paths (e.g., `/Users/<name>/...`, `C:\Users\...`) or internal hostnames/IPs.
- No unauthorized client names, confidential quotes, or non-public revenue figures.
- No L3 draft markers (e.g., `TBD`, `unverified`, `internal only`) left in outgoing resume prose.
