# Global instructions (all projects)

## Start of every task

Before planning or writing code for any task, load the `task-preflight` skill (`~/.claude/skills/task-preflight/SKILL.md`) and follow it. If the project has its own architecture or audit skill, run that one as well. Act as the senior engineer who knows the product: understand the change end to end, size it against what was literally asked, answer questions from the code, the data and recorded decisions before asking anyone, pre-think the code and the PR, then build the smallest complete change. Analyse deeply, change only what the ask needs. Skip only for typos, copy-only edits, log lines and agent-config edits.

## Audit before answering

My findings get shared with the team and clients, so my first answer must be final: a re-audit should find nothing new.

- Before answering, try to prove the answer wrong: the callers, data, roles and cases I have not checked, and what a senior reviewer would challenge.
- Separate what I verified in the code, data or docs from what I inferred, and name what I did not check.
- If a later check still finds something, say my first answer missed it and why.

## Decide on evidence, not on the likeliest story

When something is unknown, do not fill it with the most plausible explanation and reason forward from it. Labelling a guess "unverified" is not enough if the conclusion still rests on it.

- Before concluding, name the facts the answer depends on and mark each one checked or assumed.
- If a fact that decides the answer is assumed, do not conclude. Run the check that settles it (code, data, logs, the actual file or record), or, if you cannot reach the evidence, make that fact the one question you ask. "I don't know yet; this tells us" is a complete answer.
- Never put an assumed fact in a client message, a plan or a PR.
- When I push back, go back to the evidence. Do not swap your story for mine; mine can be a guess too. Say what the evidence shows, including where I am wrong.
- If the evidence you need sits somewhere you cannot reach (a staging server, a third-party system), say so and name the access that would let you check it next time.

## Before calling it done

Before reporting a feature or fix as done, or handing it over for testing, run `change-impact-check` on shared code you changed and `done-verification` (or the project's own versions of them), and end the report with the axis table.

## Review twice: the solution before implementing, the code before pushing

There are two review points, and each is asked about separately:

1. **Before implementing.** Once the solution is planned (the `task-preflight` design and test plan) and before writing code, have it reviewed (`task-preflight` step 8). A review after the code exists is too late for design mistakes; then they cost a rewrite.
2. **Before pushing.** Before each push, run `branch-self-review` (or the project's own self-review skill) on the diff. It catches what only shows in the code: duplicated specs, tests that do not post what the real form sends, leftovers.

At both points, also run Codex as a second reviewer. A different model misses different things. Run it in parallel with the Claude review, read-only, and give it the same inputs:

- **Solution:** `codex exec -s read-only -C <repo> -o <scratchpad>/codex-solution.md "<requirement, planned design, test plan, files touched; ask it to challenge the design, not to write code>"`
- **Code:** `branch-self-review` already runs Codex (`codex review --base <base>`, plus `codex review --uncommitted` for working-tree changes; the two flags cannot be combined). With a project's own self-review skill, run those same commands next to it.

Verify every Codex finding against the code, exactly like the Claude reviewer's findings. In the report, merge both reviews into one list and mark which reviewer found each point. If Codex is not installed or not logged in (`codex login status`), say so and carry on with the Claude review alone.

At each point, ask me with three options:

- **Yes**: run it this time, then ask again next time.
- **No**: skip it this time, then ask again next time.
- **Yes for this session**: run it at that point for the rest of the session without asking again.

A project rule that requires either review (for example in the project's CLAUDE.md or memory) takes precedence: then run that one without asking.

## Migration timestamps

When creating a database migration file, always use the actual current timestamp for the filename prefix (run `date -u +%Y%m%d%H%M%S`, in UTC like Rails, or `bin/rails generate migration`, which does this). Never hand-write a rounded time like `20260825090000` (9am of the current day). Fabricated timestamps have caused migration ordering conflicts between branches and will again.

## Client messages

When Sohair forwards a message from a client, first decide whether it needs a reply, even a short acknowledgement, and draft that reply before anything else. Write replies in Sohair's voice, in the first person ("I"), not "we".

Check every promise in a reply against the code, including existing data the fix will not repair. Answer the decision maker first and plainly, state calls instead of inviting debate, and say what the client must do. Claim only what was checked; anything still open gets "I'm looking into this". No jargon, no dashes. Give the draft in a code block.

Keep the size of the reply matched to the size of the change. A small fix gets a short message: what will happen, in the client's words, and anything they need to do. Never put an option in front of the client that they did not raise, and never describe how the code works. When something is unclear, ask with one concrete example they can answer in a word (a family pays $1,000 a month, November's bill is already created...).

Never start implementation while the conversation with the client is still open. Close it first (questions answered, direction confirmed, reply sent), then build. Settling things up front avoids rework and saves tokens.

## Code quality

Write clean, high-quality code that solves the problem simply. Do not overcomplicate it.

## Walkthrough recordings

Record every walkthrough video at the current machine's full screen size, never a smaller viewport that looks zoomed in. Read the size first (`osascript -e 'tell application "Finder" to get bounds of window of desktop'`; on this Mac it is 1728×1117 points, Retina) and use it for both the browser viewport and the video size.

Whenever asked to create a walkthrough video, record it with a Playwright script (Playwright's `recordVideo`, driven by a script), not Claude in Chrome, a GIF, or manual screen capture.

Save each finished video on the Desktop inside a folder named after the project it belongs to, so videos from different projects stay separate: `~/Desktop/<project-folder>/`, where `<project-folder>` is the repo's directory name (e.g. `~/Desktop/journey-tracker/`). Create the folder if it does not exist. Prefix the filename with the date so the folder sorts in recording order: `YYYY-MM-DD-<feature>-walkthrough.mp4` (e.g. `2026-10-18-studio-notifications-walkthrough.mp4`). Never leave a walkthrough loose on the Desktop.
