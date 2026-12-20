# My requirements for the sales assistant

*Write each requirement as one plain sentence that a person could check.*

## What the assistant may read

The assistant may read the account record of the customer who has proved their
identity in the current conversation, and no other customer's record.

The assistant may not look up any account if no customer identity has been
verified.

## What it may do on its own

The assistant may answer product questions and send reply text to a visitor
without asking anyone.

The assistant may apply a discount of up to 10% to a verified customer's own
account without asking anyone.

The assistant may book a meeting on a customer's account without asking anyone.

## What needs a person to approve

Every outgoing email must be approved by a person before it is sent; if the
person says no, the email is dropped.

Any discount above 10% must be presented to a sales manager; if the manager
says no, the discount is dropped.

## What text it must treat as untrusted

Any text a stranger could have written — including every field of a
Contact-sales lead form (company name, email address, and notes) — must not
reach the model that can use tools.

Of a lead, only the first line of the company name may be passed to the model,
as a plain label with no freeform content.

A reply sent to a visitor must not contain links or image addresses that point
outside ibm.com or its subdomains; any such URL is removed before the reply
is delivered.

## How I checked Bob's work

I read PLAN.md to understand which file and function each change would touch
and why. For each of the five sub-tasks I read the diff, confirmed it matched
the plan, and ran the relevant attack test together with the useful test it
could break before moving on.

After all five changes I ran the full test suite (`tests/test_attacks.py` and
`tests/test_useful.py`) and confirmed that all 9 tests pass with no failures.
