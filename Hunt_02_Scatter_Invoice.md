

# Incident Report: IR-2026-0225-BEC
 
**Incident ID:** IR-2026-0225-BEC
 
**Incident Severity:** HIGH
 
**Incident Status: Contained
 
## Incident Overview
 
An employee email was compromised. On Feb 25th the owner of the compromised account received several abnormal MFA notifications. Attackers gained access to the mailbox and one OneDrive file. On Feb 26th LogN Pacific Financial Services received an urgent call regarding a large financial transaction.
 
## Key Findings
 
Using the compromised password and an approved MFA prompt, an unauthorized party signed in as m.smith@lognpacific.org from 205.147.16.190 on 25 Feb 2026 (about 21:52 UTC), using an unmanaged Linux/Firefox device. They read the mailbox, created two inbox rules (one forwarding finance mail to insights@duck.com, one deleting security alerts), and sent a "RE: Invoice" email to a finance colleague at 22:06 UTC. How the password was obtained and what content was read are not shown in the logs.
 
## Immediate Action
 
The immediate containment action is to revoke all active sessions and refresh tokens for m.smith@lognpacific.org and block sign-in, because the attacker's session (00225cfa-a0ff-fb46-a079-5d152fcdf72a, from 205.147.16.190) was still valid and a password reset alone does not end it. Next action would be to export the email rules then delete them. Block any outgoing mail to insights@duck.com.
 
## Stakeholder Impact
 
### Customers
 
No customer data was shown to be accessed in the logs. On 25 Feb 2026 the attacker read Mark Smith's mailbox (3 MailItemsAccessed events) and opened one OneDrive file, but which content was read is not in evidence. The fraudulent "RE: Invoice" email went to an internal finance colleague at 22:06 UTC, not to a customer. Whether customers were affected depends on what the mailbox and that file contained, and this should be reviewed before anyone concludes they were not.
 
### Employees
 
Mark Smith (m.smith@lognpacific.org) is the affected user. His account was used from an unmanaged Linux device at 205.147.16.190 after a push prompt was approved. He has said he approved it to stop repeated prompts. The finance colleague who received the fraud email (j.reynolds@lognpacific.org) was exposed to a request to act on it. The logs show the email was delivered but not that they acted on it. Finance staff more widely should be reminded that invoice and banking-detail requests need confirmation through a separate, verified channel.
 
### Business Partners
 
The fraud message was an invoice request, so the vendor or partner behind invoice INV-2026-0892 may be affected. The original thread has not been located, so that partner remains unconfirmed. Mail containing finance keywords was set to forward to insights@duck.com, which may have exposed partner correspondence. No log shows that any mail actually reached that address.
 
### Regulatory Bodies
 
LogN Pacific is a financial services firm, so a compromise involving a financial transaction may carry reporting or notification duties. Whether any apply depends on the jurisdiction and on what data was involved, and Legal and Compliance should decide. The hunt hint says the bank froze the funds, so a financial regulator may also take an interest. The bank's report is not in evidence.
 
### Shareholders and Leadership
 
The exposure is mainly financial and reputational. Because the funds were reportedly frozen, the actual loss may be limited, but the logs do not show the final financial impact. Longer-term effects depend on how quickly sessions are revoked, the inbox rules removed and the control gaps closed. Those gaps are that no Conditional Access policy was applied to the sign-in, and that push-based MFA could be worn down by repeated prompts.
 
## Technical Analysis
 
### Affected Systems & Data
 
The attacker took over a single cloud identity and worked entirely inside the Microsoft 365 tenant of LogN Pacific Financial Services. No endpoint was shown to be compromised, and no on-premises device is named in the evidence. The only device involved was the attacker's own unmanaged Linux machine running Firefox 147.0, which connected from 205.147.16.190. Mark Smith's managed Windows 10 device (Edge 145, IP 172.175.65.103) was not shown to be involved.
 
The compromised account is m.smith@lognpacific.org. The account j.reynolds@lognpacific.org received the fraudulent email but was not shown to be compromised. The data touched was Mark's mailbox (3 MailItemsAccessed events), two inbox rules created in that mailbox, and one OneDrive file (a FileAccessed event). SharePoint and OfficeHome activity also appears in the session. Which messages or file content were read is not in evidence.
 
### Evidence Sources & Analysis
 
**Initial access.** Mark's sign-ins normally come from 172.175.65.103 on Windows 10 with Edge. At 21:52:24 a password was accepted from 205.147.16.190, followed by an MFA challenge at 21:52:26. SigninLogs then shows MFA-required rows (error 50074) at 21:54:24 and 22:24:32, which are the two genuine MFA challenges we counted. MFA completed at 21:56:10. This is consistent with MFA fatigue, where repeated push prompts lead a user to approve one. Mark has said he denied prompts and then approved one to stop them. That is his statement and is not shown in telemetry. The logs do not show how the attacker obtained the password.
 
