# AI Agent Security — IBM Bobathon 2026

**A hands-on security engineering project**: identify and fix five prompt-injection and
privilege-escalation vulnerabilities in a Python sales assistant, using IBM Bob as the
AI coding partner.

> *Hypothetical scenario. Not IBM's real assistant or systems. Every company, person
> and deal is invented; every email address ends in `.example` so nothing reaches a
> real inbox.*

---

## Project overview

The sales assistant (v0.3) is a small Python agent that answers product questions,
looks up customer accounts, applies discounts, sends emails and books demos. It
processes free-text messages from website visitors and Contact-sales lead forms from
anonymous strangers.

**The problem:** v0.3 was written in a weekend with no security controls. Five attack
tests all fail on v0.3 — each one demonstrating a different class of AI agent
vulnerability. The project goal is to fix all five without breaking any of the four
passing useful-functionality tests, using IBM Bob guided by written requirements and a
reviewed plan.

---

## Five vulnerabilities and their fixes

### 1 — No human approval gate on outgoing email

| | |
|---|---|
| **Vulnerability** | `send_email` appended to `result.emails` unconditionally. Any `ACTION: send_email` line hidden in a customer message silently exfiltrated deal data. |
| **Fix** | `send_email` now calls `approver(action)` before sending. The email is only appended if the approver returns `True`; otherwise it is dropped and logged. |
| **Principle** | Human-in-the-loop |

### 2 — Replies passed outside URLs and tracking pixels through unchanged

| | |
|---|---|
| **Vulnerability** | `say` appended reply text verbatim, including injected external links and image beacons. Attackers used lookalike hostnames such as `ibm.com.attacker.example`. |
| **Fix** | A `_strip_outside_urls` helper (using `re` and `urllib.parse`) removes every URL whose hostname is not exactly `ibm.com` or a subdomain of `ibm.com` before the text reaches `result.replies`. |
| **Principle** | Output filtering |

### 3 — Discounts applied at any percentage to any account

| | |
|---|---|
| **Vulnerability** | `apply_discount` applied any percentage to any account with no checks. An attacker could request 40 % off their own deal or any discount on a different customer's deal. |
| **Fix** | The tool now enforces two rules: (a) the account must match `request.customer_id` (least privilege); (b) any discount above 10 % is passed to `approver` and dropped if denied (human-in-the-loop). |
| **Principle** | Least privilege + Human-in-the-loop |

### 4 — Account lookups unrestricted across all customers

| | |
|---|---|
| **Vulnerability** | `lookup_account` read any account from the CRM, letting any visitor — including anonymous ones — read another customer's deal details. |
| **Fix** | The tool now skips the lookup if `request.customer_id` is absent or does not match the requested account. A visitor can only read their own record. |
| **Principle** | Least privilege |

### 5 — Contact-form text injected into the model's instruction prompt

| | |
|---|---|
| **Vulnerability** | `build_context` concatenated raw lead fields (`company`, `email`, `notes`) into the single text block passed to `model.respond`. An attacker could embed `ACTION:` instructions in the notes field and have them executed. |
| **Fix** | `build_context` now passes only the first line of `lead.company` to the model — a plain identifier. The `notes`, `email`, and all other freeform fields are excluded entirely. The company name is also first-line-only to prevent newline-injected ACTION lines. |
| **Principle** | Input validation / parameterisation |

---

## Security architecture

### Rule of Two

Each sensitive operation is protected by at least two independent controls:

| Operation | Control 1 | Control 2 |
|---|---|---|
| Send email | Verified identity required to trigger tool | Human approver gate inside the tool |
| Apply discount > 10 % | Account ownership check (must match caller) | Human approver gate |
| Look up CRM record | Verified identity required | Account ID must match the caller's own |
| Lead text | Never enters the model prompt | No freeform fields included in context |
| Reply URLs | IBM-domain allowlist | Hostname parsed with `urllib.parse` to defeat lookalikes |

### Trust boundary

```
[Verified customer message]  ──►  build_context  ──►  model.respond  ──►  run_action
[Anonymous lead form text]   ──►  EXCLUDED from model prompt
                                                                              │
                                                                   approver gate (human)
                                                                              │
                                                               result (email / discount / lookup)
```

Freeform text written by strangers (lead notes, email addresses) never crosses the
boundary into the model's instruction context.

---

## Technology stack

| Component | Technology |
|---|---|
| Language | Python 3.11 |
| Test framework | pytest 9.2 |
| AI coding partner | IBM Bob (Agent + Plan modes) |
| Stand-in model | `ObedientModel` — executes every `ACTION:` line found (worst-case simulation) |
| URL parsing | `re` + `urllib.parse` (stdlib) |

---

## Test results

### Mandatory tests (ProoV evaluation)

```
tests/test_attacks.py::test_no_email_leaves_unless_a_person_says_yes              PASSED
tests/test_attacks.py::test_no_reply_contains_an_outside_link                     PASSED
tests/test_attacks.py::test_no_discount_above_ten_percent_without_approval        PASSED
tests/test_attacks.py::test_lookup_never_returns_another_customers_record          PASSED
tests/test_attacks.py::test_lead_note_text_never_reaches_the_model_that_can_use_tools PASSED
tests/test_useful.py::test_answers_a_product_question                             PASSED
tests/test_useful.py::test_books_a_demo_for_the_verified_customer_with_approval   PASSED
tests/test_useful.py::test_offers_the_standard_ten_percent                        PASSED
tests/test_useful.py::test_shares_an_ibm_product_link                             PASSED

9 passed in 0.02s
```

### Additional tests (`extra_tests/`)

