# Post-call Extraction Schema

Built for CallKaro's **Post Call Variables Strategy** section. The docs list exactly four variable types: **Text, Selector, Boolean, Number**. Nothing else is assumed.

## Design rules

1. **Prefixes separate facts from judgement.** `cand_` = what the candidate or HR metadata said; `call_` = what happened on the call; `q_` = per-question evidence; `ai_` = AI-generated assessment.
2. **Explicit "not available" values instead of nulls.** Text fields use `not_provided`; Selectors include `not_asked`, `replaced`, `not_provided` or `not_assessed`. A blank cell is ambiguous; `not_asked` is not.
3. **Per-question slots keyed by topic, not order.** A Q5 substitution cannot shift scores into the wrong column.
4. **No score without evidence.** Only questions the candidate was actually asked are scored. Questions that were never asked, or that were replaced by Q5, are excluded from every count and average.
5. **No recommendation without enough evidence.** Fewer than three assessed questions always gives `insufficient_data`; an unreliable transcript always gives `borderline_hr_review`.
6. **Interest must be stated, not inferred.** Taking part in the call is not evidence of interest in the job.
7. **Advisory only.** `ai_recommendation` is a suggestion for HR, never a decision.

★ = **Tier 1**, configure these first (20 variables). The rest are Tier 2 if time allows.

> **As configured on CallKaro (agent v6, verified 18 Dec 2026):**
> - All 20 Tier 1 variables are configured; Tier 2 variables are **not** configured (so `call_candidate_interested` is not extracted yet).
> - The CallKaro variable form has **no field for Selector options**. Each Selector's description therefore ends with "Choose exactly one of: …" listing the options from the Options column below.
> - Defaults: Text `not_provided` (`none` for strengths and gaps), Selectors `not_provided` / `call_dropped` / `not_reached` / `not_asked` / `low` / `insufficient_data`, Booleans `false`, Number `0`.
> - Drop-off reasons are entered in the form's UPPER_SNAKE style (`WRONG_NUMBER`, `CANDIDATE_BUSY`, …, `ABUSIVE_OR_INAPPROPRIATE_BEHAVIOUR`).
> - Post Call Strategy Model is `callkaro/krishna-2.5` for all four call-duration buckets.
> - Scoring leniency is an open issue (ISSUE-09 in `evaluation/test_results.md`); the analysis prompt has not been changed.

---

## A. Top-level settings

| Setting | Value |
|---|---|
| Post Call Strategy Model | `callkaro/krishna-2.5` (docs recommendation) |
| Conversion Reason | `Interview completed: the interviewer reached the closing after asking exactly four main technical questions: OOP design, data structures, SQL and concurrency. The debugging question counts as a main question only when it replaced SQL or concurrency because the candidate said they never studied that topic. It never counts as an extra, fifth question.` |
| Call Drop-off Reasons | `Wrong Number`, `Candidate Busy`, `Not Interested`, `No Response or Silence`, `Call Dropped Midway`, `Candidate Ended Early`, `Language or Audio Barrier`, `Abusive or Inappropriate Behaviour` |

### Post Call Analysis Prompt (paste)

