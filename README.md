# LetsDefend SOC Portfolio

A hands-on portfolio documenting my SOC analyst learning journey through LetsDefend labs, alert investigations, and incident analysis.

The repository is organized by **attack type and investigation area** so that each report is easy to find.

## Areas of investigation

| Category | Topics |
|---|---|
| [Web Attacks](Web-Attacks/README.md) | SQL injection, XSS, directory traversal |
| [Phishing](Phishing/README.md) | Email analysis, malicious URLs, credential theft |
| [Malware](Malware/README.md) | Suspicious files, malware-related alerts |
| [Network Attacks](Network-Attacks/README.md) | Brute force, port scanning, denial of service |
| [Account Compromise](Account-Compromise/README.md) | Unauthorized logins, account takeover |
| [Endpoint Threats](Endpoint-Threats/README.md) | Suspicious processes, persistence, endpoint alerts |
| [Cloud Attacks](Cloud-Attacks/README.md) | Suspicious cloud activity and identity events |
| [SOC Alert Triage](SOC-Alert-Triage/README.md) | Alert validation, prioritization, false-positive analysis |
| [Incident Response](Incident-Response/README.md) | Investigation, containment recommendations, lessons learned |

## Investigation workflow

For each case, I aim to document:

1. Alert overview and initial context
2. Evidence examined (logs, events, IPs, domains, hashes, and other relevant indicators)
3. Investigation steps and reasoning
4. Verdict: True Positive, False Positive, or inconclusive
5. Impact assessment and recommended next steps
6. Lessons learned

## Report template

Use the [Investigation Report Template](Reports/Investigation-Report-Template.md) for consistent documentation.

## Disclaimer

- This repository is for educational and portfolio purposes.
- All practical work is performed in authorized training environments, including LetsDefend.
- Reports will distinguish independent investigations from guided exercises or walkthrough-assisted work.
- No real organization or third-party system is targeted.

## Progress

This portfolio is a work in progress. Categories will be populated as I complete and document practical investigations.
