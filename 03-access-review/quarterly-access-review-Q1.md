# Quarterly User Access Review — Q1 (Northwind Systems)

**Reviewer:** IT Security
**Period covered:** Q1
**Systems reviewed:** Identity Provider (IdP), VPN, Physical Access (badge database)
**Related risks:** R-01, R-02, R-04, R-07

## 1. Objective

Confirm that every active account and badge maps to a current employee or an approved,
owned service account, and that access levels remain appropriate to role. Remediate any
exceptions and record evidence.

## 2. Method

1. Exported active account lists from the IdP and VPN, and the active badge list.
2. Reconciled each entry against the HR active-employee roster.
3. Flagged: accounts with no matching employee (orphaned), terminated staff with active
   access, mismatches between badge status and logical-account status, and privileged or
   service accounts without a named owner.
4. Logged each finding, assigned an owner, and tracked remediation to closure.

## 3. Findings

| Finding ID | Description | System | Severity | Related Risk | Status | Remediation |
|------------|-------------|--------|----------|--------------|--------|-------------|
| F-01 | 3 IdP accounts belong to employees who left last quarter (still enabled) | IdP | High | R-01 | Closed | Accounts disabled; exit tickets corrected |
| F-02 | 1 former employee's badge still active | Badge DB | High | R-02 | Closed | Badge deactivated; JML L3 gap addressed |
| F-03 | 2 service accounts with no named owner | IdP | Medium | R-07 | Closed | Owners assigned; added to service-account inventory |
| F-04 | 5 users retain access to an app no longer used in their role | IdP | Medium | R-04 | Closed | Access removed after manager confirmation |
| F-05 | 1 VPN account active for a contractor whose engagement ended | VPN | High | R-01 | Closed | Account disabled |
| F-06 | Badge active but IdP account disabled for 1 user (status mismatch) | Converged | Low | R-05 | Closed | Confirmed genuine leaver; badge deactivated |

## 4. Root-cause themes

- **Offboarding gaps (F-01, F-02, F-05):** Leaver SLA (JML L2/L3) was missed for exits
  processed near quarter-end. Action: add a weekly reconciliation between HR exits and
  disabled accounts, rather than relying only on per-ticket action.
- **Privilege creep (F-04):** Mover step (M3) not consistently removing obsolete access.
  Action: reinforce "remove old access" as a mandatory Mover sub-step.
- **Service-account hygiene (F-03):** No prior ownership requirement. Action: service-account
  inventory now reviewed each quarter.

## 5. Outcome

All 6 findings remediated and closed within the review cycle. Two process improvements
(weekly offboarding reconciliation; Mover access-removal enforcement) were fed back into
the JML procedure.

## 6. Sign-off

*This quarterly access review was completed by IT Security. All identified findings were
remediated and verified before closure, and the resulting process improvements were
recorded in the JML procedure. The next review is scheduled for the following quarter.*
