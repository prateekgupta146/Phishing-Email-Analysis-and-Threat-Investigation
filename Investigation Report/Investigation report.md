# PHISH-994
# Phishing Email Analysis and Threat Investigation:
**Project Category:** Cybersecurity | Email Security | Threat Intelligence  
**Case ID:** PHISH-994  
**Investigation Type:** Phishing Email Investigation  
**Sample File:** sample-994.eml  
**Investigation Date:** 11 December 2026  
**Final Assessment:** Phishing – Highly Suspicious  
**Investigation Status:** Completed

---

# 1. Executive Summary:
This investigation focuses on analysing a suspicious email impersonating Brazil's Department of Traffic (DETRAN).
The email claims that the recipient has committed a serious traffic violation and that their National Driving Licence (CNH) is facing suspension. It uses official-looking government branding, legal warnings and a deadline to create urgency and encourage the recipient to click an embedded link.

The investigation was conducted in three main stages:
1. Email sample and header analysis.
2. URL investigation using VirusTotal and URLScan.io.
3. Correlation of findings and final investigation documentation.:
The VirusTotal investigation identified a detection ratio of 12 out of 93 security vendors. URLScan.io identified the destination hostname and hosting infrastructure but returned a 404 response and assigned no security classification.
After correlating the email characteristics, authentication information, suspicious URL structure and external scanning results, the message was assessed as a phishing attempt involving government organisation impersonation and social engineering.

# 2. Investigation Objectives:
The primary objectives of this investigation were:

- Analyse a suspicious email sample.
- Extract important email header information.
- Examine sender identity and authentication results.
- Identify suspicious URLs and phishing indicators.
- Investigate the extracted URL using VirusTotal.
- Examine website and network information using URLScan.io.
- Extract and organise Indicators of Compromise (IOCs).
- Correlate findings from multiple investigation sources.
- Prepare a final investigation report with security recommendations.

# 3. Sample Information:
| Parameter | Details |
|---|---|
| Case ID | PHISH-994 |
| Sample Filename | sample-994.eml |
| Sender Display Name | Alerta Detran |
| Sender Email | alerta@detran222958 |
| Recipient | phishing@pot |
| Claimed Organisation | DETRAN, Brazil |
| Email Language | Portuguese |
| Date | 24 September 2026 |
| Subject | Comunicado Oficial: Infração com pontuação grave em sua CNH. Código: 790216176 |
| Claimed Deadline | 27 September 2026 |
| Protocol Number | DT-785432-2026 |

# 4. Email Content Analysis:
The email presents itself as an official government notification regarding an alleged serious traffic violation.
It claims that the recipient's driving licence suspension has already started and warns about possible administrative consequences if the situation is not resolved before the specified deadline.
The email encourages the recipient to use a prominent button labelled:

**REGULARIZAR SITUAÇÃO DA CNH**
The message includes several pressure tactics, including:
- Threats of driving licence suspension.
- Warnings about additional legal consequences.
- A specified deadline for regularisation.
- Official-looking government branding.
- An embedded link presented as the solution to the alleged problem.

These characteristics are consistent with fear-based social engineering commonly used in phishing campaigns.

# 5. Email Header Analysis:
The original email headers were examined to identify sender information, message metadata and authentication results.

## 5.1 Extracted Header Information:
| Header Field | Observed Value |
|---|---|
| Sender | alerta@detran222958 |
| Recipient | phishing@pot |
| Sender IP | 64.176.163.108 |
| Message-ID | <1790213690.4543705.718886@detran222958> |
| Date | 24 September 2026 |
| SCL | 6 |

## 5.2 Email Authentication Results:
| Authentication | Result | Observation |
|---|---|---|
| SPF | TempError | DNS timeout during verification |
| DKIM | None | No DKIM signature identified |
| DMARC | None | No DMARC result available |

The available authentication results did not provide successful verification of the sender's claimed identity.
An SPF temporary error is not equivalent to an SPF failure. Similarly, the absence of DKIM and DMARC results does not independently establish malicious intent.
The receiving mail system also recorded an SCL value of 6 and Junk Email classification information.
**Header Analysis Assessment:** The sender identity could not be reliably authenticated through the available results, which increased the need for further investigation.

# 6. Suspicious URL Investigation:
The embedded URL was extracted from the email's call-to-action button.

