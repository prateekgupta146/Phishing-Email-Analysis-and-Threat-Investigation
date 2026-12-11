# Email Header Analysis – PHISH-994

## 1. Overview:
This document contains the email header analysis performed during the investigation of a suspicious email impersonating Brazil's Department of Traffic (DETRAN).
The purpose of this analysis is to examine the sender's information, email authentication results, message metadata and other technical details to identify potential phishing indicators.
**Case ID:** PHISH-994  
**Sample File:** sample-994.eml  
**Analysis Type:** Email Header Analysis

---

## 2. Extracted Email Information:
| Header Field | Extracted Value |
|---|---|
| From Display Name | Alerta Detran |
| Sender Email | alerta@detran222958 |
| Recipient | phishing@pot |
| Subject | Comunicado Oficial: Infração com pontuação grave em sua CNH. Código: 790216176 |
| Date | Thu, 24 Sep 2026 01:34:50 +0000 |
| Message-ID | `<1790213690.4543705.718886@detran222958>` |
| Sender IP Address | 64.176.163.108 |

---

## 3. Email Authentication Analysis:

Email authentication mechanisms help receiving mail servers verify whether an email is authorised to use a particular sender domain.
The following results were observed in the analysed email headers.

### 3.1 SPF (Sender Policy Framework):

**Observed Result:** TempError:
The email header indicates an SPF temporary error caused by a DNS timeout.

**Analysis:**  
SPF verification could not be completed successfully because the required DNS information was unavailable during the check.
This result does not automatically indicate that the sender failed SPF authentication. However, it means the sender's authorisation could not be reliably verified through this check.

### 3.2 DKIM (DomainKeys Identified Mail):

**Observed Result:** None
No DKIM signature was identified in the analysed message.

**Analysis:**  
DKIM allows receiving mail servers to verify whether an email was signed by an authorised sending domain and whether signed portions of the message remained unchanged.
The absence of a DKIM signature means this authentication mechanism could not provide verification for the message.

### 3.3 DMARC (Domain-based Message Authentication, Reporting and Conformance):

**Observed Result:** None
No DMARC result or policy was available in the analysed email headers.

**Analysis:**  
DMARC uses SPF and DKIM results together with domain alignment to help protect against email domain spoofing.
Since no DMARC result was available, the message's claimed sender identity could not be verified through this mechanism.

### Authentication Summary:
| Mechanism | Result | Interpretation |
|---|---|---|
| SPF | TempError | Verification interrupted by DNS timeout |
| DKIM | None | No signature identified |
| DMARC | None | No DMARC result available |

**Overall Observation:**  
The email did not provide successful authentication evidence through the examined mechanisms. These findings increase the need for caution but should not independently be treated as proof of phishing.

---

## 4. Additional Header Observations:
### 4.1 Sender IP Address:
**IP Address:** `64.176.163.108`
This IP address was identified in the email headers as the sender IP.
It is an important indicator for further investigation and threat intelligence correlation.

### 4.2 Spam Confidence Level (SCL):
**Observed Value:** 6
The Exchange Spam Confidence Level (SCL) was recorded as 6.
SCL is used by Microsoft Exchange to indicate how likely a message is to be spam. The receiving mail system also included Junk Email classification information.
This suggests that the receiving mail system considered the message suspicious or unwanted.
However, spam classification alone does not establish that a message is malicious.

---

## 5. Suspicious Email Characteristics:
During the header and message examination, the following characteristics were identified:
1. **Unusual Sender Address:** The sender address `alerta@detran222958` does not resemble a conventional official government email address.
2. **Government Impersonation:** The display name and email content claim an association with DETRAN.
3. **Missing Authentication Evidence:** No DKIM signature or DMARC result was available, and SPF verification encountered a temporary DNS error.
4. **Suspicious Embedded URL:** The email contains a URL whose effective hostname does not match the claimed government organisation.
5. **Spam Classification:** The receiving mail system recorded an SCL value of 6 and Junk Email classification information.

---

## 6. Security Assessment:
 1. The header analysis identified multiple characteristics that require further investigation.
 2. The unusual sender address, lack of successful authentication evidence, suspicious embedded URL and spam classification collectively increase suspicion regarding the email's legitimacy.
 3. The authentication results must be interpreted carefully because an SPF temporary error is not equivalent to an SPF failure, and the absence of DKIM or DMARC results does not independently establish malicious intent.
 4. These findings were therefore correlated with the VirusTotal URL reputation analysis and URLScan.io investigation before reaching the final assessment.

---

## 7. Conclusion:
The email header analysis revealed several suspicious characteristics associated with the investigated message.
The sender's identity could not be reliably authenticated through the available SPF, DKIM and DMARC results. Additionally, the unusual sender address and spam classification information provided further reasons for investigation.
When combined with the suspicious URL and the results of external threat intelligence tools, the header findings support the assessment that this email is a phishing attempt involving government organisation impersonation.
**Investigation Case:** PHISH-994  
**Analysis Component:** Email Header Analysis  
**Assessment:** Suspicious – Consistent with Phishing Activity
