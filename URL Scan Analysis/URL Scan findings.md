# URLScan.io Investigation Findings – PHISH-994

## 1. Overview:
This document presents the findings of the website investigation conducted using URLScan.io as part of the PHISH-994 phishing email analysis project.
The objective was to investigate the suspicious URL extracted from the email, examine its website behaviour, identify associated network infrastructure and collect additional technical indicators.
**Case ID:** PHISH-994  
**Tool Used:** URLScan.io  
**Analysis Type:** Website and Network Behaviour Analysis  
**Evidence Files:**
- PHISH-994_URLScan_Report.png
- PHISH-994_URLScan_Website.png

---

## 2. Investigation Objective:
The main objectives of this investigation were:
- Examine the destination website associated with the suspicious URL.
- Identify the effective hostname and destination IP address.
- Examine HTTP requests and responses.
- Identify the hosting provider and server location.
- Observe website behaviour during the scan.
- Identify additional indicators that may support the phishing investigation.

---

## 3. Suspicious URL Information:
The URL submitted for investigation was extracted from the call-to-action button in the original email.

**Defanged URL:**
`hxxps://www[.]google[.]com[.]br-pt-br779020436convitespremium@dete4-489991573399[.]southamerica-east1[.]run[.]app`

**Actual Hostname:**
`dete4-489991573399.southamerica-east1.run.app`
The URL contains misleading text resembling a Google Brazil web address before the `@` symbol. The actual hostname appears after the `@` symbol.
This structure can mislead users who do not carefully inspect the complete URL.

---

## 4. URLScan.io Scan Summary:
The suspicious URL was submitted to URLScan.io for website and network analysis.

### 4.1 General Scan Information:
| Parameter | Observed Result |
|---|---|
| Platform | URLScan.io |
| Scan Result | No classification |
| Page Title | 404 Page not found |
| Effective Hostname | dete4-489991573399.southamerica-east1.run.app |
| Effective IP Address | 2600:1901:81d5:200:: |
| Hosting Provider | Google Cloud Platform |
| IP Location | United States |
| HTTP Requests | 2 |
| Domains Contacted | 1 |
| IP Addresses Contacted | 1 |
| Outgoing Links | 0 |
| Cookies | 0 |
| Protocol | HTTP/2 |
| HTTPS | Yes |

**Original URLScan Report:**
https://urlscan.io/result/01a26598-6e64-72c6-ada2-75a254d19943/

---

## 5. Website Behaviour Analysis:
The URLScan.io report showed that the requested website returned a 404 Page Not Found response.
A 404 response indicates that the requested resource was unavailable at the time of the scan.

### 5.1 HTTP Request Analysis:
The report recorded two HTTP transactions.

These included:
1. A primary request to the website.
2. A request for the website's favicon.

Only one domain and one IP address were recorded in the scan.

### 5.2 Outgoing Links:
The report recorded zero outgoing links.
This means that no outgoing links were identified on the scanned page during the observed analysis.

### 5.3 Cookie Analysis:
The report recorded zero cookies.
No cookies were observed during the scanned session.

### 5.4 Redirect Analysis:
No redirect chain was listed in the report.
Therefore, the scan did not provide evidence of a redirect sequence during the observed session.
**Observation:** The available scan results provide limited website behaviour information because the requested page returned a 404 response.

---

## 6. IP Address and Hosting Infrastructure:
The URLScan.io report identified the following destination IP address:

**Destination IP Address:**
`2600:1901:81d5:200::`

**Hosting Provider:**
Google Cloud Platform (Google LLC)

**Server Location:**
United States
The effective hostname uses a Google Cloud `run.app` subdomain.
Cloud hosting providers offer infrastructure for legitimate applications as well as potentially abusive services.
Therefore, the use of Google Cloud infrastructure does not establish that the website is legitimate or malicious.
The hostname mismatch with the claimed government organisation remains an important suspicious indicator.

---

## 7. URLScan.io Verdict Interpretation:
**Observed Verdict:** No classification
URLScan.io did not assign a malicious or harmless classification to the submitted URL.
This result should not be interpreted as confirmation that the website is safe.
The 404 response indicates that the requested page could not be accessed successfully during the observed scan.
It is possible that the page was unavailable, removed or otherwise inaccessible at the time of analysis. The investigation does not establish the reason for the 404 response.

---

## 8. Evidence and Screenshots:
The following screenshots were captured and saved during the URLScan.io investigation.

### 8.1 URLScan Report Screenshot
**Filename:** `PHISH-994_URLScan_Report.png`

This screenshot provides evidence of the scan results, including the available hostname, IP address, HTTP activity and other technical information.
![URLScan Report](PHISH-994_URLScan_Report.png)

### 8.2 Website Screenshot

**Filename:** `PHISH-994_URLScan_Website.png`

This screenshot shows the website as rendered during the URLScan.io analysis.

![Scanned Website](PHISH-994_URLScan_Website.png)

---

## 9. Key Findings

| No. | Finding | Security Significance |
|---|---|---|
| 1 | Effective hostname uses a run.app subdomain | Does not match the claimed government organisation |
| 2 | Destination IP identified | Provides an additional investigation indicator |
| 3 | Google Cloud hosting infrastructure | Identifies the hosting environment |
| 4 | HTTP 404 response | Requested page was unavailable during the scan |
| 5 | Two HTTP requests recorded | Provides information about observed network activity |
| 6 | No outgoing links recorded | No external links identified during the scan |
| 7 | No cookies recorded | No cookies observed during the scan |
| 8 | No classification assigned | No definitive URLScan verdict available |

---

## 10. Investigation Limitations

The following limitations should be considered:

- URLScan.io findings represent website behaviour observed during a particular scan.
- A 404 response does not prove that the URL is harmless.
- No classification does not mean the website is safe.
- The scan does not establish whether the website previously hosted malicious content.
- The available evidence does not confirm whether credentials or personal information were collected.
- Hosting infrastructure information alone cannot establish malicious intent.

The findings were therefore correlated with the original email analysis and VirusTotal results before reaching the final investigation assessment.

---

## 11. Conclusion:
The URLScan.io investigation identified the effective hostname, destination IP address, hosting provider and observed HTTP activity associated with the suspicious URL.
The scanned website returned a 404 Page Not Found response, and URLScan.io assigned no security classification.
Although the scan did not independently confirm malicious activity, it provided useful technical information that supported the broader investigation.
When combined with the suspicious email content, unusual sender information, misleading URL structure and VirusTotal detection ratio of 12/93, the findings contribute to the assessment that the email is a phishing attempt involving government organisation impersonation.
**Case ID:** PHISH-994  
**Investigation Tool:** URLScan.io  
**Scan Verdict:** No classification  
**Assessment:** Suspicious URL – Further Evidence Supports Phishing Investigation
