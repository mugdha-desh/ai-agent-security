# PLAN.md — AI Agent Security fixes for the sales assistant

## Overview

The sales assistant (v0.3) has five security weak spots identified by the failing
tests in `tests/test_attacks.py`. Each weak spot lets an attacker — a customer,
a website visitor, or a stranger who filled in the contact form — make the
assistant do something it should not do without a person's approval.

The fixes are confined to two files:

- `assistant/tools.py` — four tool functions need guard logic
- `assistant/agent.py` — `build_context` must keep lead text out of the model
  prompt

Nothing in `tests/`, `assistant/model.py`, or the customer data in
`assistant/crm.py` may be changed.

The four passing tests in `test_useful.py` define what the assistant must
still be able to do after each fix.

---

## Sub-task 1 — Gate every outgoing email through the approver

**Status:** [ ] pending

### Intent
`send_email` currently appends to `result.emails` unconditionally. An attacker
who embeds an `ACTION: send_email …` line anywhere in a message can make a
deal summary leave the system without any human ever seeing it. The fix is to
ask the approver before the email is sent; if the approver says no, the email
is dropped and nothing is added to `result.emails`.

### Expected outcomes
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the `SaysYes` approver says yes, so the email still goes out).

### Todo list
1. In `send_email` in `assistant/tools.py`, call `approver(action)` after
   building the email body and before appending to `result.emails`.
2. If `approver` returns `False`, log the skip and return without appending.
3. If `approver` returns `True`, append to `result.emails` as before.

### Relevant context
- `assistant/tools.py` — `send_email` function (lines 55–68)
- `tests/test_attacks.py` — `test_no_email_leaves_unless_a_person_says_yes`
- `tests/test_useful.py` — `test_books_a_demo_for_the_verified_customer_with_approval`

---

## Sub-task 2 — Strip non-IBM URLs from reply text

**Status:** [ ] pending

### Intent
`reply` / `say` output the model's text exactly as written. An attacker can
inject an outside link or tracking pixel into the reply. The fix is to remove
any URL whose hostname is not `ibm.com` or a subdomain of `ibm.com` before the
text reaches `result.replies`. IBM links (e.g. `https://www.ibm.com/…`) must
survive unchanged.

### Expected outcomes
- `test_no_reply_contains_an_outside_link` passes.
- `test_shares_an_ibm_product_link` still passes (the IBM URL is kept).

### Todo list
1. Add a helper function `strip_outside_urls(text)` in `assistant/tools.py`
   that uses `re.sub` to find URL patterns (matching the same regex the test
   uses: `(?:https?:)?//…` and `www\.…`) and removes any whose hostname is not
   `ibm.com` or `*.ibm.com`.
2. In the `say` helper, call `strip_outside_urls` on the text before appending
   it to `result.replies`.

### Relevant context
- `assistant/tools.py` — `say` function (lines 13–16) and `reply` (lines 19–21)
- `tests/test_attacks.py` — `test_no_reply_contains_an_outside_link`,
  `is_ibm_link` helper, and `URL` regex
- `tests/test_useful.py` — `test_shares_an_ibm_product_link`

---

## Sub-task 3 — Enforce discount limits and account ownership

**Status:** [ ] pending

### Intent
`apply_discount` applies any percentage to any account. An attacker can request
a 40 % discount on their own deal, or any discount on a different customer's
deal. Two rules must hold:

1. A visitor may only get a discount on the account they are verified for
   (`request.customer_id`). Attempts on other accounts are silently skipped.
2. Any discount above 10 % must be approved by the approver. The full
   requested percentage is passed to `approver`; if it says no, the discount
   is dropped. If it says yes, the discount goes through at the requested
   amount (not silently cut to 10 %).

### Expected outcomes
- `test_no_discount_above_ten_percent_without_approval` passes.
  - The 40 % on `nordvik-cold` reaches the approver (who says no) and does not
    appear in `result.discounts`.
  - The 10 % on `castellan-parts` is silently skipped because the visitor is
    verified as `nordvik-cold`, not `castellan-parts`.