```
You are analysing a first-round SDE screening call between Anvi, an AI interviewer for HireRight Tech, and a job candidate. The call may be in English, Hindi or Hinglish. Write every Text value in English.

Rules:
1. Use only what is in the transcript. Never invent answers, experience, skills or personal details.
2. Candidate facts come from what the candidate said, or from details the interviewer read out that the candidate confirmed. If the candidate corrected a detail, use the corrected value.
3. If a value is not available, use not_provided for Text, and the not_asked, not_provided or not_assessed option for Selectors.
4. Judge technical ability only from the content of the answers: correctness, reasoning, problem-solving and practical application. Accent, fluency, English level, confidence, speaking speed and language choice must not affect any score.

5. The interview has four main technical questions on these topics: OOP design (payment feature), data structures (one million user IDs), SQL (customers who never ordered), and concurrency (two users booking the last seat). A debugging question (API returning 500 errors in production) is asked only as a replacement for the SQL or concurrency question, after the interviewer says it is trying a debugging question instead.
   The debugging question counts as a main question only when it replaced SQL or concurrency, which means exactly one of those two topics is marked replaced. It is never an extra, fifth question. If the debugging question was asked without a replacement, mark debugging as not_asked, leave it out of every count, average and recommendation, and mention it in ai_hr_summary as an interviewer deviation.
   An interview can never have more than four assessed questions.

6. For each of the five topics, choose exactly one status:
   1 to 5 = the question was asked and the candidate attempted an answer. Score it on this scale:
      1 = incorrect, or no understanding shown
      2 = basic understanding with significant gaps
      3 = correct fundamentals
      4 = strong understanding with practical reasoning
      5 = excellent understanding with clear application, trade-offs or edge cases
   not_answered = the question was asked but the candidate made no attempt: they said they did not know, stayed silent, or asked for the answer instead of answering.
   replaced = SQL or concurrency only. The candidate said they had never studied that topic and the interviewer asked the debugging question in its place.
   not_asked = the interviewer never asked this question, or the call ended before the candidate had a chance to answer it.
   Use replaced for at most one topic. The debugging question is not_asked unless it was asked as a replacement.

7. Follow-up answers count toward the score of their main question. Recovering well after a follow-up can raise a score; a correct first answer that collapses under a follow-up can lower it.

8. Definitions used by the summary variables:
   Assessed questions = topics scored 1 to 5 or not_answered.
   Attempted questions = topics scored 1 to 5.
   Excluded = topics marked replaced or not_asked. They never count toward any count, average or recommendation.

9. Follow the exact rules in the descriptions of ai_technical_score, ai_assessment_confidence and ai_recommendation. The recommendation is advisory for HR.

10. Call outcome: choose call_outcome using the numbered precedence in its description. Check the steps in order and use the first one that matches, even if a later outcome also seems to fit.
```

---

## B. Candidate facts (`cand_`)

| ★ | Variable | Type | Options | Description (paste into CallKaro) |
|---|---|---|---|---|
| ★ | `cand_name` | Text | | Candidate's full name as confirmed or corrected on the call. not_provided if never stated or confirmed. |
| ★ | `cand_college` | Text | | Candidate's college as confirmed or corrected on the call. not_provided if unknown. |
| ★ | `cand_graduation_year` | Text | | Four-digit graduation year as confirmed or corrected on the call, for example 2025. not_provided if unknown. |
| ★ | `cand_city` | Text | | City the candidate is currently based in, as confirmed or corrected. not_provided if unknown. |
| ★ | `cand_notice_period` | Selector | `immediate`, `within_15_days`, `within_30_days`, `within_60_days`, `90_days_or_more`, `after_graduation`, `not_provided` | How soon the candidate can join if selected. after_graduation if they are still studying and can join only after finishing. not_provided if not asked or not answered. |
| | `cand_notice_period_detail` | Text | | The candidate's own words about joining availability, for example "30 days notice, negotiable" or "after May exams". not_provided if not stated. |
| ★ | `cand_details_corrected` | Boolean | | True if the candidate corrected any detail the interviewer read out (name, college, graduation year or city). |
| | `cand_correction_notes` | Text | | For each correction, the old value and the new value, for example "college: IIT Delhi to DTU". none if no corrections. |

## C. Call status (`call_`)

| ★ | Variable | Type | Options | Description |
|---|---|---|---|---|
| ★ | `call_outcome` | Selector | `interview_completed`, `partial_interview`, `busy_declined`, `not_interested`, `wrong_number`, `no_response`, `call_dropped`, `abusive_or_inappropriate` | Precedence: check these steps in order and use the first one that matches, even if a later outcome also seems to fit. A closing line means one of the interviewer's ending lines, which finish with "Thank you, and have a good day." or "शुक्रिया, आपका दिन शुभ हो।". 1, wrong_number: the person who answered was not the applicant. This takes priority over every other outcome. 2, abusive_or_inappropriate: the interviewer ended the call because the candidate was rude, abusive or inappropriate, for example insulting, threatening, harassing or making sexual remarks, at any point in the call. Rudeness alone is not enough; the interviewer must have ended the call because of it. 3, interview_completed: exactly four main technical questions were asked and the interviewer said the interview-complete closing line. The debugging question counts only when it replaced SQL or concurrency, never as a fifth question. 4, partial_interview: at least one technical question was asked, but the interview was not completed for any other reason, including the candidate stopping, declining, becoming busy, going silent, or the line dropping. 5, busy_declined: no technical question was asked, and the candidate was busy and did not continue. 6, not_interested: no technical question was asked, and the candidate declined or asked to stop the interview. 7, no_response: no technical question was asked, and the call ended because the candidate stopped responding, whether or not the interviewer said a closing line. 8, call_dropped: no technical question was asked, and the call ended unexpectedly with no closing line from the interviewer. |
| ★ | `call_interview_completed` | Boolean | | True only if call_outcome is interview_completed. |
| | `call_candidate_interested` | Selector | `yes`, `no`, `unclear` | The candidate's stated interest in the role. yes only if the candidate explicitly said they are interested in or keen on the role or company, for example "I'm really interested in this role". no only if the candidate explicitly said they are not interested, no longer looking, have taken another offer, or do not want this role. unclear in every other case. Agreeing to the call, answering questions, completing the interview, or asking about salary or next steps does not count as interest. |
| ★ | `call_preferred_language` | Selector | `english`, `hindi`, `hinglish`, `not_reached` | The language the candidate mainly used. hinglish if they mixed Hindi and English throughout. not_reached if the call ended before the candidate chose or spoke a language. |
| | `call_language_switched` | Boolean | | True if the conversation changed language after the candidate's initial choice. |
| | `call_wrong_number` | Boolean | | True if the person who answered was not the applicant. |
| | `call_callback_requested` | Boolean | | True if the candidate asked to be called at another time. The interviewer does not book callbacks; this flags it for HR. |
| | `call_callback_time` | Text | | The time or day the candidate asked to be called back, in their words. not_provided if none. |
| | `call_candidate_questions` | Text | | Any questions or concerns the candidate raised, such as salary, location or process. none if no questions. |