## 6.1 URL Structure:
The original URL is intentionally not reproduced as a clickable link in this public report.

**Defanged URL:**
hxxps://www[.]google[.]com[.]br-pt-br779020436convitespremium@dete4-489991573399[.]southamerica-east1[.]run[.]app

**Actual Hostname:**
dete4-489991573399.southamerica-east1.run.app
The URL contains misleading text resembling a Google Brazil address before the @ symbol.
The actual hostname appears after the @ symbol and does not belong to the claimed DETRAN or gov.br organisation.
This mismatch is a significant phishing indicator.

# 7. VirusTotal Investigation:
**Tool Used:** VirusTotal  
**Investigation Type:** URL Reputation Analysis
The suspicious URL was submitted to VirusTotal to examine its reputation and identify security vendors that had flagged it.

## 7.1 Scan Results:
| Parameter | Result |
|---|---|
| Total Vendors | 93 |
| Vendors Flagging the URL | 12 |
| Detection Ratio | 12/93 |
| HTTP Status | 404 |
| Scan Status | Completed |

## 7.2 Analysis:
The detection ratio of 12/93 indicates that 12 security vendors flagged the submitted URL as malicious or phishing-related.
This represents a strong warning indicator and supports the suspicion raised during the email analysis.
The remaining vendors should not automatically be interpreted as confirming the URL is safe.
The HTTP 404 response indicates that the requested resource was not found during the observed analysis. It does not establish that the URL is harmless.

## 7.3 VirusTotal Evidence:
**Evidence Filename:** PHISH-994_VirusTotal_URL_Scan.png

The screenshot records the Virus Total analysis results and detection information.

# 8. URLScan.io Investigation:
**Tool Used:** URLScan.io  
**Investigation Type:** Website and Network Behaviour Analysis

The same suspicious URL was submitted to URLScan.io to examine its destination infrastructure and observed website behaviour.

**Report Link:**
https://urlscan.io/result/01a26598-6e64-72c6-ada2-75a254d19943/

## 8.1 Scan Results:
| Parameter | Observed Result |
|---|---|
| Verdict | No classification |
| Page Title | 404 Page not found |
| Effective Hostname | dete4-489991573399.southamerica-east1.run.app |
| Destination IP | 2600:1901:81d5:200:: |
| Hosting Provider | Google Cloud Platform |
| Server Location | United States |
| HTTP Requests | 2 |
| Domains Contacted | 1 |
| IP Addresses Contacted | 1 |
| Outgoing Links | 0 |
| Cookies | 0 |
| Protocol | HTTP/2 |
| HTTPS | Yes |

## 8.2 Website Behaviour:
The scanned website returned a 404 Page Not Found response.
Two HTTP transactions were recorded, including a primary website request and a favicon request.
No outgoing links or cookies were recorded during the observed scan.
No redirect chain was listed in the report.
These findings provide limited information about website behaviour because the requested page was unavailable during the scan.

## 8.3 Hosting Infrastructure:
The report identified the destination IP address as:
2600:1901:81d5:200::
The hostname uses a Google Cloud `run.app` subdomain, and the report identifies Google Cloud Platform as the hosting provider.
The use of legitimate cloud infrastructure does not establish that a website is safe. Hosting information must be interpreted together with the domain, email content and other investigation evidence.

## 8.4 URLScan Evidence:
The following screenshots were collected:
- PHISH-994_URLScan_Report.png
- PHISH-994_URLScan_Website.png

**URLScan Assessment:** No classification was assigned. The findings provide infrastructure and behaviour information but do not independently confirm malicious activity.

# 9. Indicators of Compromise (IOCs):
The following indicators were extracted during the investigation.
| Indicator Type | Value | Description |
|---|---|---|
| Sender Email | alerta@detran222958 | Suspicious sender address |
| Sender IP | 64.176.163.108 | IP identified in email headers |
| Suspicious Hostname | dete4-489991573399.southamerica-east1.run.app | Effective hostname of embedded URL |
| Destination IP | 2600:1901:81d5:200:: | IPv6 address recorded by URLScan |
| Email Subject | Comunicado Oficial: Infração com pontuação grave em sua CNH. Código: 790216176 | Subject of investigated email |
| Protocol Number | DT-785432-2026 | Reference number in email body |

