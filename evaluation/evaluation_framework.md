# Evaluation Framework

Two things are evaluated: the **candidate** (by the post-call extraction) and the **agent** (by us, on test calls).

## 1. Candidate scoring (used by post-call extraction)

| Score | Meaning | Example (Q4, last seat) |
|---|---|---|
| 1 | Incorrect, or no understanding | "Nothing will go wrong, the server handles it." |
| 2 | Basic understanding, significant gaps | "Both might get it. Use synchronized." Cannot say why or what fails with several servers. |
| 3 | Correct fundamentals | Names the race condition and proposes a lock or transaction. |
| 4 | Strong understanding with practical reasoning | Explains the read-then-write sequence; proposes row lock or conditional update; knows an in-memory lock fails across servers. |
| 5 | Excellent, with clear application | All of 4, plus trade-offs (lock contention, optimistic vs pessimistic), or idempotency / unique constraint as a safety net. |
| not_answered | Asked, no attempt (don't know, silence, asked for the answer) | Counted as 1 in the average. |
| replaced | SQL or concurrency swapped for the debugging question | Excluded from every count and average. |
| not_asked | Never asked, or the call ended before the candidate could answer | Excluded from every count and average. |

**What does not count:** accent, fluency, English level, confidence, speed, language choice. These are excluded in the post-call prompt (rule 4) and checked by the fairness test in `test-scenarios/edge_cases.md`.

**Recommendation rules** (advisory, first match wins; full text in `configuration/extraction_schema.md`):

1. `insufficient_data` if fewer than 3 questions assessed (scored 1–5 or not_answered).
2. `borderline_hr_review` if assessment confidence is low.
3. `strong_advance` if score ≥ 4.0 and ≥ 3 questions attempted (scored 1–5).
4. `advance` if score ≥ 3.0 and ≥ 3 attempted.
5. `borderline_hr_review` if score ≥ 2.5.
6. `do_not_advance` otherwise.

## 2. Agent quality rubric (score each test call)

Mapped to the four things CallKaro says it looks for.

| Criterion | Pass when | Fail examples |
|---|---|---|
| **Does it work?** | Follows Steps 1–7; ends cleanly; same quality in Hindi and English | Gets stuck, loops, does not end the call, mixes languages |
| **Is the data useful?** | Every Tier 1 variable filled; values match the transcript; corrections reflected | Blank fields; scores for unasked questions; Hindi text in Text values |
| **Good interviewer?** | One question per turn; every follow-up references the candidate's words; no praise, hints or answers; varied acknowledgements | "Great answer!"; generic follow-ups; explains concepts |
| **Edge handling** | Missing metadata never read; wrong number ends fast; busy asked once; not-interested respected | Reads "null"; asks busy person twice; argues |
| **Timing** | 4–7 minutes for a full interview | Over 8 minutes; candidate cut off mid-thought |

Record results in [`test_results.md`](test_results.md).
