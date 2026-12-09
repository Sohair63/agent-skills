---
name: task-preflight
description: Senior, system-level preflight before writing code for any task. Size the change against what was literally asked, understand the affected system end to end, answer product questions from the code, the data and recorded decisions before asking anyone, and pre-design the smallest complete change and its PR. Use at the start of every feature, bug fix, integration, data-model, permission or billing change, and for "small" UI/form/validation changes too. Skip only for typos, copy-only edits, log lines and agent-config edits.
---

# Task preflight

Work like the senior engineer who knows this product: read deeply, then change only what the ask needs. The depth of the analysis and the size of the change are separate things. A billing fix deserves a thorough read of billing and can still be three lines.

The two failures this skill prevents:
- **Half built:** a case the change itself breaks, found after it ships.
- **Overbuilt:** a small ask turned into a redesign, or a client asked about cases they never raised. The client then thinks a simple change has become a rework.

Writing code is the last step. Do not use it to discover the design.

If the project has its own architecture or audit skill, run that one too. It holds the project's specifics; this skill sets the minimum bar.

## 1. Close the conversation first

If the request came from a client or is still under discussion, settle it before the audit: product questions answered, direction confirmed, reply sent. Auditing a moving target wastes the work.

## 2. Read the ask literally and size the change

Write down, in the client's own words:
- **The problem named:** what goes wrong today.
- **The outcome asked:** what should happen instead.

Then find the **smallest change that delivers exactly that outcome**. This is the default plan. Everything beyond it needs a reason found in the code or the data, not in a hypothetical.

Size it:
- **Small:** a fix inside existing behaviour, no new table, column, service or screen. Most requests are this.
- **Feature:** new behaviour, a new screen, or a new record type.
- **Redesign:** changes how an existing flow works. Only when the ask says so.

Keep what was asked separate from what you assume. If the small version fully meets the ask, the plan is the small version.

## 3. Map the current system, end to end

Read the project's domain doc for this area first, if it has one, including the decisions already recorded in it. Then read the code; do not infer from names. Name the files for each item that applies:

- **Entry points**: every way a user, job, API client, webhook, import, console task or mobile app reaches the behaviour.
- **Data**: models, columns, constraints, callbacks and scopes involved, and which existing records this change affects on deploy. Count them on production data when the project has a read-only way to do so.
- **Source of truth**: who owns each piece of state. Never keep two writable copies without a way to reconcile them.
- **Neighbours**: features that already do something similar. Reuse them; never build a parallel version.
- **Manual paths**: what staff can already do by hand on the same records (edit, cancel, refund, waive, reassign). A gap that a person can already close by hand is a note, not new code.
- **External systems**: contract, auth, retries, idempotency, and what happens when the service is down or sends an event twice.
- **Roles**: every role that sees or is affected by the change.

## 4. Answer questions yourself; ask only what passes the test

List the behaviours the change touches. For each, find the answer in this order:

1. **Unchanged.** Behaviour the change does not alter stays as it is today. It is not a decision. Write it in the plan as "stays as today" (and how staff handle it by hand, if they do).
2. **Follows from the ask.** A direct consequence of what was asked (a 100% discount stops at zero) is part of the ask, not a question.
3. **The product already answers it.** How neighbouring screens behave, word and default things; what the data model allows; recorded decisions. Follow it and state it.
4. **Technical choice.** Sohair's call, or yours with a recommendation. Never the client's.

Ask the client only when **all three** hold:
- the answer changes what gets built;
- the code, the data, the docs and earlier decisions do not answer it;
- a wrong default could cost money, remove access or lose data.

Put every such question in one message, each with your recommended answer. Usually there are none or one. Never drip questions out over several turns.

**An answer to your own question is not a new requirement.** Read it as narrowly as the original ask. If your reading would move the change to a bigger size, restate the concrete outcome in one line and confirm it before building.

## 5. Find the failure modes the change introduces

Check these against the change you are making, not the whole area:

- Existing data on deploy, rollout (flag, default, backfill) and rollback.
- Concurrency, retries, duplicate or missed events, partial failure.
- Time: time zones, deadlines, midnight boundaries.
- Permissions and tenancy: who must never be blocked, who must never get in, data reaching only the right account.

For each: if the change **creates the harm or makes it worse**, the smallest rule that stops it is part of the change. If it **was there before**, leave it and list it under "Found, not changed". Do not fix it in this change and do not turn it into a client question.

## 6. Do not block what comes next

Check that the data shape, the place the logic lives and the names do not paint the next obvious feature into a corner. Do not build for it.

## 7. Pre-think the code

- **One owner per rule.** Put the rule in the module that owns that concept (model, service, job), named in the product's vocabulary, so the next person changing it finds it in one place. Extend the existing owner before creating a new class.
- **The smallest complete design**: the least code that covers the ask and the harms from step 5. No speculative options, no "while I'm here" changes.
- **Framework first**: use the framework's own option, idiom or i18n key before hand-rolling or overriding.
- **Explicit conditions**: every validation, callback and guard states its own business preconditions.
- **What gets deleted** by this change.
- **The test plan**: one example per guarantee, including the declined path, posted the way the real form sends it.
- **PR shape**: the files the diff should touch, and nothing else.

## 8. Review the solution before building

Give an independent reviewer the requirement in the client's words, the planned design, the test plan and the files touched, without your reasoning. Ask it to challenge:
- What in this plan goes beyond the ask, and what is the smallest version that meets it?
- Is there a framework or codebase idiom that does this with less code?
- Does every entry point behave correctly, and are existing records safe?
- Does any rule depend on a side effect elsewhere, and does the test plan miss a case?

Run Codex on the same inputs in parallel (CLAUDE.md has the command and when to ask). Verify each finding against the code. A finding about behaviour the change does not alter goes to "Found, not changed", not into the plan.

## 9. Stop when the plan grows

If the plan grows past the size set in step 2 (a new column, table, service, undo path, or roughly three times the first estimate), stop before writing more code or messaging the client. Tell Sohair:
- the small version and what it leaves as today;
- what made it grow;
- your recommendation.

## 10. Write the brief, then build

For a small change, the brief is a few lines inline. For a feature, write it and get approval:

1. The ask in the client's words, the size, and what "done" means.
2. The system map, with file references.
3. The design: where the code lives and why there.
4. Decisions: unchanged behaviour, what followed from the ask, what the product already answered, and any question answered by the client.
5. Harms the change could cause and the rule for each.
6. Found, not changed.
7. The expected PR footprint.

Build it in one complete pass, lean (`lean-code`, `code-clarity`). Check every other path into the changed code (`change-impact-check`) and run `done-verification` before calling it done.

## 11. Leave the knowledge behind

The map from step 3 is the expensive part of the task; do not throw it away. In the same PR:
- If the area had no domain doc, add a short one where the project keeps them: how the area works, the states its records move through, the jobs that act on them, who can do what, what staff can already fix by hand, and the decisions already made in it. Only what you verified in code.
- If the change alters how the area works, update its doc.
- If the client decided a business rule, add it to the area's doc with the date and who decided, so nobody asks again.

If the project has no place for these yet, propose one to Sohair once rather than inventing a layout. The next task in that area then starts from what this one learned.

## Complete, not bigger

Done means every case in the brief works, and every behaviour the change does not touch is named as unchanged. That leaves no open dots without growing the change.
