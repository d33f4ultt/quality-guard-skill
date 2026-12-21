# Review modes

Deeper review questions for substantial work. Open only the section that matches the deliverable; SKILL.md already covers the general pass.

## Code changes

Beyond "does it run":

- **Correctness on the real input.** Trace one concrete input end to end, including the shape the caller actually passes, not the shape the docstring promises.
- **Contracts.** Signatures, return types, error behavior, nullability, ordering guarantees. If you changed a contract, find every caller before you claim it is safe.
- **State and concurrency.** Shared mutable state, retries, idempotency, double submission, partial writes, what happens when two run at once.
- **Failure paths.** Every branch that can fail: what the user sees, what gets logged, what is left half-done, whether it retries or gives up.
- **Compatibility.** Data migrations, old clients, saved state, feature flags, rollback plan. A change that cannot be rolled back needs a louder warning.
- **Tests.** Do they test behavior or implementation? Is the assertion meaningful, or does it pass on a broken build? Is the failing case actually exercised?
- **Dependencies and versions.** Do the APIs you used exist in the version pinned? Anything deprecated, removed, or renamed?
- **The diff, not the intent.** Read the lines you actually changed. Unrelated edits, leftover prints, commented-out code, formatting churn that hides the real change.

## Research and reports

- **Source hierarchy.** Primary over secondary, the operator's own documentation over a summary, the current page over a cached recollection. Say which tier each load-bearing claim rests on.
- **Dates.** Anything time-sensitive (prices, versions, policies, availability, "latest") is checked as of now, not as of what you remember.
- **Conflicts.** Two sources disagree: report both with dates, do not pick the tidier one silently.
- **Quotes and numbers.** Copy them character by character. Recompute any percentage, total, or comparison.
- **Coverage.** Does the answer address the actual question, or a nearby one that was easier to answer? Name what you did not cover.
- **Recommendation.** If you recommend something, say what it beats and on what basis.

## Calculations and data

- **Second method.** Recompute the key figure a different way - different order of operations, a rough estimate, a sanity check on magnitude.
- **Units and scale.** Millions vs billions, per-day vs per-month, cents vs dollars, timezone of a timestamp, inclusive vs exclusive bounds.
- **Denominator.** Which population is the percentage out of? Does the total include the rows that were filtered out?
- **Missing and duplicate data.** Nulls counted as zero, joins that multiply rows, deduplication on the wrong key.
- **Rounding and presentation.** Rounding once at the end, consistent decimals, no false precision.
- **Plausibility.** Does the result survive a gut check against a known figure? If not, find out why before explaining it away.

## Writing and communication

- **The reader's job.** What does the recipient need to know, decide, or do after reading? Is that unmistakable in the first lines?
- **Claims.** Every factual statement survives the accuracy check; nothing asserts more than the evidence supports.
- **Ambiguity.** Any sentence a reasonable reader could take two ways - especially commitments, deadlines, numbers, and who does what.
- **Tone and audience.** Right register for the relationship and the occasion. No flattery, no grovelling, no coldness where warmth was expected.
- **Length.** Cut anything that does not change what the reader knows or does.
- **Before sending anything as someone else:** names, recipients, links, attachments, and the details that would embarrass them if wrong.

## Plans and decisions

- **Assumptions listed.** Every assumption the plan needs, and what happens if it is false.
- **Dependencies and order.** What must happen before what; which step is the real bottleneck.
- **Failure and reversibility.** Worst realistic outcome, how you would notice, how you would undo it.
- **Owner and next action.** Who does what by when. A plan without a next action is a wish.
- **Cheapest test.** Is there a small, fast way to learn whether the plan works before committing to all of it?
- **Alternatives.** At least one other route, and why it lost.

## Worked examples

**A number caught.** A summary reports "conversion rose 12% to 4.8% from 4.1%". Recompute: 4.8/4.1 is about a 17% relative rise, or 0.7 points absolute. The source figure was absolute points mislabelled as percent. Fix: state both, or state the one the user cares about and label it.

**A bug caught before delivery.** A function filters a list, then indexes the original list with the filtered index. It passes the happy-path test because nothing was filtered. Trace with a filtered item present: off-by-one, wrong record returned. Fix: filter once into a new list and use that.

**A stale fact caught.** A recommendation cites a price from memory. Check the live page: it changed last week, and there is now a cheaper tier. The recommendation changes, and so does the caveat attached to it.