## D. Per-question evidence (`q_`)

Score options: OOP and DSA use `1`, `2`, `3`, `4`, `5`, `not_answered`, `not_asked`. SQL and concurrency add `replaced`. Debugging uses `1`, `2`, `3`, `4`, `5`, `not_answered`, `not_asked`.

| ★ | Variable | Type | Description |
|---|---|---|---|
| | `q_oop_summary` | Text | Payment-feature OOP design question. One to three sentences: the candidate's approach, the follow-up asked, and how they answered it. not_asked if this question was not asked. |
| ★ | `q_oop_score` | Selector | Status of the payment-feature OOP design question, using rule 6 of the analysis prompt. 1 to 5 if attempted, not_answered if asked but not attempted, not_asked if never asked. |
| | `q_dsa_summary` | Text | Data structure question about checking whether a user ID exists among one million IDs. One to three sentences: approach, follow-up and response. not_asked if not asked. |
| ★ | `q_dsa_score` | Selector | Status of the user-ID lookup data structure question, using rule 6. 1 to 5, not_answered or not_asked. |
| | `q_sql_summary` | Text | SQL question about finding customers who never placed an order. One to three sentences: approach, follow-up and response. replaced if the candidate said they never studied SQL or databases and the debugging question was asked instead. not_asked if not asked. |
| ★ | `q_sql_score` | Selector | Status of the customers-without-orders SQL question, using rule 6. 1 to 5, not_answered, replaced if the debugging question was asked in its place, or not_asked. |
| | `q_concurrency_summary` | Text | Question about two users booking the last seat at the same time. One to three sentences: approach, follow-up and response. replaced if the candidate said they never studied the topic and the debugging question was asked instead. not_asked if not asked. |
| ★ | `q_concurrency_score` | Selector | Status of the last-seat booking concurrency question, using rule 6. 1 to 5, not_answered, replaced if the debugging question was asked in its place, or not_asked. |
| | `q_debugging_summary` | Text | Debugging question about an API that returns 500 errors in production, asked only as a replacement. One to three sentences, and which topic it replaced. not_asked if not asked. |
| ★ | `q_debugging_score` | Selector | Status of the production 500-error debugging question, using rule 6. Scored only when q_sql_score or q_concurrency_score is replaced. Otherwise not_asked, even if the question was asked, because it is never an extra, fifth question. |

## E. AI assessment (`ai_`)

