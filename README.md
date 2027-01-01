# PoliteChase

**PoliteChase** is a free, single-page invoice follow-up tracker and polite overdue reminder generator for freelancers and small businesses. It tracks your invoices, tells you which ones need a follow-up today, and opens a ready-to-send email in Gmail or your mail app with one tap.

Everything runs in your browser — no signup, no paywall, no server, no external API calls.

## What it does

### Invoice tracker board (localStorage)
- Add invoices with client name, client email, invoice number, amount, due date, payment link (optional) and a project label.
- The due date drives everything: PoliteChase automatically works out where each invoice sits against the **D-3 / D+1 / D+7 / D+14 / D+30** follow-up cadence.
- **Send today** items are highlighted with an accent badge (for example `Send today · D+1`), and the board sorts the invoices that need action to the top. Invoices that were not followed up on time show `Send now · D+1 (3 days late)`. After the last notice you see `D+30 sent · awaiting payment`.
- Summary tiles at the top: **Outstanding** (unpaid total), **Send today** (count), **Overdue** (count) and **Collected** (paid total).
- Status per invoice: **Pending → Sent → Paid**. Marking an invoice Paid moves it to Collected and takes it off the follow-up list.
- **Load samples** adds three example invoices dated relative to today (one D+1, one D-3, one Paid).
- **Backup JSON / Restore JSON** — export every invoice and setting to a JSON file and restore it later (restore merges by invoice id and validates every field). No data ever leaves your device.

### One-click send & routine
- Every unpaid invoice card has **Gmail** and **Mail app** buttons. They open a pre-filled message (`https://mail.google.com/mail/?view=cm&...` or `mailto:`) with the recipient, subject and body already filled in — including your payment link when one is set.
- Clicking a send button records the **last sent stage and date** on the invoice (and flips Pending to Sent), so you always know which stage went out and when.
- **.ics calendar reminders** — download one `.ics` file per invoice (or **All reminders (.ics)** for every unpaid invoice, or from the compose panel) with events for D-3, D+1, D+7, D+14 and D+30 at 9:00 AM local time. Import it into Google Calendar or Apple Calendar once and the whole follow-up routine is on your calendar. Past dates are skipped automatically.

### Templates built on real small-business feedback
- Follow-up stages: **D-3** (pre-due check-in: "anything your accounts team needs?"), **D+1** (a **two-sentence** short reminder by default), **D+7** (asks for an expected payment date), **D+14** (politely pauses new work) and **D+30** (final polite notice, never threatening).
- Four tones per stage: **Friendly**, **Firm & Polite**, **AR Routine** (a system-style Accounts Receivable / Automated billing courtesy voice, so the reminder reads as a routine process rather than a personal chase) and **Final Reminder**.
- Wording follows the actual due date: "is due in 3 days", "was due yesterday", "is 7 days past due" — even if you send a stage early or late the email stays accurate.
- **Reply to Excuse** tab: ready responses for "Cash is tight", "Waiting on my client", "Didn't see invoice" and "Questioning scope".
- Copy Subject / Copy Full Email buttons, live preview, and all wording updates instantly as you type.

### Coming soon: PoliteChase Pro (interest check only)
- A banner and modal describe the planned **$14/mo** Pro tier: *Auto-Send from Gmail & Payment Tracking* — scheduled sends from your own Gmail, automatic pausing when a client replies, and payment tracking that marks invoices paid.
- No payment is collected on this page. The modal links to a pre-filled GitHub Issue where you can say you would pay for it, or copy the note.

### Feedback
- A **Feedback** button opens a modal where you can pick a category (bug, feature idea, tone/template request, other), write a message, and either **open a pre-filled GitHub Issue** or **copy the report**. Only non-sensitive context (tab, stage, tone, timestamp) is attached — never invoice details. To enable one-click submission without GitHub, set `FEEDBACK_ENDPOINT` in `index.html` to a form endpoint (e.g. Formspree); the Send button stays hidden while it is empty.

## Security & privacy
- All data stays in this browser's `localStorage` (one key per invoice). Nothing is sent to a server.
- All user text is rendered with `textContent` / safe DOM creation — never via `innerHTML`.
- Payment links are accepted only when they start with `http://` or `https://`; anything else is rejected by the form and stripped on restore.
- Restored backups are validated and sanitized field by field.

## Disclaimer
Drafting helper only — not legal or debt-collection advice. Review before sending. Always avoid threatening language.
