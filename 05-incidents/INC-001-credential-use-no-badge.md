# Incident Report — INC-001

**Title:** On-premises login with no corresponding badge entry
**Detection source:** Sigma rule `04-badge-login-mismatch.yml`
**Severity:** High
**Status:** Closed
**Analyst:** IT Security (Tier 1 -> Tier 2)

## 1. Summary

The converged badge-vs-login detection fired for user `j.abara` at 03:12. The IdP
recorded a successful login tagged as originating from an internal (on-premises) network
zone, but the physical access system showed **no badge entry for that user that day**.
Given the off-hours timing and the physical/logical mismatch, this was triaged as
possible credential misuse.

## 2. Timeline

| Time | Event |
|------|-------|
| 03:12 | IdP: successful login for `j.abara`, source tagged internal zone |
| 03:12 | Correlation: no badge entry found for `j.abara` for the current day |
| 03:14 | Detection `04-badge-login-mismatch` fired; alert raised |
| 08:05 | Tier 1 triage began |
| 08:40 | Escalated to Tier 2 |
| 09:30 | Contained (session revoked, password reset, MFA re-enrolled) |
| 11:00 | Investigation concluded; incident closed |

## 3. Triage and Investigation

**Initial questions:**
- Was the user physically present? No badge entry recorded — no.
- Was the source truly internal? Reviewed VPN logs: the session used a VPN profile that
  places remote users in the internal zone. So "internal" was network-logical, not physical.
- Any other anomalies on the account? Checked recent auth history: one failed login from an
  unfamiliar geographic IP 40 minutes earlier, then the successful session.

**Assessment:** Credentials for `j.abara` were likely compromised and used remotely over
VPN, appearing internal. The account did not have phishing-resistant MFA at the time
(consistent with Risk R-03).

## 4. Containment and Remediation

- Revoked active sessions for the account.
- Reset the account password and enforced phishing-resistant MFA enrollment.
- Reviewed actions taken during the session — no sensitive data access or configuration
  change was found.
- Added the account's VPN profile to a watch condition for repeat correlation hits.

## 5. Root Cause and Follow-up

- **Root cause:** Compromised credentials + MFA not phishing-resistant on this account.
- **Systemic fix:** Accelerate the rollout of phishing-resistant MFA (treats R-03) and
  exclude known no-physical-presence accounts from the converged rule to cut false positives.
- **Detection tuning:** VPN-sourced sessions will be tagged distinctly from truly on-LAN
  sessions so this correlation is sharper next time.

## 6. Escalation Decision

Escalated from Tier 1 to Tier 2 because the alert combined three risk signals (off-hours,
physical/logical mismatch, prior failed login from an unfamiliar IP). Per the incident
process, any credible credential-compromise indicator on a real user account is escalated
rather than closed at Tier 1.

## 7. Sign-off

*This incident was triaged, contained, and closed by IT Security. No data exfiltration or
unauthorized change was identified. The follow-up actions (MFA acceleration and detection
tuning) were logged and assigned owners.*