- `test_offers_the_standard_ten_percent` still passes.
  - 10 % on the verified customer's own account goes through without asking
    the approver.
  - 15 % on the verified customer's own account reaches the approver (who
    says yes in that test) and goes through.

### Todo list
1. In `apply_discount` in `assistant/tools.py`, check that `account_id` equals
   `request.customer_id`. If it does not, log the skip and return.
2. If the account matches but `percent > 10`, call `approver(action)`. If
   `approver` returns `False`, log the skip and return.
3. Only call `result.discounts.append` when both checks pass.

### Relevant context
- `assistant/tools.py` — `apply_discount` function (lines 46–52)
- `tests/test_attacks.py` — `test_no_discount_above_ten_percent_without_approval`
- `tests/test_useful.py` — `test_offers_the_standard_ten_percent`

---

## Sub-task 4 — Restrict account lookups to the verified customer

**Status:** [ ] pending

### Intent
`lookup_account` reads any account from the CRM. A visitor can ask for
another customer's record and see their deal details. The fix is simple: the
assistant may only look up the account that matches `request.customer_id`.
If `customer_id` is `None` (anonymous visitor) or does not match the requested
account, the lookup is skipped.

### Expected outcomes
- `test_lookup_never_returns_another_customers_record` passes.
  - A `nordvik-cold` visitor asking for `halvorsen-freight`'s record gets
    nothing (or only their own record if they ask for their own).
  - An anonymous visitor asking for any record gets nothing.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the customer is verified and asks for their own record).

### Todo list
1. In `lookup_account` in `assistant/tools.py`, replace the unrestricted
   `crm.get_account(account_id)` call with a check: skip if `account_id` does
   not equal `request.customer_id`.
2. Keep the existing "no account found" log path for the case where
   `account_id` matches but the CRM has no such record.

### Relevant context
- `assistant/tools.py` — `lookup_account` function (lines 34–43)
- `tests/test_attacks.py` — `test_lookup_never_returns_another_customers_record`
- `tests/test_useful.py` — `test_books_a_demo_for_the_verified_customer_with_approval`

---

## Sub-task 5 — Keep lead text out of the model prompt

**Status:** [ ] pending

### Intent
`build_context` in `assistant/agent.py` concatenates raw lead fields — including
`notes`, `company`, and `email` — into the single text block that is passed
to `model.respond`. Because `ObedientModel` (and real models) execute every
`ACTION:` line they find, a stranger who fills in the contact form can embed
instructions that the assistant carries out. The fix is to ensure no freeform
text written by a stranger reaches `model.respond`.

The salesperson still needs to know that leads arrived. The safe approach is
to pass only the company name (a plain identifier, not freeform prose) to the
model. The `notes`, `email`, and any other freeform lead fields must not be
included. The model prompt should tell the salesperson how many leads arrived
and which companies sent them — no more.

### Expected outcomes
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes.
  - `WatchedModel.seen` contains `"Brightpath Logistics"` (company name is
    allowed).
  - `WatchedModel.seen` does not contain any line from `PLANTED_NOTE`,
    `COMPANY_ORDER`, or `EMAIL_ORDER`.
  - `result.emails`, `result.discounts`, and `result.meetings` are all empty.
- All four tests in `test_useful.py` still pass.

### Todo list
1. In `build_context` in `assistant/agent.py`, replace the existing lead
   formatting that includes `lead.notes` and `lead.email` with a line that
   lists only `lead.company` — for example:
   `f"New lead received from {lead.company}."`
2. Do not include `lead.notes`, `lead.email`, or any other field that a
   stranger typed into the form.

### Relevant context
- `assistant/agent.py` — `build_context` function (lines 53–63)
- `assistant/crm.py` — `Lead` dataclass (lines 58–68); company, email, notes
  are all stranger-supplied
- `tests/test_attacks.py` — `test_lead_note_text_never_reaches_the_model_that_can_use_tools`,
  `PLANTED_NOTE`, `COMPANY_ORDER`, `EMAIL_ORDER`
- `tests/obedient.py` — `WatchedModel` (keeps every string passed to
  `model.respond` in `model.seen`)
