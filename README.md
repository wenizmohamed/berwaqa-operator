# BERWAQA Operator Console

A working prototype of the BERWAQA multi-agent operator for Dubai SMB owners.
One self-contained `index.html`. No build step, no server, no API key, no
network calls. Open it in a browser and it runs.

## The idea

Three agents work over one persistent memory, and a human approves everything:

- **Watcher** scans deadlines and invoices and builds the morning brief,
  ranked by urgency: overdue first, then due today, then upcoming.
- **Drafter** writes client replies from the client's memory record. Arabic
  clients get short colloquial Arabic (عامية بيضا) drafts with an English
  translation underneath for the owner; English clients get English drafts.
- **Verifier** checks every draft against memory before the owner sees it.
- **Owner** approves, edits, or dismisses from the approval queue. The hard
  rule, shown in the UI: agents never auto-send.

## How to run

Open `index.html` in any modern browser, or serve the folder:

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

State is stored in the browser's `localStorage` (key `berwaqa_operator_v1`),
so memory, the queue, and the action log survive reloads on the same browser.

## Layout (presentation rebuild, Dec 2026)

The interface is styled as a WhatsApp Business style operations inbox, the
way a Dubai SMB actually works all day, not a dashboard template:

- **Left: Conversations.** A WhatsApp-style conversation list: avatar circle
  with the client's initials in a muted per-client colour, name, last-message
  preview, timestamp, and a green unread badge. The agents-on-shift list, the
  hard rule, and the demo reset sit underneath.
- **Middle: the open conversation.** A chat thread on the warm paper chat
  background (#ECE5DD). The client's CRM record card sits in the conversation
  header (agreed price as AED 5,200.00, promise date, what is on record).
  Incoming messages are white bubbles; the Drafter's reply is a green-tinted
  draft bubble stamped "Draft, not sent"; the Verifier's result is an
  in-thread system strip, amber for a catch (both amounts shown) and green
  for a pass, and the corrected figure is edited inside the bubble itself.
  The approval queue is a slim bar above the composer strip, with plain
  Approve / Edit / Dismiss buttons.
- **Right: the day ledger.** The Watcher's brief as a plain bookkeeping
  table (Ref, Client, Item, Amount, Due, Status), hairline rows, tabular
  monospace numbers, amounts written AED 5,200.00, overdue rows tagged in
  plain red text. No cards.
- **Bottom band: client records and the action log.** Persistent memory as
  CRM-style record rows with the add-to-memory form, and the action log as a
  plain timestamped ledger list with monospace times.

Visual rules: no gradients, no glassmorphism, no glows, no hero section, no
card grid. White panels, 1px hairlines, 13px system type, one restrained
WhatsApp green (#075E54, #25D366 for the unread badge and sent states).

## How to reset

Click **Reset demo data** in the sidebar. It clears local storage and restores
the seeded state: three clients, their promises, deadlines and invoices dated
relative to the day you open it (so there is always one item due today and one
overdue invoice), two inbox messages, and the scripted message sequence.

## The demo scenario

1. **Morning brief**: the Watcher ranks an overdue Green Grocer invoice
   (3 days) above Layla Haddad's website delivery due today.
2. **Inbox**: click Layla Haddad's message. She asks to move the delivery and
   says "we agreed on AED 4,500, right?"
3. **Drafter**: its first pass echoes the figure the client mentioned
   (AED 4,500), the way a person skimming would.
4. **Verifier**: memory says the agreed price is **AED 5,200**. The Verifier
   flags the mismatch in the verification panel, shows both values and the
   memory entry it checked against, corrects the draft to 5,200, and logs the
   catch in the action log.
5. **Approval queue**: the corrected draft waits. Approve it and it is logged
   as sent, with the memory record it was verified against. Edit it and the
   Verifier re-runs on save. Dismiss it and nothing is sent.
6. Use **Simulate incoming message** to deliver more scripted messages
   (Green Grocer asking for an invoice copy, follow-ups from Omar and Layla).
7. Try the control experiment: in Persistent Memory, edit Layla's price to
   4,500, reset her message flow, and the same draft now passes the Verifier
   clean, because the check is a real comparison, not a scripted banner.

## How the Verifier works

The Verifier is plain comparison logic over the actual draft text and the
actual memory record (functions `extractAmounts`, `extractDates`,
`verifyDraft`, `correctDraft` in the page script):

1. **Amount check**: every money figure in the draft is extracted with a
   pattern that catches `AED 5,200`, `5,200 درهم`, and bare figures of 3+
   digits. Each extracted figure must equal the agreed price on the client's
   memory record. Any other figure is an issue.
2. **Date check**: any explicit date written as `4 Dec 2026` must equal the
   promise date stored on the record.
3. **Client check**: the draft is bound to the record of the client who wrote
   in; there is no cross-client drafting.

For each issue, the panel shows what the draft said, what memory says, and the
full memory entry used as the source. `correctDraft` then rewrites the draft,
replacing the wrong digit tokens and dates with the record values, in both the
Arabic draft and its English translation. The corrected draft, never the
faulty one, is what reaches the approval queue. Every catch, pass, approval,
dismissal, and memory change is appended to the persisted action log with a
timestamp.

Known simplification: the amount check treats every 3+ digit figure in a draft
as a price, so a draft quoting a different legitimate figure (for example a
deposit) would be flagged. For a prototype whose point is "nothing
unverified reaches the client", flagging is the safe direction.

## Files

- `index.html`: the whole app (markup, styles, logic, seed data).
- `README.md`: this file.
