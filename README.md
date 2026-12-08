# Phishing Incident Response Report

An incident report on an employee account compromise caused by a phishing email, written for my Web Security course at Cal State Fullerton (Spring 2025).

> **Note:** This is coursework. The company, employee names, and hostnames are anonymized or fictional.

**Report:** [Phishing-Incident-Report.pdf](Phishing-Incident-Report.pdf)

## Scenario

The IT help desk reported a suspicious email that appeared to come from an internal address. The email linked to an external credential-harvesting page. My task was to find out who clicked, whether credentials were captured, and how the attacker sent the messages.

## What I did

- Built a timeline from web proxy, SMTP, and mail gateway logs
- Mapped source IP addresses to the asset inventory to identify affected users
- Found that the phishing page was live about five hours before the mass email was sent
- Determined that six employees visited the link and four submitted credentials
- Confirmed the spoofed messages passed from an external host without SPF/DKIM enforcement
- Documented containment steps: blocking the domain, resetting passwords, invalidating sessions
- Estimated the cost of the incident, including investigation, remediation, training, and downtime
- Wrote recommendations with owners: DMARC `reject`, look-alike domain monitoring, and recurring phishing drills

## Skills demonstrated

Log analysis, incident timelines, root-cause analysis, phishing and email spoofing (SPF, DKIM, DMARC), containment and remediation, security awareness, and technical writing.

## Report structure

1. Executive summary
2. Background
3. Timeline
4. Findings
5. Actions taken
6. Financial impact
7. Lessons learned and recommendations

## Author

Kayden Vu - [kaydenvu.com](https://www.kaydenvu.com) - [LinkedIn](https://linkedin.com/in/kayden-vu)
