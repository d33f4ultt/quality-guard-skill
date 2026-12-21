# Failure modes

The recurring ways good-looking work turns out wrong. Each entry names the symptom, why it happens, the check that catches it, and a short case.

Use this when a result feels fine but you are not sure, or when the stakes are high. Pick the two or three modes that fit the work; do not run the whole list on a small task.

## 1. Remembered numbers

- **Symptom:** a figure stated with confidence that was true at some earlier point - price, headcount, version, exchange rate, distance, the weekday of a date, a limit or a policy threshold.
- **Why:** recall feels exactly like knowledge. There is no timestamp on a remembered fact, and a stale number reads as smoothly as a current one.
- **Check:** for any number that drives a decision, re-derive it from a source you opened in this session, or compute it. Keep the source and its date next to the number.
- **Case:** "The Pro plan is USD 20 a month" written from memory. The live pricing page says USD 25, with a discount only on annual billing. One page load would have caught it; the user would have budgeted wrong.

## 2. Invented links, citations and IDs

- **Symptom:** a URL, doc page, ticket number, DOI, commit hash or file path that looks right and does not resolve. A citation whose title is real and whose authors are not.
- **Why:** the model composes plausible strings in the shape of the real thing. Familiar URL patterns invite it to patch a guessed ID into a page that never existed.
- **Check:** every link you hand over, open it, or take it verbatim from a tool result in this session. Never assemble a URL from a pattern. If you cannot verify it, describe the destination in words and say where to search.
- **Case:** a "migration guide" link built from a real site's URL shape. It 404s. Saying "the migration section of their docs" and giving the search that finds it is honest and still useful.

## 3. Code that was never run

- **Symptom:** an import that does not resolve, a method that does not exist on that object, arguments in the wrong order, a path that only works on the author's machine, an off-by-one at the boundary.
- **Why:** code is generated token by token for plausibility, and reading it back feels like testing it. Reading cannot catch what only execution reveals.
- **Check:** run it, or run the smallest piece that exercises the risky part. Check the signature against the installed version. Trace one real input through empty, single, and many, and through the failure branch.
- **Case:** a function filters a list, then indexes the original list with the filtered index. Correct until the first item is filtered out, then it returns the wrong record. The happy-path run passes.

## 4. Fabricated API and tool details

- **Symptom:** a flag, environment variable, config key, endpoint, or CLI option that does not exist in this version, or was renamed two versions ago.
- **Why:** the shape of an API is highly predictable, so a plausible guess feels like recall. Versions move and the model's picture does not.
- **Check:** `--help`, the installed package's own docs, or the live reference page. Match against the version actually pinned, not "the latest".
- **Case:** a script using `--output-dir` where the tool takes `--out`. Fails on first run for the user, who now has to debug work you handed over as finished.

## 5. Scope drift

- **Symptom:** a confident answer to a nearby, easier question. One clause of a three-part request answered. A constraint quietly dropped because it was awkward.
- **Why:** the most answerable part of a request pulls attention; the hard or boring part gets compressed into a summary sentence.
- **Check:** before delivering, enumerate the asks in the user's own words and tick each one. If one was dropped, say so and why, rather than letting it disappear.
- **Case:** "fix the timeout, add retries, and keep the public API unchanged". Timeout and retries done, signature changed. The user finds out when a caller breaks in production.

## 6. Agreeing with a wrong premise

- **Symptom:** the user states something false, and the answer builds on it. A plan for a feature that already exists, a fix for a cause that is not the cause.
- **Why:** agreement is cheap and pleasant; disagreement risks friction, so the premise is accepted as framing.
- **Check:** verify the load-bearing premise before building on it, even when the user sounds certain. If it is wrong, say so early with the evidence, then continue with the corrected version.
- **Case:** "make the export faster, it is doing a full table scan" - the query already uses the index, and the delay is a downstream queue. Rewriting the query makes nothing faster.

## 7. Arithmetic and unit slips

