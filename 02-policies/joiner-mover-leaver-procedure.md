# Joiner–Mover–Leaver (JML) Procedure — Northwind Systems

**Owner:** IT Security (with HR and Facilities)
**Supports:** Access Control Policy §3.4
**Version:** 1.0

## Purpose

Provide a repeatable, auditable process for provisioning, changing, and revoking both
logical and physical access as people join, move within, or leave Northwind Systems.

## Roles

- **HR** — system of record for employment status; raises JML tickets.
- **IT Security** — provisions/deprovisions logical access.
- **Facilities** — issues/deactivates badges.
- **Manager** — approves access appropriate to the role.

---

## Joiner

| Step | Action | Owner | SLA |
|------|--------|-------|-----|
| J1 | HR raises onboarding ticket with start date and role | HR | Before start date |
| J2 | Manager approves role-based access template | Manager | Before start date |
| J3 | IT Security provisions accounts, MFA enrollment scheduled | IT Security | By start date |
| J4 | Facilities issues badge with role-based door access | Facilities | By start date |
| J5 | Access recorded in access inventory | IT Security | Day 1 |

## Mover

| Step | Action | Owner | SLA |
|------|--------|-------|-----|
| M1 | HR raises role-change ticket | HR | On change |
| M2 | Manager defines new access; flags access to remove | Manager | 3 business days |
| M3 | IT Security re-baselines logical access (add new, remove old) | IT Security | 5 business days |
| M4 | Facilities updates badge door access | Facilities | 5 business days |

> **Mover is the most-skipped step in practice.** Old access is often left in place,
> creating privilege creep (Risk R-04). This procedure explicitly requires removal of
> obsolete access, not just addition of new access.

## Leaver

| Step | Action | Owner | SLA |
|------|--------|-------|-----|
| L1 | HR raises exit ticket with last working day | HR | On notice |
| L2 | IT Security disables logical accounts (IdP, VPN, apps) | IT Security | By end of exit date |
| L3 | Facilities deactivates badge | Facilities | By end of exit date |
| L4 | Privileged access and service-account ownership reassigned | IT Security | By end of exit date |
| L5 | Deprovisioning confirmed and evidenced in exit ticket | IT Security | 1 business day after exit |

## Evidence

Each JML event closes with a ticket containing timestamps and the responsible owner.
These tickets are the primary evidence sampled during the quarterly access review and
any external audit.

## Sign-off

*This procedure is operated jointly by HR, IT Security, and Facilities. Completion of
each JML event is evidenced by a closed ticket, and adherence to the SLAs above is
checked during the quarterly user access review.*