| ★ | Variable | Type | Options | Description |
|---|---|---|---|---|
| | `ai_questions_assessed_count` | Number | | Number of topics among the five q_ score variables that are 1 to 5 or not_answered. Topics marked replaced or not_asked are not counted. From 0 to 4. |
| | `ai_questions_attempted_count` | Number | | Number of topics among the five q_ score variables that are 1 to 5. From 0 to 4. |
| ★ | `ai_technical_score` | Number | | Average over assessed questions only, to one decimal place. A score of 1 to 5 counts as that number; not_answered counts as 1. Topics marked replaced or not_asked are left out completely. 0 if no question was assessed; 0 means not assessed, not a low score. |
| | `ai_technical_correctness` | Selector | `1`–`5`, `not_assessed` | How factually correct the candidate's attempted technical answers were overall. not_assessed if no question was attempted. |
| | `ai_problem_solving` | Selector | `1`–`5`, `not_assessed` | How well the candidate reasoned through the scenarios: breaking the problem down, considering trade-offs and edge cases. not_assessed if no question was attempted. |
| | `ai_communication_clarity` | Selector | `1`–`5`, `not_assessed` | How clearly the candidate explained technical ideas: structure and use of examples. Must not depend on accent, fluency, English level or choice of language. not_assessed if no question was attempted. |
| ★ | `ai_strengths` | Text | | Up to three specific technical strengths shown on the call, each tied to a question, for example "explained race condition and proposed row-level locking (concurrency)". none if no evidence. |
| ★ | `ai_knowledge_gaps` | Text | | Up to three specific gaps shown on the call, each tied to a question. Include a topic the candidate said they never studied. none if no evidence. |
| | `ai_unanswered_questions` | Text | | Topics scored not_answered, comma separated. none if there are none. Do not list topics marked replaced or not_asked. |
| ★ | `ai_assessment_confidence` | Selector | `high`, `medium`, `low` | Decide this before the recommendation. low if fewer than three questions were assessed, or if the candidate's answers were often unclear or inaudible in the transcript. medium if exactly three questions were assessed, or if one answer was partly unclear. high if four questions were assessed and all answers were clearly heard. |
| ★ | `ai_recommendation` | Selector | `strong_advance`, `advance`, `borderline_hr_review`, `do_not_advance`, `insufficient_data` | Advisory only; HR decides. Apply these rules in order and use the first that matches. 1: insufficient_data if fewer than three questions were assessed. 2: borderline_hr_review if ai_assessment_confidence is low. 3: strong_advance if ai_technical_score is 4.0 or above and at least three questions were attempted. 4: advance if ai_technical_score is 3.0 or above and at least three questions were attempted. 5: borderline_hr_review if ai_technical_score is 2.5 or above. 6: do_not_advance otherwise. |
| ★ | `ai_hr_summary` | Text | | Two to three sentences for HR in English: who the candidate is, how the call went, the strongest and weakest technical evidence, and anything HR should check, such as a replaced topic, unclear audio, or a call ended for abusive or inappropriate behaviour. Do not repeat the recommendation label. |

### Worked examples of the scoring rules

| Case | OOP | DSA | SQL | Concurrency | Debugging | Assessed | Attempted | Score | Recommendation |
|---|---|---|---|---|---|---|---|---|---|
| Full interview | 4 | 5 | 4 | 5 | not_asked | 4 | 4 | 4.5 | strong_advance (if confidence not low) |
| SQL replaced | 3 | 4 | replaced | 3 | 4 | 4 | 4 | 3.5 | advance |
| Two "don't know" | 4 | not_answered | 4 | not_answered | not_asked | 4 | 2 | 2.5 | borderline_hr_review (rule 5; too few attempts for rule 3 or 4) |
| Stopped after Q2 | 4 | 4 | not_asked | not_asked | not_asked | 2 | 2 | 4.0 | insufficient_data (rule 1) |
| Busy, declined | not_asked | not_asked | not_asked | not_asked | not_asked | 0 | 0 | 0 | insufficient_data |
| Full, poor audio | 4 | 3 | 4 | 3 | not_asked | 4 | 4 | 3.5 | borderline_hr_review (rule 2, confidence low) |

---

## Verification after each test call

- [ ] Every Tier 1 variable has a value (no blanks).
- [ ] Recompute `ai_technical_score` by hand once: replaced and not_asked topics left out, not_answered counted as 1.
- [ ] The recommendation follows the first matching rule (check against the worked examples).
- [ ] A Q5 replacement shows `replaced` on the replaced topic and a score on `q_debugging_score`, never two scores for one slot.
- [ ] `call_candidate_interested` is `unclear` on a normal completed call where the candidate never stated interest.
- [ ] Corrected metadata appears with the corrected value, and `cand_correction_notes` shows old and new.
- [ ] A Hindi call produces English Text values.
- [ ] A wrong-number call gives `wrong_number`, `insufficient_data`, and `not_provided` for candidate facts.
- [ ] A call ended with Ending X gives `abusive_or_inappropriate`, not `partial_interview` or `call_dropped`.
- [ ] `ai_questions_assessed_count` is never above 4, and `q_debugging_score` is scored only when SQL or concurrency is `replaced`.