- **Symptom:** percent versus percentage points, monthly versus annual, cents versus dollars, MB versus MiB, local time versus UTC, inclusive versus exclusive bounds.
- **Why:** the operation is right and the unit is wrong, so the result looks reasonable and the error survives inspection.
- **Check:** recompute the key figure a second way. State the unit next to the number. Sanity-check the magnitude against something known.
- **Case:** "conversion rose 12% to 4.8% from 4.1%". That is 0.7 points, or about 17% relative. Reporting it as 12% understates the change and mislabels the unit.

## 8. Source conflict smoothed over

- **Symptom:** two documents disagree on an amount, a date, or a policy, and the answer quietly picks one.
- **Why:** a single clean answer reads better than a messy one, so the conflict gets resolved by preference instead of evidence.
- **Check:** report both values with their dates and sources, say which you would act on and why. Escalate when the difference changes the decision.
- **Case:** a draft quote at USD 42k and a newer unsigned order form at USD 48k. Averaging or picking the tidier one hides the thing the user most needs to know.

## 9. Placeholders left in

- **Symptom:** `TODO`, `your-api-key`, `example.com`, `lorem ipsum`, `id-123`, a sample name, or `...` sitting inside something presented as finished.
- **Why:** the shape of the deliverable matters more than its completeness during generation, and placeholders fill the shape.
- **Check:** search the finished text for placeholder markers and for the word "example" before delivering. Replace or label every one.
- **Case:** a config file shipped with `your-token-here`. The user pastes it as is and spends twenty minutes on an auth error that is not real.

## 10. Identity, recipient and attachment errors

- **Symptom:** the wrong name in the greeting, the wrong account, the wrong thread, reply-all instead of reply, the old version of the file attached, the wrong timezone on the invite.
- **Why:** templates and patterns carry the previous instance's details, and the changed field is one small token among many.
- **Check:** read the recipient line, the first line, and the attachment filename as if you were the recipient. Confirm the account and the timezone explicitly when more than one exists.
- **Case:** a proposal addressed to the previous client because the template kept its name. It goes out, and the user has to apologise for it.

## 11. Silent truncation

- **Symptom:** a long document summarized from its opening, a table that stops at row forty, the second half of a request unaddressed, a section that "continues similarly".
- **Why:** the start of a long input dominates attention, and stopping early still produces a complete-looking shape.
- **Check:** count the input's sections against the output's. Read the last paragraph of the source before you summarize it.
- **Case:** a 60-page contract reviewed through page 12, with a summary that reads as full coverage. The indemnity clause on page 44 is the one that mattered.

## 12. Environment assumptions

- **Symptom:** instructions that need a tool, path, permission or network access the user does not have. A Windows path in a Mac guide. A package that is not installed.
- **Why:** the model defaults to the environment it has seen most, and states it as if it were universal.
- **Check:** name the assumed environment, or detect it. Where it matters, give the command for each platform instead of one.
- **Case:** `sudo apt install` in a setup guide for a machine with no sudo. The user is stuck at step one with no explanation of why.

## 13. Irreversible actions taken lightly

- **Symptom:** a delete, overwrite, force push, publish, migration, or send, presented as routine.
- **Why:** each action is small in isolation, and the model sees the happy path, not the one-way door.
- **Check:** ask what undoes this, and whether the undo was tested. If not reversible, say so before acting and get an explicit go-ahead.
- **Case:** "just drop the old table" after a migration. The backup was never verified, and the old data was the only copy.

## 14. Test theater

- **Symptom:** tests that pass no matter what. Assertions on a mock, on a value the code itself set, on a substring so short it always matches.
- **Why:** a green test is the visible goal, and a test that exercises the real path is harder to write.
- **Check:** break the code on purpose and confirm the test fails. If it still passes, the test proves nothing.
- **Case:** a payment test that asserts `status == "ok"` against a stubbed client. The real API returns `status: "ok"` inside a `data` object, so production fails while tests stay green.

## 15. Reading the label instead of the content

- **Symptom:** claims about what a document, email, file or page says, based on its title, filename, snippet, or search result.
- **Why:** the metadata arrives first and reads like a summary. Opening the thing costs a step.
- **Check:** open the source and quote the line you are relying on. If you did not open it, say "the title suggests", not "it says".
- **Case:** a file named `final-invoice.pdf` described as the final invoice. Inside, it is a draft marked VOID, superseded by a later email.
