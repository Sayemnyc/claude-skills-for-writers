# Example: invoice-email

## Input (initial invoice)

**Type:** Initial invoice.
**Client:** Anna Liu, owner of Brooklyn Bakery Co.
**Project:** Saturday outage diagnosis. Phase one wrapped.
**Invoice number:** 1042.
**Amount:** $3,250 (50% of $6,500 engagement).
**Due:** Net 15.
**Payment method:** ACH or Stripe link.

## Output (initial invoice)

### Subject line

Invoice #1042 - Saturday outage diagnosis - due Apr 24

### Email body

Hi Anna,

Attached is invoice #1042 for the first 50% of the diagnosis project we kicked off this week. Total is $3,250, due April 24.

Easiest path is the Stripe link in the invoice. If you prefer ACH, the details are on page two. Reply if you need me to send this directly to your AP team and I will resend.

The first round of system logs is in. I will have early notes for you Monday.

Sayem

### Notes for the sender

- Tone is friendly, which fits the relationship. Drop the "early notes Monday" line if there is no real update.
- Send Tuesday morning. Avoid Friday afternoon. Bakery clients with weekend ops triage emails on Mondays.
- Next nudge: a courtesy reminder April 21 (3 days before due) if no payment confirmation. Use the past-due structure if April 24 passes.

---

## Input (past-due first nudge, 5 days late)

**Type:** Past-due nudge, 5 days late.
**Client:** Same as above.
**Invoice:** #1042.
**Amount:** $3,250.

## Output (past-due first nudge)

### Subject line

Invoice #1042 - past due

### Email body

Hi Anna,

Following up on invoice #1042 from April 9. It is now 5 days past due.

Could you confirm timing for me? Happy to resend the link if it got lost in the inbox.

Sayem

### Notes for the sender

- This is the soft version. Tone is firm without being hostile. Five sentences max.
- If no reply by 14 days past due, send a firmer version. Drop the "happy to resend" line. Replace with "Could you give me a date by end of this week?"
- After the 14-day nudge, do not send another email. Pick up the phone.