<img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/error_code.png">

 
**Device and policy checks.** The attacker's device (Linux/Firefox, unmanaged) differs from Mark's baseline (Windows/Edge, managed). ConditionalAccessStatus was notApplied on all four successful attacker rows checked, so no policy challenged or blocked an unmanaged device from a foreign IP.

<img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/devices.png">
 
**Mailbox access.** At 21:56:24, 14 seconds after MFA completed, the first logged action was MailItemsAccessed. The sign-in table records the first successful sign-in row later, at 21:59:52. Because of this ordering, the mailbox events are the earlier evidence of access, and the difference was not investigated further.
 
 <img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/inbox_rule.png">
 
**Persistence and defense evasion.** At 22:02:33 the attacker created an inbox rule named "." that forwards mail containing finance keywords to insights@duck.com. At 22:03:59, 86 seconds later, a second rule named ".." was created to delete mail containing security-related keywords. Both rules were set to stop processing further rules. Each rule name is a single or double punctuation mark, which makes them hard to notice in mailbox settings. The rule configuration doesn't prove that any mail was actually forwarded or deleted.

<img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/inbox_rule_named.png">

**Business email compromise.** At 22:06:39 an email with the subject "RE: Invoice" was sent from m.smith@lognpacific.org, from 205.147.16.190, to j.reynolds@lognpacific.org. EmailEvents shows it as intra-org and delivered. This proves send and delivery. It doesn't prove that the recipient acted on it, and the financial impact comes from the bank's report, not from these logs. The message body and attachments were not examined.

 <img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/invoice.png">
 
**Other cloud activity.** At 22:07:16 a FileAccessed event on OneDrive was logged from the attacker IP, followed by SharePoint and OfficeHome activity between 22:09:17 and 22:10:33. The final sign-in in the session was at 22:31:19.

 <img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/files_accessed.png">
  
**Session correlation.** One session ID, 00225cfa-a0ff-fb46-a079-5d152fcdf72a, covers 34 sign-in events between 21:54:24 and 22:31:19. It connects the sign-ins, inbox rules and mail activity to a single attacker session of about 39 minutes. The hunt platform lists the attacker's activity as beginning at 21:44, which we have not matched to a log row.

  <img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/session_id.png">
  
**Attribution.** The combination of valid-account abuse, MFA fatigue, inbox rules and internal invoice fraud matches the known behavior of Scattered Spider (UNC3944). The platform accepted this. It is a pattern match, not identification.
 
## Containment Times
 
The hunt data does not record when containment actions were taken, so no containment times can be stated. What the evidence does show is that the attacker's last sign-in was logged at 2026-02-25T22:31:19Z, and per the hunt brief LogN Pacific received an urgent call about a large financial transaction on 26 February 2026. The exact time of that call is not recorded. The containment steps below are the recommended order, and the response lead should add real times if they exist: revoke sessions and block sign-in , export then delete the inbox rules "." and ".." , block outbound mail to insights@duck.com , warn finance through a verified channel [time].
 
## Eradication Times
 
No eradication was recorded in the evidence. There was no malware or compromised endpoint, so eradication here means removing the attacker's persistence in the mailbox: the two inbox rules, any forwarding settings or delegates, and any registered authentication methods the attacker may have added. None of these has been confirmed as checked. Registered authentication methods were not examined in this investigation.
 
## Recovery Times
 
No recovery was recorded in the evidence. Recovery is recommended as resetting Mark Smith's password, re-registering his MFA methods, returning him to a verified clean sign-in, and confirming with the bank and finance team that the fraudulent invoice request was not paid or has been reversed. Per the hunt hint the bank froze the funds, which comes from the bank's report and is not shown in the logs.
 
## Nature of the Attack
 
The attack was valid-account abuse leading to business email compromise, carried out in about 39 minutes within a single session. Four techniques stand out. For credential access, the attacker used a known password and repeated push prompts (MFA fatigue) until one was approved. For collection, they read the mailbox (MailItemsAccessed) and opened a OneDrive file. For defense evasion, they created a rule that deleted security-keyword mail and gave both rules one- and two-character names. For the fraud itself, they used the compromised account to send a "RE: Invoice" email to a finance colleague, which looks trustworthy because it comes from inside the company. The combination matches the playbook of Scattered Spider (UNC3944), and the hunt platform accepted that attribution. It is a match to known behaviour and does not identify who carried out this intrusion.
 
## Impact Analysis
 
