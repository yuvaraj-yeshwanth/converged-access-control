# Converged Access Control — Security & Compliance Program

An end-to-end GRC and detection project for a simulated mid-sized organization
("Northwind Systems") that operates both **physical access control** (badge readers,
door controllers) and **logical access control** (an identity provider and corporate
applications). The project treats physical and digital identity as one attack surface
and walks a single scenario through the full lifecycle: **risk -> control -> detection
-> evidence**.

## Why converged access control

Most access-control failures are not purely physical or purely digital — they happen
at the seam. A terminated employee whose badge is deactivated but whose VPN account is
still live. A privileged login from inside the building at 3 a.m. when no badge ever
entered the door. This project models that seam and shows how governance controls and
security monitoring reinforce each other.

## What's inside

| Folder | Contents |
|--------|----------|
| `01-risk-assessment/` | Scope, asset inventory, and a 5x5 risk register for the access-control environment |
| `02-policies/` | Access Control Policy and a Joiner–Mover–Leaver (JML) procedure |
| `03-access-review/` | A simulated quarterly user access review with findings and remediation tracking |
| `04-detections/` | Sigma detection rules for authentication and access abuse |
| `05-incidents/` | Incident triage write-ups produced when detections fire |
| `evidence/` | Supporting artifacts (sample logs, screenshots, exports) referenced by the other sections |

## Frameworks referenced

- **ISO/IEC 27001:2022** — Annex A controls, primarily A.5.15–A.5.18 (access control,
  identity management, authentication) and A.7.x (physical security)
- **NIST Cybersecurity Framework (CSF) 2.0** — Identify, Protect, Detect functions
- **NIST SP 800-53** — AC (Access Control) and AU (Audit and Accountability) families, referenced where relevant

## How to read this repo

1. Start with `01-risk-assessment/` to understand the environment and the top risks.
2. `02-policies/` shows the controls put in place to treat those risks.
3. `03-access-review/` is a point-in-time check that the controls are actually working.
4. `04-detections/` provides continuous monitoring for the risks that policy alone can't prevent.
5. `05-incidents/` shows what happens when a detection fires — triage, investigation, escalation.

## Scenario snapshot: Northwind Systems

- ~250 employees across a headquarters with badge-controlled entry
- Identity provider (IdP) for single sign-on to corporate apps
- VPN for remote access
- A small IT/security team responsible for both physical and logical access

---

### About the author

GRC Analyst | Information Security | Risk Assessment · Control Mapping · Audit Readiness | SOC 2 · GDPR · ISO 27001 |  ISO 27701 & 42001 Lead Auditor |
