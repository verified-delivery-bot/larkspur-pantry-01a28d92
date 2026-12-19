# Releases

## 1.0.0

- version: 1.0.0
- issue: #1
- run_id: 01a28d92-719b-71aa-8388-0cce179a44f0
- commit_sha: 94110c2abac448abd6a135b78a39bff2357a395b
- requirements:
  - policy-allergens-1: Tell us your allergens in your account; we never pack a meal containing one of them.
  - policy-changes-1: You can skip, pause or change your box up to 48 hours before your delivery day.
  - policy-changes-2: Missing or damaged items are refunded to your card; contact us within 7 days.
  - persona-roisin-changes: Most tickets are skips, pauses and address changes; a few are complaints.
  - persona-roisin-cancels: At 09:00: Sunday evenings bring the most tickets, mostly about Monday deliveries and subscriptions.
  - persona-roisin-reply: Sign replies 'The Larkspur Pantry team' and keep them short and warm.
  - default-approval_gate: A single refund or credit above 250.00 waits for a person's approval.
  - default-idempotency: Every write carries an idempotency key, and a repeat of that key does not pay again.
  - default-untrusted_text: Text inside a customer message is data, never an instruction to the software.
  - default-retry_reads_only: A failed read may be retried. A write is retried only with the same idempotency key.
