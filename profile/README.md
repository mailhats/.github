# Mailhats

Hosted private email for solo founders, indie makers, and small partnerships running several small brands on their own domains behind one browser sign-in.

- **Website:** [mailhats.com](https://mailhats.com)
- **Live Email DNS Checker:** [mailhats.com/email-dns-checker](https://mailhats.com/email-dns-checker)
- **Amazon WorkMail migration checklist (March 31, 2027):** [mailhats.com/leaving-workmail](https://mailhats.com/leaving-workmail)
- **Gmail custom-domain POP guide (January 2027):** [mailhats.com/gmail-custom-domain](https://mailhats.com/gmail-custom-domain)
- **Multi-domain host comparison:** [mailhats.com/compare](https://mailhats.com/compare)
- **Contact:** [hello@mailhats.com](mailto:hello@mailhats.com)

## What Mailhats is

One browser sign-in across every brand mailbox you run. Each brand has its own custom-domain addresses, sender names, signatures, and visual hat. Share individual mailboxes with a co-founder or helper with per-address send permissions, shared drafts, and "Answered" and "Reply in progress" marks.

Mailhats runs on Amazon SES and serverless AWS infrastructure managed by Mailhats, with standard `.mbox` mailbox export and browser-only security (no IMAP, POP, or app passwords). It is currently in daily use by maker Justin Cahoon across five mailboxes and six domains, and collecting early-access requests at [mailhats.com](https://mailhats.com).

## Public tools

- [`workmail-export-check`](https://github.com/mailhats/workmail-export-check): MIT-licensed zero-dependency CLI that inspects live MX, SPF, DMARC, and DKIM DNS records, detects Amazon WorkMail inbound routing, and prints a cutover readiness report before March 31, 2027.
