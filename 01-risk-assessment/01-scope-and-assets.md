# Scope and Asset Inventory — Northwind Systems Access Control

## 1. Purpose

Define the boundary of this risk assessment and identify the assets that make up
Northwind Systems' converged (physical + logical) access-control environment.

## 2. Scope

**In scope:**
- Physical access control system (badge readers, door controllers, badge database)
- Identity provider (IdP) and single sign-on
- VPN / remote access gateway
- Privileged accounts (domain admins, IdP admins, physical-access-system admins)
- The Joiner–Mover–Leaver (JML) process that governs all of the above

**Out of scope:**
- Application-layer vulnerabilities inside individual business apps
- Endpoint malware defense (covered by a separate program)
- Physical security beyond access control (e.g., CCTV, guarding)

## 3. Asset Inventory

| ID | Asset | Type | Owner | Confidentiality | Integrity | Availability |
|----|-------|------|-------|-----------------|-----------|--------------|
| A-01 | Badge database (cardholders, access levels) | Data | Facilities | High | High | Medium |
| A-02 | Door controllers / badge readers | Physical/OT | Facilities | Low | High | High |
| A-03 | Identity provider (IdP) | System | IT Security | High | High | High |
| A-04 | VPN gateway | System | IT Security | High | High | High |
| A-05 | Privileged account credentials | Credential | IT Security | High | High | Medium |
| A-06 | Authentication logs (IdP, VPN) | Data | IT Security | Medium | High | Medium |
| A-07 | Physical access logs (badge in/out) | Data | Facilities | Medium | High | Medium |
| A-08 | JML process records (onboarding/offboarding tickets) | Data | HR / IT | Medium | High | Low |

> CIA ratings use a simple High / Medium / Low scale. Rationale for each is captured in
> the risk register where the asset drives a specific risk.

## 4. Notes

The two log assets (A-06 authentication logs, A-07 physical access logs) are the
foundation of the detection work in `04-detections/`. Correlating them is what makes
this a *converged* program rather than two separate access-control reviews.