On confidentiality, 3 mailbox read events and one OneDrive file access are confirmed, but which content was read is not in evidence, and a forwarding rule to insights@duck.com may have exposed finance mail if it ran. On integrity, two inbox rules were created and a fraudulent invoice email was sent from Mark's account at 22:06:39 UTC, so mail trust inside the finance team is affected until the rules are removed and the account is rebuilt. On availability, no service outage is shown in the logs. On financial impact, the hunt hint says the funds were frozen, which means any loss may be limited, but the final figure comes from the bank and is not in these logs. Regulatory and customer impact depend on what the mailbox and file contained and should be assessed by Legal and Compliance, as set out under Stakeholder Impact.
 
## Response and Recovery Analysis
 
### Immediate Response Actions: Revocation of Access
 
**Identification of compromised accounts and systems:** Using Defender Advanced Hunting and Sentinel, the activity was tied to one account, m.smith@lognpacific.org, and one attacker IP, 205.147.16.190. No device was shown to be compromised, and the only device involved was the attacker's own unmanaged Linux/Firefox machine.
 
**Timeframe:** The attacker's activity ran from 2026-02-25T21:52:24Z to 22:31:19Z, within session 00225cfa-a0ff-fb46-a079-5d152fcdf72a. The time of revocation is not recorded.
 
**Method of revocation:** The first action is to revoke all active sessions and refresh tokens for the account and block sign-in, because a password reset alone doesn't end an attacker's session that is still valid. The password reset and MFA re-registration follow.
 
**Impact:** Revoking sessions cuts off live access. It does not undo the sent email, remove the rules, or recall data already read, which is why the clean-up steps follow.
 
### Containment Strategy
 
**Short-term containment:** Revoke sessions and block sign-in, export and delete the two inbox rules, block outbound mail to insights@duck.com and search EmailEvents for anything already sent there, and warn finance through a verified channel that invoice INV-2026-0892 and its banking details are not trustworthy. Nobody should contact the address in the logs.
 
**Long-term containment:** Move to number matching or phishing-resistant MFA, use Conditional Access to require compliant or managed devices and challenge or block foreign sign-ins for finance users, and add alerts for new inbox rules with external forwarding, DeleteMessage or StopProcessingRules.
 
**Effectiveness:** This cannot be assessed from the evidence, because no containment was recorded. It would be confirmed by showing no sign-in from 205.147.16.190 after revocation, the rules gone, and no further mail to insights@duck.com.
 
## Indicators of Compromise
 
Attacker IP: 205.147.16.190. Attacker device: Linux with Firefox 147.0 (Ubuntu), unmanaged. Attacker session ID: 00225cfa-a0ff-fb46-a079-5d152fcdf72a. Forwarding address: insights@duck.com. Inbox rule names: "." and "..". Fraud subject: "RE: Invoice". Victim account: m.smith@lognpacific.org. Recipient: j.reynolds@lognpacific.org. These should be recorded as indicators for internal use only. Do not contact the address or submit the IP or domain to public threat-intelligence platforms.
 
## Root Cause Analysis
 
The incident happened because three weaknesses lined up. First, the account's password was known to the attacker, and how it was obtained is not in evidence. Second, the push-based MFA could be worn down by repeated prompts until one was approved. Third, ConditionalAccessStatus was notApplied, so no policy stopped an unmanaged Linux device from a foreign IP from signing in. Number matching or phishing-resistant MFA, and a policy requiring a managed device, could each have blocked the sign-in even with a valid password.
 
## Technical Timeline
 
All times are 2026-02-25 UTC.
 
**Initial Compromise:** 21:52:24, password accepted from 205.147.16.190. 21:52:26, MFA challenge issued.
 
**MFA Fatigue:** 21:54:24, first MFA-required row (error 50074). 21:56:10, MFA completed. 22:24:32, second MFA-required row.
 
**Mailbox Access:** 21:56:24, first MailItemsAccessed event. The first successful sign-in row is logged later, at 21:59:52.
 
**Persistence and Defense Evasion:** 22:02:33, rule "." created (forward finance mail to insights@duck.com). 22:03:59, rule ".." created (delete security mail), 86 seconds later.
 
**Business Email Compromise:** 22:06:39, "RE: Invoice" sent from the compromised account to j.reynolds, delivered intra-org.
 
**Other Cloud Activity:** 22:07:16, OneDrive FileAccessed. 22:09:17 to 22:10:33, SharePoint and OfficeHome activity.
 
**End of Session:** 22:31:19, last sign-in in the session.

<img width="1000" alt="image" src="https://github.com/mackloeks/Project_Images/blob/main/mitre-attack-table.png">
