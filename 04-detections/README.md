# Detection Rules

These are **Sigma rules** — a vendor-neutral, YAML-based format for describing log
detections. A Sigma rule states *what pattern to look for* in log data; it can then be
converted to the query language of a specific SIEM (Splunk, Microsoft Sentinel, Elastic,
Wazuh) using the open-source `sigma` converter. Writing detections in Sigma keeps them
portable and readable, and demonstrates detection logic without being tied to one product.

## Rules in this folder

| File | Detects | Related Risk |
|------|---------|--------------|
| `01-vpn-brute-force.yml` | High volume of failed VPN/IdP logins from one source (brute force / password spray) | R-06 |
| `02-terminated-account-login.yml` | Successful login by an account that should be disabled | R-01 |
| `03-off-hours-privileged-access.yml` | Privileged account activity outside business hours | R-09 |
| `04-badge-login-mismatch.yml` | Logical login from inside the building with no corresponding badge entry (converged rule) | R-05, R-10 |

## How these fit the program

Each rule maps back to a **detective control** in the risk register (`01-risk-assessment/`)
and, when it fires, produces an **incident write-up** in `05-incidents/`. The fourth rule
is the converged one: it only works because both authentication logs and physical badge
logs are collected and correlated, which is the core idea of this project.

## Note on field names

Sigma rules reference log field names (e.g., `EventID`, `LogonType`). Field names vary by
log source; each rule includes a `logsource` block and comments indicating the assumed
source. In a real deployment these are tuned to the organization's actual log schema.