**Important:** The sender IP and destination IP represent different parts of the investigation and must not be treated as the same infrastructure indicator.
The complete IOC list is maintained separately in `PHISH-994_IOC_List.csv`.

# 10. Correlation of Investigation Findings:
The findings from all investigation stages were compared to establish a combined assessment.
| Investigation Area | Finding | Significance |
|---|---|---|
| Sender identity | Unusual sender address | Possible impersonation |
| Authentication | SPF TempError, DKIM None, DMARC None | No successful authentication evidence available |
| Email content | Threats of licence suspension | Fear-based social engineering |
| Embedded URL | Misleading URL structure | Suspicious destination |
| VirusTotal | 12/93 detections | Strong reputation warning |
| URLScan.io | No classification and 404 response | No clean verdict; limited page availability |
| Hosting | Google Cloud infrastructure | Identifies hosting environment, not legitimacy |

The strongest indicators are the government impersonation, fear-based messaging, mismatch between the claimed organisation and actual hostname, and VirusTotal detections.
URLScan.io provides supporting technical information but does not independently establish that the website is malicious.

# 11. Final Investigation Verdict:
**FINAL ASSESSMENT: PHISHING – HIGHLY SUSPICIOUS**
The investigated email demonstrates multiple characteristics commonly associated with phishing attacks.
The sender impersonates a government traffic department, uses official-looking branding, threatens serious legal consequences and encourages the recipient to click an embedded link.
The sender identity could not be reliably authenticated through the available email authentication results.
The embedded URL contains misleading text and resolves to a hostname unrelated to the claimed government organisation.
VirusTotal reported that 12 out of 93 security vendors flagged the URL, providing additional reputation-based evidence.
URLScan.io returned a 404 response and assigned no security classification. This result does not establish that the URL is safe.
Considering the combined findings, the email is assessed as a phishing attempt involving government organisation impersonation and fear-based social engineering.

## Investigation Limitations:
This investigation did not establish whether the website successfully collected credentials, payment details or personal information.
The 404 response also prevented a complete assessment of the intended landing page during the URLScan analysis.
The findings represent observations available at the time of investigation. URL reputation and website behaviour can change over time.

# 12. Security Recommendations:
The following actions are recommended for individuals and organisations:
1. Avoid clicking links in unexpected government-related emails.
2. Verify official notifications through independently accessed government websites.
3. Report suspicious emails to the organisation's security team.
4. Block or monitor confirmed malicious indicators using appropriate security controls.
5. Review SPF, DKIM and DMARC configurations.
6. Use secure email gateways and anti-phishing protection.
7. Educate employees about impersonation and urgency-based social engineering.
8. If credentials have been submitted to a suspicious website, initiate the organisation's incident-response procedure and assess potential exposure.

# 13. Tools Used:
| Tool | Purpose |
|---|---|
| Email Sample (.eml) | Original investigation evidence |
| Manual Header Analysis | Sender and authentication examination |
| VirusTotal | URL reputation analysis |
| URLScan.io | Website and network behaviour analysis |
| Manual IOC Extraction | Identification of threat indicators |

# 14. Evidence Register:
| Evidence ID | Evidence Description | Filename |
|---|---|---|
| E-01 | Original email sample | sample-994.eml |
| E-02 | VirusTotal scan screenshot | PHISH-994_VirusTotal_URL_Scan.png |
| E-03 | URLScan report screenshot | PHISH-994_URLScan_Report.png |
| E-04 | URLScan website screenshot | PHISH-994_URLScan_Website.png |
| E-05 | URLScan online report | URLScan report link |

# 15. Conclusion:
This project demonstrates a structured approach to investigating a suspicious email and identifying potential phishing activity.
The investigation covered email content analysis, header examination, email authentication results, suspicious URL identification, URL reputation analysis and website behaviour investigation.
By correlating findings from the original email, VirusTotal and URLScan.io, a well-supported assessment could be established without relying on a single security tool.
The project provided practical experience in phishing analysis, threat intelligence, IOC extraction and evidence-based security investigation.
These activities are relevant to initial SOC Analyst responsibilities, particularly email security monitoring, phishing investigation and preliminary threat assessment.

---

**Project Name:** PHISH-994 – Phishing Email Analysis and Threat Investigation  
**Investigation Status:** Completed  
**Final Assessment:** Phishing – Highly Suspicious  
**Prepared for:** Cybersecurity Portfolio and Practical Learning
