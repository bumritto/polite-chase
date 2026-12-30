# PoliteChase

**PoliteChase** is a free, single-page tool that helps freelancers and small businesses follow up on overdue invoices without sounding pushy.

## What it does

- **Follow-up sequence** — generate polite reminders for **D-3 (3 days before due) / D+1 (1 day after due) / Day 3 / Day 7 / Day 14 / Day 30**, in three tones: *Friendly*, *Firm & Polite*, or *Final Reminder*. D-3 is a low-pressure pre-due check-in (even its firmest tone stays routine and polite), and D+1 is a light "just checking this landed" nudge.
- **Reply to excuse** — pick the excuse your client gave and get a ready-to-send response:
  - "Cash is tight" → gentle two-part payment plan offer
  - "Waiting on my client" → separates your due date from their client's payout
  - "Didn't see invoice" → frictionless resend
  - "Questioning scope" → isolates disputed line items and invites a clear discussion
- Fill in your client's name, your name, invoice number, amount, project/service, and an optional payment link — the subject and email body update instantly.
- One-click **Copy Subject** / **Copy Full Email**.
- **Feedback** — a small widget in the header opens a modal where visitors can pick a category (bug, feature idea, tone/template request, other), write a message, and either **open a pre-filled GitHub Issue** or **copy the report**. Only non-sensitive context (stage, tone, timestamp) is attached — never invoice details. To enable one-click submission without GitHub, set `FEEDBACK_ENDPOINT` in `index.html` to a form endpoint (e.g. Formspree); the Send button stays hidden while it is empty.
- Clean, English-only interface designed for US and global freelance users.
- No signup, no paywall, no external API calls, no server. Everything runs in your browser, and your inputs are saved only in your browser's local storage.

## How to use it

Open the hosted page (GitHub Pages or Vercel) and start typing — or run it locally by opening `index.html` in any modern browser.

## Privacy

All data you enter stays on your device in `localStorage`. Nothing is sent to a server. The feedback widget never attaches invoice details to a report.

## Disclaimer

Drafting helper only — not legal or debt-collection advice. Review before sending. Always avoid threatening language.
