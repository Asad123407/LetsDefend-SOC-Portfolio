# Investigation Report: Unauthorized Cloud Region Access Attempt (SOC325)

## 1. Alert Overview
- **Platform:** LetsDefend
- **Alert / ticket:** SOC325 — Unauthorized Cloud Region Access Attempt
- **Event ID:** 303
- **Alert timestamp:** 2024-09-24 08:21:15 UTC+03:00
- **Severity:** Low
- **Alert category:** Web Attack
- **Difficulty:** Easy
- **Final verdict in lab:** True Positive
- **Endpoint action:** Blocked
- **Investigation completed:** 2026-12-25

## 2. Initial Assessment
The alert was triggered by repeated access attempts associated with a cloud region configured as unauthorized, unused, or unsupported. The lab description states that the activity originated from an IP address geolocated to India.

The security concern was access to a cloud-hosted target from a region that was not permitted by the environment's policy.

## 3. Evidence Collected

| Field | Observed value |
|---|---|
| Source IP | `134.209.145.73` |
| Destination IP | `52.15.206.21` |
| Username | `test@letsdefend.io` |
| Request | `POST /accounts/login HTTP/1.1` |
| HTTP status | `403` |
| Endpoint operating system | Ubuntu 20.04.02 |
| Device action | Blocked |
| Alert severity | Low |
| Lab verdict | True Positive |

The lab explanation associates the source traffic with India. The HTTP 403 response indicates that the login request was forbidden; it does not, by itself, prove that authentication succeeded.

## 4. Investigation
1. Reviewed the SOC325 alert and its triggering condition.
2. Identified the source and destination IP addresses and the account involved.
3. Checked the endpoint information for destination IP `52.15.206.21`; the lab identified the operating system as Ubuntu 20.04.02.
4. Reviewed the login request: `POST /accounts/login`, which returned HTTP 403.
5. Checked the device response and confirmed that the action was recorded as **Blocked**.
6. Used the lab's investigation channels and playbook to reach the final classification.

## 5. Findings
- The activity matched the alert condition for access attempts from a cloud region configured as unauthorized/unused/unsupported.
- The login request returned HTTP 403.
- The endpoint/device action was recorded as Blocked.
- The LetsDefend lab classified the alert as a **True Positive**.

**Evidence limitation:** The supplied case summary does not include the raw authentication logs, the exact number of requests, or independent IP-geolocation results. These details should not be inferred beyond what the lab report states.

## 6. Verdict
**True Positive (as classified by the LetsDefend lab).**

The observed activity matched the configured unauthorized-region access rule. The 403 response and blocked device action are consistent with access being denied. The available summary does not establish that the account was successfully compromised.

## 7. MITRE ATT&CK
The lab associated the case with the following technique IDs:
- `T1586`
- `T1078`
- `T1133`
- `T1535` — Unused/Unsupported Cloud Regions

These are reproduced as provided by the lab; the mapping has not been independently validated in this report.

## 8. Recommended Actions
- Review cloud access policies and confirm that unused or unsupported regions are restricted.
- Correlate the source IP and account activity with authentication logs across the relevant time window.
- Check for successful logins or subsequent suspicious activity involving the account.
- Review whether similar requests originated from other IP addresses or accounts.
- Preserve relevant logs and escalate if evidence of successful access or account compromise is found.

These are recommendations; the case summary only confirms that the device action was Blocked.

## 9. Lessons Learned
- A cloud-region policy violation can generate a useful security alert even when the login request is denied.
- HTTP 403 means the request was forbidden; it should not be treated as proof of a successful login.
- Endpoint context, source/destination details, authentication events, and response actions should be correlated before closing an alert.
- A True Positive alert does not automatically mean that a compromise succeeded.

## 10. References
- LetsDefend alert: SOC325 — Unauthorized Cloud Region Access Attempt
- [Official lab security report](https://download.cyberlearn.academy/download/download?url=https://files-ld.s3.us-east-2.amazonaws.com/Alert-Reports/277ef695-e75d-4501-bd81-3073a9356df1-unauthorized-cloud-region-access-attempt.pdf)
- MITRE ATT&CK technique references listed in the lab: T1586, T1078, T1133, T1535

---
**Portfolio note:** This is a guided training-lab investigation. The report documents the evidence and conclusions available in the lab summary; it does not claim independent analysis of raw logs or a live cloud environment.
