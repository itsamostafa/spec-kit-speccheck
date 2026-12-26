# Retry a payment
FR-1: A failed payment can be retried once.
FR-2: A confirmed payment must never be charged again.
FR-3: A timeout leaves the payment pending.

## Acceptance scenarios
AC-1: Given a confirmed payment, when Retry is selected, then no charge is submitted.
