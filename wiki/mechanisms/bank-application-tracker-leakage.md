# Tracker Leakage from Bank Application Forms

Melurna research, as reported by Malwarebytes (Dec 2026): third-party trackers on the online application forms of eight US banks and credit unions sent hashed personal data to X, Reddit and Acoustic, including from forms never completed or submitted. The primary report was not captured.

## Reported findings

- Data types seen across the forms (aggregate, not per institution): email, phone, SSN, driver's licence, passport and military ID numbers; some forms also sent hashed account and routing numbers.
- One "well-known bank" sent X hashes of first name, last name, email and SSN; seven other banks and credit unions sent data to Reddit.
- Named: Northwest Bank (says it paused the marketing campaign) and CIT Bank (X and Acoustic). TechCrunch is reported to have reproduced a test SSN hash sent from CIT's form to X.
- All eight were notified; one removed the tracking code.
- Reddit says it prohibits advertisers sending sensitive data and that what it collects is hashed. X and Acoustic did not respond.

## Limits

- Researchers observed what left the browser, not whether recipients linked it to accounts.
- Selection method, total institutions tested, test dates, the trigger, and whether leaks persist are not stated.

## Why hashing is weak protection

The same input hashes to the same value, so a platform holding an email can match it (the article cites the FTC, July 2024); nine-digit SSNs are few enough to brute-force.

## Design input *(editorial)*

- A repeatable audit that fills financial application forms with test data and records pre-submit requests would produce comparable evidence across institutions; [[agentic-crawler-tracker-measurement]] is a method precedent.
- Individual defences the article suggests (tracker blocking, credit freeze, written inquiry to the bank) were not tested against this leak, and server-side sharing is outside browser control.

## Source

- `raw/research/weekly-2026-12-14/02-bank-form-pixel-leak.md`
  - **Origin:** Malwarebytes blog (security vendor). **Audience:** consumers. **Purpose:** inform and promote the vendor's products.
  - **Trust:** medium-low; secondary write-up of Melurna research and TechCrunch reporting.

## Related

- [[chatbot-contextual-leakage]] — sensitive content reaching third-party trackers
- [[privacy-badger]]
- [[agentic-crawler-tracker-measurement]]
- [[transparency-tools]]
