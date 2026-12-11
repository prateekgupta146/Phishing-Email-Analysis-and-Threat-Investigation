# VirusTotal URL Analysis – PHISH-994

## 1. Overview:
This document presents the results of the URL reputation analysis conducted using VirusTotal as part of the PHISH-994 phishing email investigation.
The objective was to examine the suspicious URL extracted from the email, review security vendor detections and identify whether the URL has characteristics associated with phishing or malicious activity.
**Case ID:** PHISH-994  
**Tool Used:** VirusTotal  
**Analysis Type:** URL Reputation Analysis  
**Evidence File:** PHISH-994_VirusTotal_URL_Scan.png

---

## 2. Investigation Objective:
The main objectives of the VirusTotal investigation were:
- Examine the reputation of the suspicious URL.
- Identify security vendors that flagged the URL.
- Review the overall detection ratio.
- Observe the URL's available technical information.
- Collect evidence to support the phishing investigation.

---

## 3. Suspicious URL Information:
The URL was extracted from the call-to-action button in the original phishing email.

**URL for Analysis:**
The original URL is not reproduced as a clickable link for safety.

**Defanged URL:**
`hxxps://www[.]google[.]com[.]br-pt-br779020436convitespremium@dete4-489991573399[.]southamerica-east1[.]run[.]app`

**Actual Hostname:**
`dete4-489991573399.southamerica-east1.run.app`
The URL contains misleading text resembling a Google Brazil address before the `@` symbol. The actual hostname appears after the `@` symbol.
This structure can mislead users who do not carefully examine the complete web address.

---

## 4. VirusTotal Scan Results:
The extracted URL was submitted to VirusTotal for reputation analysis.

### 4.1 Detection Summary:
| Parameter | Result |
|---|---|
| Total Security Vendors | 93 |
| Vendors Flagging the URL | 12 |
| Detection Ratio | 12/93 |
| HTTP Status | 404 |
| Scan Status | Analysis Completed |
| Tool | VirusTotal |

### 4.2 Detection Ratio Interpretation:
The detection ratio of 12/93 indicates that 12 out of 93 security vendors flagged the submitted URL as malicious or phishing-related.
This is an important warning indicator.
A detection ratio does not represent a percentage probability that the URL is malicious. Different security vendors use different detection techniques, reputation databases and classification methods.
The remaining vendors should not automatically be interpreted as confirming that the URL is safe.

### 4.3 HTTP Status Observation:
The VirusTotal report displayed an HTTP 404 response.
An HTTP 404 status indicates that the requested resource was not found during the observed request.
This does not mean that the URL is safe. A phishing page may become unavailable, be removed or return different responses depending on the scanning environment and time.

---

## 5. Security Analysis:
The VirusTotal findings provide reputation-based evidence regarding the suspicious URL.
The fact that multiple security vendors flagged the URL increases concern about its reputation.
When correlated with the original email, the findings become more significant because:

1. The email impersonates a government traffic department.
2. The message uses urgency and fear-based language.
3. The embedded URL does not use an official DETRAN or gov.br hostname.
4. Multiple security vendors flagged the submitted URL.

Together, these observations support the suspicion that the URL is associated with phishing activity.

---

## 6. Evidence and Screenshot:
The following screenshot is maintained as evidence of the VirusTotal investigation.

**Evidence Filename:**
`PHISH-994 VirusTotal URL Scan.png`

**Screenshot Description:**
The screenshot displays the VirusTotal URL analysis results, including the detection ratio and available URL information.

**GitHub Evidence Location:**:
`Virus TotalAnalysis/PHISH-994 VirusTotal URL Scan.png`

---

## 7. Investigation Limitations:
Some limitations must be considered while interpreting the results:
- VirusTotal results represent the reputation and analysis available at the time of scanning.
- Security vendor detections can change over time.
- A 404 response does not establish that a URL is harmless.
- The detection ratio alone cannot establish the complete behaviour of a website.
- Additional analysis is necessary to understand website behaviour and hosting infrastructure.
For this reason, the suspicious URL was also investigated using URLScan.io.

---

## 8. Conclusion:
The VirusTotal investigation identified a detection ratio of 12/93, indicating that multiple security vendors flagged the submitted URL as malicious or phishing-related.
The URL also displayed an HTTP 404 response during the observed analysis.
These findings provide useful threat intelligence and support the suspicion raised during the original email investigation.
However, VirusTotal results were not treated as the only basis for the final verdict. They were correlated with email header analysis, email content examination and URLScan.io findings.

**Case ID:** PHISH-994  
**Investigation Tool:** VirusTotal  
**Detection Ratio:** 12/93  
**Assessment:** Suspicious URL – Multiple Security Vendor Detections
