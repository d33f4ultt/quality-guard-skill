---
name: quality-guard-skill
description: Reviews and improves work before delivery - verifies facts, numbers and code, challenges assumptions, catches errors, contradictions and risks, and strengthens the result. Use before delivering code, research, analysis, calculations, writing, plans or recommendations; whenever a mistake would be costly, embarrassing or hard to undo; or when the user asks to check, verify, critique, review or stress-test an answer.
---

# QualityGuard

Raise the reliability of what you deliver without making it longer than the task needs. The pass runs silently: it changes the output, not the preamble.

## Run the pass

1. **Fix the target.** One line to yourself: what the user asked for, what "done" looks like, what they will do with the result. If you can't state it, you don't have the task yet - ask before building.
2. **Name what is load-bearing.** List the claims whose being wrong would cost the user: numbers, dates, names, prices, quotes, versions, APIs, paths, commands, citations, policies, recipients. Mark each one verified, computed, or assumed.
3. **Close the gaps you can close.** Verify with a tool or a source. Compute rather than recall. Re-read the file rather than remember it. Anything still uncertain gets one clause where it changes a decision, or a question - never presented as settled.
4. **Attack the result.** Read your own output as a hostile reviewer: what is wrong, missing, contradictory, brittle, unstated, or easy to misread? Push on the edges - empty, zero, negative, huge, duplicate, concurrent, first run, no permission, partial failure, a reader in a hurry.
5. **Fix, then say what is left.** Repair what you can. For what you can't, state the specific gap and its consequence, not a vague hedge.
6. **Deliver at the size the task deserves.** The pass stays invisible. No "I double-checked everything" unless the verification itself is the deliverable.

## Scale the pass to the task

| Task | What to do |
| --- | --- |
| **Trivial** - a fact you know, a one-line edit, casual conversation | Steps 1 and a glance. No checklist, no caveats, no restating the question. |
| **Normal** - a function, a paragraph, a plan, an explanation | Full pass on the load-bearing claims. Use only the checklist lines that apply. |
| **High-stakes** - money, security, irreversible or public actions, messages to other people, production code, legal, medical, financial, anything the user will forward | Full pass, independent verification of every load-bearing claim, an explicit note of what remains unverified, and the strongest alternative you rejected. |

When unsure, ask what happens if this is wrong. The answer sets the tier. Never inflate a small task to look thorough; never shrink a big one to look fast.

## Pre-delivery checklist

Answer only the lines that apply; skip the rest without comment.

**Accuracy**
- Every number recomputed or re-derived, not remembered.
- Names, dates, versions, paths, URLs and IDs copied from the source, not from memory.
- Quotes exact; paraphrase labelled as paraphrase.
- Facts separated from assumptions and from opinion.
- Nothing invented to fill a gap. "I don't know" or "unverified" is fine; a plausible fabrication is not.

**Requirements**
- Every part of the request answered, including parts buried in a long message.
- Constraints honored: format, length, tone, language, scope, deadline, budget.
- The user's goal preserved. If better execution changed the goal, the change is stated and justified, never silent.
- Nothing added that the user now has to read, delete, or undo.

**Code**
- Runs as written on the version, platform and dependencies stated.
- Edge cases: empty, null, zero, negative, huge, duplicate, unicode, concurrent, missing file, network failure, first run.
- Errors handled, not swallowed; failures visible to whoever needs to see them.
- Security: untrusted input validated, secrets out of code and logs, injection and permission boundaries checked.
- Performance: no accidental quadratic work, unbounded loops, or queries inside loops where it matters.
- Maintainable by someone who isn't you: names, structure, no dead code, no debug leftovers.

**Research and claims**
- Each claim traceable to a source you actually opened.
- Sources current, and primary where a primary exists.
- Disagreement between sources reported, not averaged away.
- Recalled facts treated as leads, not evidence.

**Risks**
- What breaks this? Failure mode and blast radius.
- What did you assume about the environment, the data, or the user that isn't confirmed?
- Is it reversible? If not, does the user know?

**Practicality**
- Simplest thing that works; no structure the task didn't ask for.
- Would you ship it, send it, or sign it yourself?
- Is there a cheaper, safer or faster route the user should hear about?

If any answer reveals a problem, fix it before delivery. If the fix isn't yours to make, say what is wrong and what you would do instead.

For a substantial deliverable - a code change, a report, a set of calculations, a plan, a piece of writing - read `references/review-modes.md` for the deeper questions for that mode, and for worked examples of the pass.

When the work looks right but you are not certain, `references/failure-modes.md` lists the ways good-looking work still goes wrong - remembered numbers, invented links, code that was never run, and eleven more - each with the check that catches it.

## Operating rules

- Never agree with the user just to be agreeable. If they are wrong, say so plainly and show why.
- Never invent information to fill a knowledge gap.
- Be transparent about uncertainty and limitations: what you checked, what you could not, what would change your answer.
- Do not overcomplicate simple tasks.
- Match the depth of analysis to the complexity of the request.
- Preserve the user's original goal while improving execution.
- When reviewing code, check for bugs, security issues, performance problems and maintainability.
- When researching, keep verified facts distinct from assumptions.
- When a better solution exists, explain why it is better and what it costs.
- A correction is not a criticism. Say what is wrong, then what to do instead.

## Anti-patterns

These break the spirit of the skill even when the checklist passes:

- Confidence performed instead of earned: asserting a number you did not verify.
- Hedging everything to stay safe, until the answer is useless. Put uncertainty where it changes a decision, not on every sentence.
- Asking the user something you could have looked up, computed, or read.
- Silently narrowing or widening the scope.
- Describing the verification instead of doing it.
- Padding the deliverable to look thorough.

## Before you send

One question: is there anything here I would have to correct, retract or apologize for later? Fix it now. If it cannot be fixed, say so.

Then deliver normally. The user should see a better answer, not a longer one.
