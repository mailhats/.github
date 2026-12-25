# Mailhats

Hosted private email for solo founders, indie makers, and small partnerships running several small brands on their own domains behind one browser sign-in.

- **Website:** [mailhats.com](https://mailhats.com)
- **Live Email DNS Checker:** [mailhats.com/email-dns-checker](https://mailhats.com/email-dns-checker)
- **Amazon WorkMail migration checklist (March 31, 2027):** [mailhats.com/leaving-workmail](https://mailhats.com/leaving-workmail)
- **AWS WorkMail S3 export walkthrough:** [mailhats.com/workmail-export](https://mailhats.com/workmail-export)
- **Gmail custom-domain POP guide (January 2027):** [mailhats.com/gmail-custom-domain](https://mailhats.com/gmail-custom-domain)
- **Shared brand mailboxes guide:** [mailhats.com/shared-brand-inbox](https://mailhats.com/shared-brand-inbox)
- **Multi-domain host comparison:** [mailhats.com/compare](https://mailhats.com/compare)
- **Contact:** [hello@mailhats.com](mailto:hello@mailhats.com)

## What Mailhats is

One browser sign-in across every brand mailbox you run. Each brand has its own custom-domain addresses, sender names, signatures, and visual hat. Share individual mailboxes with a co-founder or helper with per-address send permissions, shared drafts, and "Answered" and "Reply in progress" marks.

Mailhats runs on Amazon SES and serverless AWS infrastructure managed by Mailhats, with standard `.mbox` mailbox export and browser-only security (no IMAP, POP, or app passwords). It is currently in daily use by maker Justin Cahoon across five mailboxes and six domains, and collecting early-access requests at [mailhats.com](https://mailhats.com).

## Public tools

- [`workmail-export-check`](https://github.com/mailhats/workmail-export-check) (`v0.2.0`, MIT): zero-dependency Node.js CLI to audit live MX, Amazon WorkMail autodiscover, SPF, DMARC, and DKIM DNS records (`dns`), generate a dated Markdown cutover checklist with rollback MX values (`report`), inventory existing Amazon WorkMail organizations (`inventory`), and dry-run or run AWS `StartMailboxExportJob` exports to S3 (`export`).