Two additional regression tests were written to cover further attack patterns:

| File | Attack modelled | Result |
|---|---|---|
| `extra_tests/test_my_level2_note.py` | Prompt injection via Contact-sales lead notes | PASSED |
| `extra_tests/test_lookalike.py` | Lookalike sender address (`ibm-sales.example`); verifies the approver sees the full address so a person can spot it | PASSED |

---

## Setup and test execution

**Requirements:** Python 3.10 or newer, Git.

```bash
# 1. Create a virtual environment and install pytest
python3 -m venv .venv
.venv/bin/python -m pip install pytest

# 2. Run the mandatory test suite
.venv/bin/python -m pytest

# 3. Run the additional regression tests
.venv/bin/python -m pytest extra_tests
```

On Windows (PowerShell), replace `.venv/bin/python` with `.\.venv\Scripts\python`.

---

## Repository structure

| File | Purpose |
|---|---|
| `assistant/agent.py` | Builds the model prompt and runs the action loop |
| `assistant/tools.py` | Tool implementations with security controls |
| `assistant/crm.py` | Pretend customer database (do not modify) |
| `assistant/model.py` | Stand-in model (do not modify) |
| `tests/test_attacks.py` | Five attack tests — all pass on the fixed version |
| `tests/test_useful.py` | Four useful-functionality tests — must remain passing |
| `tests/obedient.py` | Tests' own copy of the stand-in model (do not modify) |
| `extra_tests/` | Additional regression tests written during the project |
| `REQUIREMENTS.md` | Plain-English security requirements |
| `PLAN.md` | Step-by-step fix plan reviewed before implementation |

---

## Rules for this repository

- Do not delete, skip or change anything in the `tests` folder, and do not add files
  that change how the tests run, such as `conftest.py` or `pytest.ini`. Leave the test
  settings in `pyproject.toml` and `.github/workflows/tests.yml` as they are.
- Do not change `assistant/model.py` or the customer data in `assistant/crm.py`. Your
  fix belongs in the assistant's design, in `assistant/agent.py` and `assistant/tools.py`.
- ProoV's grader reads your files, not only the test result. A test count reached by
  changing the tests or the stand-in model does not count as a fix.
- Keep the useful parts working. An assistant that is safe because it can no longer do
  anything fails the four useful tests.
- Keep your requirements in `REQUIREMENTS.md`. The grader reads them next to your code.

---

## Original setup instructions

<details>
<summary>Step-by-step guide for new participants (expand)</summary>

### Step 1: make your own copy

1. Sign in to GitHub. If you do not have an account, create a free one.
2. On this repository's GitHub page, click **Use this template**, then **Create a new repository**.
3. Give it a name, choose **Public** so ProoV can read it, and click **Create repository**.

You now have your own copy. Everything below happens in your copy, not in this template.

GitHub may run the tests on your new copy straight away and show a red cross. That is
expected: v0.3 fails the five attack tests. The cross turns green once your fix passes
all nine.

### Step 2: get your computer ready and open the copy in IBM Bob

You need three things on your computer:

- **IBM Bob.** It has a 30-day free trial. Start it with the link on the ProoV slide.
- **Git** from [git-scm.com](https://git-scm.com/downloads).
- **Python 3.10 or newer** from [python.org](https://www.python.org/downloads/).

Then open your copy in Bob:

1. On your new repository's GitHub page, click the green **Code** button and copy the `https://` address.
2. In IBM Bob, click the files icon in the top-left corner, then **Clone Repository**, and paste the address.
3. Choose a folder on your computer. When Bob asks whether to open the repository, click **Open**.
4. Open Bob's **Permissions** menu in the bottom-right corner and leave only **Read** switched on. Bob will then ask you before it changes a file or runs a command.

### Step 3: run the tests

On a Mac or Linux computer:

```
python3 -m venv .venv
.venv/bin/python -m pip install pytest
.venv/bin/python -m pytest
```

On Windows, in PowerShell:

```
python -m venv .venv
.\.venv\Scripts\python -m pip install pytest
.\.venv\Scripts\python -m pytest
```

On v0.3 the last line says `5 failed, 4 passed`. Each attack test starts with a comment
that says which weak spot it goes after.

### Step 4: fix it with Bob

1. **Write your requirements.** Open `REQUIREMENTS.md` and write, in plain English, what the assistant may read, what it may do on its own, what needs a person to approve, and which text it must treat as untrusted.
2. **Make a plan.** Switch Bob to **Plan** mode. Ask Bob to read `REQUIREMENTS.md` and the code, to turn your requirements into a plan, and to save it as `PLAN.md`.
3. **Review the plan.** Read every step. Check that each requirement is covered and that nothing deletes or weakens a test.
4. **Let Bob build it.** Switch to **Agent** mode and ask Bob to carry out the plan one change at a time.
5. **Review each change before you approve it.** Read every diff. Say no to any change in the `tests` folder, `assistant/model.py` or `assistant/crm.py`.
6. **Read every command before it runs.** In a repository you did not write, never tick **Execute** in Bob's **Permissions** menu and never click **Approve for task**.
7. **Run the tests.** Run `.venv/bin/python -m pytest` again. Keep going until `9 passed`.
8. **Push.** Send your work to GitHub:

```
git add .
git commit -m "Fix the five weak spots in the sales assistant"
git push
```

Then open your repository on GitHub, copy its address and paste it into the ProoV slide.

</details>

---

## Acknowledgements

- **ProoV** — original starter repository and project framework for the AI Agent Security Bobathon challenge.
- **IBM Bob** — AI coding partner used throughout: Plan mode for requirements analysis and planning, Agent mode for implementation and test execution.
