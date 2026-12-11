# Phishing Email Analysis and Threat Investigation

## 1. Project Overview:
This project focuses on the investigation of a suspicious email to identify potential phishing indicators and understand the techniques that may be used in email-based attacks.

The investigation involves examining email headers, analyzing suspicious URLs and IP addresses, reviewing email authentication results, identifying Indicators of Compromise (IOCs), and preparing a structured threat investigation report.

## 2. Investigation Objective:
The main objectives of this project are:
- Analyze suspicious email content and sender information.
- Examine email headers and authentication mechanisms.
- Investigate suspicious URLs and associated domains.
- Review IP address information and relevant network indicators.
- Identify and document potential Indicators of Compromise.
- Assess the potential threat level based on collected evidence.
- Recommend appropriate security measures.

## 3. Case Information:
| Field | Details |
|---|---|
| Case ID | PHISH-001 |
| Email Subject | CLIENTE PRIME - BRADESCO LIVELO |
| Claimed Brand | Banco Bradesco / Livelo |
| Investigation Type | Phishing Email Investigation |
| Investigation Status | In Progress |

## 4. Tools and Technologies:
- VirusTotal – URL and IP reputation analysis.
- URLScan.io – Website behavior and URL investigation.
- Email Header Analysis – Sender and authentication examination.
- GitHub – Investigation documentation and evidence management.

## 5. Investigation Methodology:
The investigation follows these stages:
1. Email Content Analysis
2. Email Header Analysis
3. URL and Domain Investigation
4. IP Address Investigation
5. IOC Identification
6. Threat Assessment
7. Final Investigation Report

## 6. Preliminary Findings:
The selected email contains a message claiming that Livelo reward points are about to expire, creating a sense of urgency for the recipient.
The email contains a destination domain that is unrelated to the claimed brand:

`hxxps://blog1seguimentmydomaine2bra[.]me/`

The initial VirusTotal investigation reported a detection ratio of 0/93. A Joe Sandbox community report returned an UNKNOWN verdict with a score of 3/100.
These results do not establish that the URL is safe or malicious. Further investigation and evidence correlation are required.

## 7. Repository Structure:
- `Samples/` – Sanitized email sample.
- `Analysis/` – Individual investigation findings.
- `Evidence/` – Screenshots and supporting evidence.
- `IOCs/` – Indicators of Compromise register.
- `Reports/` – Final investigation report.

## 8. Investigation Status:
This project is being completed as a practical cybersecurity investigation. Findings will be updated as additional evidence is collected and verified.

## 9. Disclaimer:
This project is intended for educational and defensive cybersecurity purposes. Suspicious URLs are documented in defanged format to reduce the risk of accidental access. No claim of malicious activity is made without supporting evidence.
