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

## Analyst workflow

1. Preserve the original evidence privately and extract relevant indicators.
2. Correlate authentication, message content and reputation results at the correct scope.
3. Choose the reporting channel by evidence type and jurisdiction. Report only the facts needed for review.
4. Track a submission, acknowledgement, investigation outcome and remediation as distinct events.

Tools used in these investigations included Gmail's original-message view, iCloud Mail, VirusTotal, Malwarebytes and Bitdefender. Public material contains no original headers, account addresses, caller numbers, suspicious URLs, ticket references or screenshots. The confirmations document receipt for review. They do not establish takedown, sender attribution or that further contact ceased.
