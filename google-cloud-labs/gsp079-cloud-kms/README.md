# GSP079 — Getting Started with Cloud KMS

**Ammar Zmezm | Google Cloud Security | 14 December 2026**

Completed a hands-on lab in a temporary Google Cloud project using sample financial data.

## Verified results
| Assessment | Result |
|---|---|
| Overall score | 100/100 |
| Create Cloud Storage bucket | Passed |
| Create KeyRing and CryptoKey | Passed |
| Encrypt and upload sample data | Passed |
| Batch encryption and backup | Passed; terminal reports 50/50 files copied |
| Knowledge check | Correct |

## Workflow
- Created a destination Cloud Storage bucket and KMS cryptographic resources.
- Used the KMS encryption API to protect sample financial files before uploading them to Cloud Storage.
- Completed the batch encryption and backup assessment.
- Studied IAM separation between key administration and cryptographic use, and Cloud Audit Logging for visibility into key activity.

```text
Sample data -> Cloud KMS / CryptoKey -> Ciphertext -> Cloud Storage
                 IAM access control / Audit logging
```

## Evidence and scope
Eight screenshots and a supplied terminal excerpt support the score and transfer results. The excerpt contains 11 visible HTTP/2 200 responses and successful TLS certificate verification messages. This is not independent validation of every encrypted file. IAM policy changes, audit log entries and a separate plaintext comparison were not supplied. All work took place in a temporary training project. No production deployment or professional certification is claimed.

The bilingual report is retained privately. Credentials, access tokens, raw logs and challenge answers are not published.

## CV entry
Completed Google Cloud GSP079 with 100/100, creating KMS key resources and encrypting and uploading 50 sample financial files to Cloud Storage; studied IAM role separation and audit logging.

[Official training lab](https://skills.google/focuses/1713) · [Google Cloud portfolio](../README.md)
