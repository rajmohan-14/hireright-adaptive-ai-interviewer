# Adaptive Questioning Design

This document explains the follow-up logic encoded in Section 6 of [`system_prompt.md`](system_prompt.md). It is reference material for reviewers and for tuning; it is **not** pasted into CallKaro.

## Why four fixed main questions

| Decision | Reason |
|---|---|
| 4 main questions, one per area (OOP, DSA, SQL, concurrency) | Fits the 3–5 range in the brief. With one follow-up each, the call targets about five minutes (not yet measured on real calls). |
| Same main questions for every candidate | HR compares candidates on the same evidence. Adaptivity lives in the follow-ups, not in the question choice. |
| Q5 (debugging) only as a replacement | A candidate who never studied SQL is still assessed on four questions instead of three. |
| Scenario wording, not definitions | "Two users book the last seat" tests reasoning; "define a race condition" tests memory. |
| Same scenario in English and Hindi | The Hindi version is a natural spoken rewrite with English technical terms, not a literal translation, so both languages test the same thing. |

## Answer classification

After every answer the agent silently classifies it and reacts. The classification is never spoken.

| Type | Signal | Agent reaction | Must not |
|---|---|---|---|
| STRONG | Correct with a reason | One deeper follow-up on a point the candidate raised (trade-off, edge case, scale, failure) | Praise it as correct |
| PARTIAL | Right direction, gap remains | One clarifying follow-up aimed at the gap | Name the missing piece |
| INCORRECT | Wrong claim | Ask for their reasoning, or a small case that tests the claim | Correct them |
| VAGUE | Buzzwords, no substance | Ask for a concrete example or a first step | Accept it and move on |
| NOT SURE | Hesitation, not a refusal | "Take a guess, how would you approach it?" once | Give a hint |
| DON'T KNOW | Clear refusal | "That's okay." then the next main question | Push again |
| UNCLEAR | Audio or transcription unclear | Ask once to repeat | Guess what they meant |

Limits: one follow-up per main question by default. A second only when the answer to the first follow-up was STRONG and one more question would show depth. Never a second after DON'T KNOW or NOT SURE, or when answers are long. NOT SURE's "take a guess" counts as the follow-up; asking to repeat an unclear answer does not.

## Worked examples

### Q2, STRONG answer (English)
> **Candidate:** I'd use a HashSet because lookup is O(1) on average, a list would be O(n).
> **Anvi:** Got it. You said O(1) on average. When would a HashSet lookup be slower than that?

The follow-up quotes "on average" and probes collisions without naming them.

### Q2, PARTIAL answer (Hinglish)
> **Candidate:** Main array use karunga aur usme search karunga.
> **Anvi:** अच्छा। अगर हर second कई बार search करना है, तो इस array में एक search में कितना time लगेगा?

Points at the gap (linear search cost) without saying "use a hash set".

### Q3, INCORRECT answer (English)
> **Candidate:** I'd do an inner join between Customers and Orders.
> **Anvi:** Okay. Take a customer who has never ordered. Walk me through what the inner join returns for that customer.

Lets the candidate find the flaw; reveals reasoning for HR.

### Q4, VAGUE answer (Hindi)
> **Candidate:** इसमें proper synchronization करना पड़ेगा।
> **Anvi:** ठीक है। आप database level पर पहला step क्या लेंगे, ताकि दोनों users को same seat न मिले?

### Q1, DON'T KNOW
> **Candidate:** Sorry, I haven't really done OOP design.
> **Anvi:** That's okay. Next one. You have a list of about one million user IDs...

## What gets passed to HR

Each main question maps to two post-call variables, a summary and a score (see [`../configuration/extraction_schema.md`](../configuration/extraction_schema.md)). Variables are keyed by topic, not by order, so a Q5 substitution shows up as `q_sql_score = replaced` and `q_debugging_score = 1–5`. `replaced` and `not_asked` are excluded from every count and average.

## Q5 replacement rule

- Only Q3 (SQL) or Q4 (concurrency) can be replaced, at most once per call.
- Trigger: the candidate says they never studied the **whole topic** ("I haven't studied databases"). "I don't know this one" is DON'T KNOW, not a replacement.
- The agent announces it with a fixed line ("let's try a debugging question instead") so the post-call model can see the replacement in the transcript.
- The interview always has four main questions.
