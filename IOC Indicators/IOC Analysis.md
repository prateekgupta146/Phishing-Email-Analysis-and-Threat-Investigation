# IOC Analysis – PHISH-994

## 1. Introduction:
Indicators of Compromise (IOCs) are technical or contextual details that help security analysts identify, investigate, and understand potentially malicious activities.
During the investigation of case PHISH-994, several indicators were extracted from the suspicious email, its headers, and the URL scanning results.
The purpose of this analysis is to document these indicators, explain their significance, and understand how they contribute to the overall phishing investigation.

## 2. Identified Indicators:

### 2.1 Sender Email Address
**Indicator:** `alerta@detran222958`
**Source:** Email Headers
**Analysis:**
The sender address was presented under the display name "Alerta Detran", attempting to appear as an official notification from Brazil's DETRAN authority.
However, the sender address does not establish that the email originated from a legitimate government domain.
This inconsistency raises suspicion and supports further investigation.

**Security Significance:** An unusual sender address can be an indicator of impersonation or email spoofing. However, the address alone does not prove either activity.

### 2.2 Sender IP Address
**Indicator:** `64.176.163.108`
**Source:** Email Headers
**Analysis:**
 1. This IP address was identified in the email headers as the sender-related IP address.
 2. It is recorded as an observed indicator for potential infrastructure investigation.
 3. No independent IP reputation investigation was performed as part of this case. Therefore, the IP address should not automatically be classified as malicious.

**Security Significance:** Sender IP addresses can help analysts investigate email origin, hosting infrastructure, and potential relationships between suspicious messages.

### 2.3 Suspicious URL Hostname:
**Indicator:** `dete4-489991573399.southamerica-east1.run.app`
**Source:** Email Body and URLScan.io
**Analysis:**
The email contained a link that appeared to reference a Google-related address. However, examination of the URL revealed that the actual hostname was:
`dete4-489991573399.southamerica-east1.run.app`
The URL used text before the `@` symbol that could mislead recipients into believing they were visiting a legitimate Google-related website.
The actual destination hostname appeared after the `@` symbol.

The hostname was also observed in the URLScan.io investigation.

**Security Significance:** Attackers may use misleading URL structures to disguise the actual destination of a link. Analysts should always identify the real hostname before determining whether a URL is trustworthy.

### 2.4 Destination IPv6 Address:
**Indicator:** `2600:1901:81d5:200::`
**Source:** URLScan.io
**Analysis:**
URLScan.io identified this IPv6 address in association with the suspicious destination hostname.
The address is recorded as an observed network indicator from the scanning results.
The investigation did not independently establish whether this IP address was involved in malicious infrastructure.
**Security Significance:** Destination IP addresses can help analysts investigate hosting infrastructure and correlate network observations with other threat intelligence sources.

### 2.5 Suspicious URL:
**Indicator (Defanged):**
`hxxps://www[.]google[.]com[.]br-pt-br779020436convitespremium@dete4-489991573399[.]southamerica-east1[.]run[.]app`
**Source:** Email Body
**Analysis:**
The suspicious URL was embedded in a call-to-action button labelled "REGULARIZAR SITUAÇÃO DA CNH", encouraging recipients to resolve an alleged driving licence violation.
The URL contained misleading text before the `@` symbol, while the actual destination hostname appeared after it.
This structure could make the link appear more trustworthy to an unsuspecting recipient.
The URL was submitted for analysis using VirusTotal and URLScan.io.

**Security Significance:** Suspicious URLs are important phishing indicators because they can lead recipients to fraudulent websites, credential-harvesting pages, or other potentially harmful destinations.
The URL has been defanged in this report to prevent accidental activation.

### 2.6 Email Subject:
**Indicator:**
`Comunicado Oficial: Infração com pontuação grave em sua CNH. Código: 790216176`
**Source:** Email Headers
**Analysis:**
The subject line claimed that the recipient had committed a serious driving licence violation.
It used official-sounding language and a reference code to make the message appear legitimate.
This subject line supported the social engineering approach used in the email.
**Security Significance:** Urgent or threatening subject lines are common social engineering techniques. They attempt to create anxiety and encourage recipients to act without verifying the message.

## 3. IOC Correlation:
The identified indicators were examined together to understand the overall suspicious activity.
| Indicator | Investigation Relevance |
|---|---|
| Sender Email | Raises suspicion about the sender's identity |
| Sender IP | Provides an email-origin investigation lead |
| Suspicious Hostname | Identifies the actual destination domain |
| Destination IPv6 | Provides a network infrastructure investigation lead |
| Suspicious URL | Reveals the deceptive link structure |
| Email Subject | Demonstrates urgency and impersonation tactics |

The indicators collectively support the assessment that the email was a phishing attempt.
However, individual indicators should not be interpreted in isolation. Their significance comes from examining them alongside the email content, authentication results, and external scanning observations.

## 4. Recommended SOC Analyst Actions:
If similar indicators are identified during a real security investigation, a SOC analyst should consider the following actions:
1. Search the email security platform for other messages containing the same sender address, subject, hostname, or URL.
2. Check whether any recipients clicked the suspicious link.
3. Review endpoint and network logs for connections to the identified hostname or IP address.
4. Check available threat intelligence sources for additional reputation information.
5. Determine whether credentials or sensitive information may have been submitted.
6. Escalate the incident according to the organisation's incident response procedure.
7. Preserve relevant email headers, scan results, and investigation evidence.

These are recommended investigation actions; they were not all performed during this case.

## 5. Important Investigation Limitations:
- The sender IP address was extracted from the email headers but was not independently confirmed as malicious.
- The destination IPv6 address was observed in URLScan.io results but was not independently investigated for reputation.
- VirusTotal reported a detection ratio of 12/93 at the time of analysis.
- URLScan.io returned a page showing a 404 error and did not provide a malicious classification.
- The investigation did not establish whether the website successfully collected credentials or personal information.
- A 404 response or absence of a scanner verdict does not establish that a URL is safe.

## 6. Final Assessment:
The indicators identified in PHISH-994 provide supporting evidence of a suspicious email impersonating Brazil's DETRAN authority.
The combination of an unusual sender address, deceptive URL structure, government impersonation, urgency, and external scanning observations supports the final assessment:
**Verdict: PHISHING – HIGHLY SUSPICIOUS**
The identified indicators should be retained as investigation evidence and used as leads for further threat hunting and correlation.

---

**Case ID:** PHISH-994  
**Project:** Phishing Email Analysis and Threat Investigation  
**Analysis Type:** Indicator of Compromise (IOC) Analysis  
**Status:** Documentation Completed
