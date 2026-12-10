# Email and Nuisance Call Abuse Triage

Ammar Zmezm · Security operations portfolio · December 2026

These cases document real-world abuse triage and reporting. The evidence is summarised for public release. Each case separates what the evidence showed, what was reported, and what the receiving organisation confirmed.

## 1. MyChart-themed email impersonation

- **Evidence.** An unsolicited message used MyChart branding and offered a free Medicare kit in exchange for completing a survey. The footer disclaimed affiliation. The offer matched a phishing lure documented by Epic.
- **Analysis.** The receiving provider recorded SPF, DKIM and DMARC passes for the sending domain. Those results authenticated the domain for this message and gave no evidence of a relationship with MyChart. A link referenced a host also observed in earlier unsolicited emails. That overlap supported correlation but left common control unverified. Malwarebytes returned an unknown verdict for the homepage, while VirusTotal's domain report contained zero detections. The tokenised destination was left unvisited.
- **Outcome.** The UK NCSC and Netcraft acknowledged the report. Apple separately acknowledged receipt of the email report.

## 2. Bulk email using hosted landing pages

- **Evidence.** Gmail filed an unsolicited adult-dating promotion in Spam. Inspection of the original message identified three distinct hosted page URLs. Gmail's summary displayed SPF and DKIM passes and a DMARC failure. The reason for the conflicting results and control of the sending account were unverified.
- **Analysis.** Bitdefender classified one specific URL as spam. Existing VirusTotal results were several months old and Malwarebytes returned unknown for all three URLs. The reporting category was unsolicited bulk email. Reports identified the individual pages rather than requesting action against the shared hosting domain.
- **Outcome.** The hosting links were reported to the UK NCSC, Netcraft, Spamhaus, Malwarebytes and McAfee. The UK ICO acknowledged a separate spam report. The sending organisation's helpdesk acknowledged a request to review possible account misuse.

## 3. Repeated unsolicited automated calls

- **Evidence.** A phone log recorded a short incoming call. The recipient described a recorded prompt requesting information and repeated calls after an earlier opt-out attempt.
- **Analysis.** The displayed caller ID supported matching the call log to the report. Caller identity and the origin of the calls remained unverified.
- **Outcome.** The UK mobile provider confirmed receipt via its nuisance-call reporting channel. The evidence available at closeout established acknowledgement only.

## How I analysed the evidence and filed reports

1. **Extracted evidence.** I used Gmail's original-message view and iCloud Mail to compare the displayed sender with authentication results, mail routing and the links embedded in each message. For the calls, I compared the call log with the reported time, duration and opt-out attempt. Caller ID alone did not establish who placed the call.
2. **Checked the right indicators.** I checked exact URL reputation where possible and recorded when a result covered only a domain or homepage. I compared the age and scope of VirusTotal results with Malwarebytes and Bitdefender. I kept unknown verdicts and old scans visible in the assessment.
3. **Completed official forms with AI assistance.** I selected a form based on the evidence and the provider's remit. For the bulk-email case, I entered the three page URLs and selected **Email** as the source in the NCSC form, used Netcraft's bulk URL form, selected **Spam** in Spamhaus and **Spam Email URLs** in McAfee, and used the ICO's unsolicited-email form. The university support ticket asked its IT team to review possible account misuse. Each description included only facts relevant to that recipient.
4. **Verified disposition.** I recorded a submission as confirmed only when the receiving service showed an acknowledgement or issued a receipt. A form awaiting human verification or contact details stayed pending.

## Reporting coverage

The workflow used a planning target of 33 candidate platforms. Applicability depended on the evidence, jurisdiction and each form's accepted report types.

| Case | Documented reporting outcome |
|---|---|
| MyChart-themed email | NCSC and Netcraft acknowledged the web reports. Apple acknowledged a separately forwarded email report. |
| Bulk email using hosted pages | Seven organisations confirmed receipt. NCSC and Netcraft each received a report covering all three links. Spamhaus, Malwarebytes and McAfee confirmed submissions for the individual links. ICO and the sending organisation's helpdesk separately acknowledged the email reports. ESET and Norton forms were prepared, pending completion. |
| Repeated automated calls | The UK mobile provider acknowledged receipt via its nuisance-call reporting channel. |

Public material omits original headers, email addresses, phone numbers, suspicious URLs, private ticket references and screenshots. A receipt records delivery for review. Takedown, operator attribution and whether further contact ceased remain unverified.
