# Access Control Policy — Northwind Systems

**Document owner:** IT Security
**Version:** 1.0
**Status:** Approved
**Review cycle:** Annual

## 1. Purpose

To ensure that access to Northwind Systems' physical facilities, information systems,
and data is granted based on business need, follows the principle of least privilege,
and is revoked promptly when no longer required.

## 2. Scope

This policy applies to all employees, contractors, and service accounts, and covers
both physical access (facility entry) and logical access (systems, applications, and
data).

## 3. Policy Statements

### 3.1 Principle of Least Privilege
Access is granted only to the resources required for a person's role. Broad or
standing access is not permitted without documented justification and approval.

### 3.2 Identity and Authentication
- Every user has a unique, individually attributable account. Shared accounts are prohibited except for approved service accounts with a named owner.
- Multi-factor authentication (MFA) is required for remote access and for all privileged accounts. Phishing-resistant MFA is required for administrative access.

### 3.3 Physical Access
- Facility entry requires an individually issued badge. Badges are non-transferable.
- Physical access rights are tied to role and reviewed on the same cycle as logical access.

### 3.4 Joiner–Mover–Leaver (JML)
- **Joiner:** Access is provisioned from an approved request mapped to a role.
- **Mover:** On role change, access is re-baselined — new access granted, obsolete access removed.
- **Leaver:** Both logical and physical access are revoked no later than the employee's exit date. See the JML procedure for SLAs.

### 3.5 Privileged Access
- Privileged accounts are limited, individually owned, MFA-protected, and reviewed quarterly.
- Administrative activity is logged and monitored.

### 3.6 Access Review
- User access is recertified at least quarterly. Owners confirm each account's access is still appropriate; exceptions are remediated and tracked.

### 3.7 Logging and Monitoring
- Authentication events and physical access events are centrally collected, retained per the retention standard, and monitored for anomalies (see detection rules).

## 4. Roles and Responsibilities

| Role | Responsibility |
|------|----------------|
| IT Security | Owns logical access controls, MFA, monitoring, and access reviews |
| Facilities | Owns physical access, badge issuance/deactivation |
| HR | Triggers JML events (hire, role change, exit) |
| Managers | Approve access requests and confirm reviews for their reports |

## 5. Exceptions

Exceptions require documented business justification, risk owner approval, a
compensating control, and an expiry date. Exceptions are logged and reviewed at each
access-review cycle.

## 6. Enforcement

Non-compliance may result in revocation of access and, for staff, disciplinary action
consistent with HR policy.

## 7. Approval

| Role | Name | Date |
|------|------|------|
| CISO / Head of IT Security | J. Mensah | 2025-03-14 |
| Head of Facilities | R. Okafor | 2025-03-14 |
| HR Director | P. Sharma | 2025-03-14 |

*This policy was reviewed and approved by the named owners and is effective from the
approval date above. It will be reviewed annually or upon significant change to the
access-control environment.*
