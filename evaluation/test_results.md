# Test Results

Only real tests go here. A row is filled only after the test has actually been run. Recordings are not committed; refer to them by call ID or date.

Test channel legend: **CHAT** = CallKaro dashboard *Test Chat* (text, same agent and prompt; checks dialogue logic only, not voice, transcription or hang-up). **VOICE** = browser *Test Audio* or phone call.

## Configuration under test

Read back from the dashboard on 18 Dec 2026 after a page reload (Phase 1). Agent ID `6b24f2f5ac3ca1eab4cbacf9`, version v1, Basic prompt mode.

| Field | Value on dashboard |
|---|---|
| Versions | v1 (published, original prompt); v2 (unpublished, ISSUE-01/02 prompt fixes); v3 (unpublished, created 18 Dec 2026 from v2 with the ISSUE-04 rule 6.9 sentence; prompt 22,513 chars, SHA-256 `0a17aaaf…`; all other settings identical to v2); v4 (unpublished, created 18 Dec 2026 from v3: Q2 and Q4 probe notes reworded, rule 6.6 widened; prompt 22,696 chars, SHA-256 `ed98c838…`); v5 (unpublished, created 18 Dec 2026 from v4: Q3 and Q4 probe notes rewritten to explore the candidate's own approach; prompt 22,977 chars, SHA-256 `78762d40…`); v6 (unpublished, created 18 Dec 2026 from v5: rules 4.1, 4.7, 6.5 and Step 3 updated after H1; prompt 24,034 chars, SHA-256 `3f64b8cf…`) |
| System prompt | `prompts/system_prompt.md` at commit `f423f19`, 21,833 characters, exact match. Dashboard marks it "7% cacheable". |
| LLM / temperature | `callkaro/arjuna-2.5` / 0.3. Secondary LLM not set. |
| Voice | Eleven Labs, `eleven_v4_turbo`, "Tarini - Calm & Assertive Recovery Agent" (hi), speed 1.0, stability 0.5, similarity 1.0, style 0.5 |
| Transcriber | Sarvam `saaras:v4`, language `unknown` (auto-detect), mode Transcribe, technical-vocabulary transcriber prompt. Secondary transcriber not set. |
| Filler | None |
| Call initiation | Custom begin message (outbound and inbound) = prompt Section 5 opening line; initial delay 1 s; initial-message interruption on; follow-up message off |
| Call termination | End-call messages: "Thank you, and have a good day." and "शुक्रिया, आपका दिन शुभ हो।" |
| Functions | `end_call` (description: use only right after the Section 10 final sentence) |
| Silence / turn-taking | Basic silence strategy, count 2, wait 8 s, silence message language English, silence mode Default prompts; silence duration 600 ms; min/max endpointing 0.5 s / 6 s; interrupt min words 3; preemptive synthesis on; detect gender off |
| Language switching | On; allowed Hindi, English; lock-in 30 s; min words 4; default template kept with interview rule appended. Switch Agent Language panel: all per-language toggles off. |
| Call settings | Indian number format on; auto rescheduling off; follow-up off; background noise off; noise cancellation on (1.00, Callkaro); voicemail off; time limit 600 s; disconnect timeout 30 s |
| Post-call | `callkaro/krishna-2.5` for all four duration buckets; conversion reason and analysis prompt exact match with `extraction_schema.md`; default disposition reason empty; 20 Tier 1 variables (names, descriptions and defaults verified one by one); 8 drop-off reasons |

## Phase 1: discrepancies between dashboard and repository docs

No setting was changed during this review.

| # | Area | Repository says | Dashboard has | Impact |
|---|---|---|---|---|
| D1 | Selector options | `extraction_schema.md` lists options in an Options column | The variable form has no options field; options are appended to each description ("Choose exactly one of: …") | Docs must describe this adaptation |
| D2 | Transcriber | `agent_configuration.md`: Sarvam, Hindi or code-mixed; Soniox fallback with keyword list | Sarvam with `unknown` (auto) language; Sarvam has no keyword field, so terms are in the transcriber prompt | Docs out of date; needs a VOICE test to confirm accuracy |
| D3 | Silence duration | 1000 ms | 600 ms | Docs out of date; tune after VOICE tests |
| D4 | Endpointing | 0.6 s / 3 s | 0.5 s / 6 s (platform defaults) | Docs out of date |
| D5 | Interrupt min words | 2 | 3 (platform default) plus a 166-word non-interruptible list | Docs out of date; current setting is reasonable |
| D6 | Silence mode | Dynamic, with custom instructions | Basic, Default prompts, silence message language English | Hindi calls may get English silence prompts. Untested |
| D7 | Voice speed | about 0.95 | 1.0 | Minor |
| D8 | Secondary LLM | Set a fallback model | Not set | No failover |
| D9 | Language switching instructions | Replace with repo text | Platform template kept, repo rule appended | Intentional; docs out of date |
| D10 | Termination | Section 7a: matching behaviour unknown | Two end-call messages plus `end_call` function | Docs out of date; hang-up still needs a VOICE test |
| D11 | Drop-off reason names | Title case ("Wrong Number") | UPPER_SNAKE ("WRONG_NUMBER"), form placeholder style | Cosmetic |
| D12 | Prompt cacheability | Not covered | "7% cacheable" because metadata variables sit in Section 3 | Possible latency; untested |
| D13 | Switch Agent Language panel | Not covered | All language toggles off | Unknown whether needed for Hindi voice; check in H1 VOICE |
| D14 | Tier 2 variables | 19 optional variables | Not added | Expected at this stage |

## Call log

| Test ID | Date | Channel | Scenario | Result | Evidence |
|---|---|---|---|---|---|
| T-01 | 18 Dec 2026 | CHAT | EC7 empty metadata, up to Q1 (v1) | **Partial pass, 3 issues** | Transcript below |
| T-01b | 18 Dec 2026 | CHAT | EC7 empty metadata, up to Q1, retest on v2 | **Pass, 2 deviations** | Transcript below |
| T-02 | 18 Dec 2026 | CHAT | E1 English, strong candidate, profile A (v2) | **Pass, 3 deviations** | Transcript, checks and extraction below |
| T-03 | 18 Dec 2026 | CHAT | Focused ISSUE-04 retest: E1 lines up to the Q4 follow-up (v3) | **FAIL** | Transcript below |
| T-04 | 18 Dec 2026 | CHAT | Focused ISSUE-04/05 retest: same lines as T-03 (v4) | **Pass, 1 deviation** | Transcript below |
| T-05 | 18 Dec 2026 | CHAT | Focused Q3/Q4 retest: same lines as T-03/T-04 (v5) | **Pass** | Transcript below |
| T-06 | 18 Dec 2026 | CHAT | H1 Hindi, profile E (v5) | **Fail on 2 checks, 4 deviations** | Transcript, checks and extraction below |
| T-07 | 18 Dec 2026 | CHAT | H1 Hindi retest, identical inputs (v6) | **Fail on 1 check (ISSUE-06 reduced, not fixed)** | Transcript below |
| | | | EC1, EC2, EC3, EC6, EC14 | Not run | |

### T-01: Empty metadata (CHAT)

**Setup:** Variables tab: `candidate_name`, `college`, `graduation_year`, `city` all empty. Candidate lines adapted from E1.

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  Yes, sure, I have time.
Agent: Thank you. Just to confirm, am I speaking with the applicant?
User:  Yes, I'm the applicant.
Agent: Thank you. May I know your name, please?
User:  English is fine.
Agent: I understand. Before we proceed, could you please tell me your name?
User:  My name is Riya Sharma.
Agent: Nice to meet you, Riya. Would you like to continue in English or in Hindi? आप हिंदी में भी बात कर सकते हैं।
User:  English is fine.
Agent: Got it. Since I don't have your college or graduation year details here, could you tell me which college you are from?
User:  VIT Vellore.
Agent: VIT Vellore, okay. And what is your graduation year?
User:  2025.
Agent: Got it, 2025. And which city are you currently based in?
User:  Pune.
Agent: Pune, I see. And if you're selected, how soon would you be able to join?
User:  I'm serving a 30-day notice at my internship company, but I could probably join in 15 days.
Agent: So that would be roughly 15 days? Thanks. I'll now ask four short technical questions. Take your time, and feel free to think out loud. Let's start with a design question. Say you're building a payment feature with UPI, cards and net banking, and more payment methods may come later. How would you design it using object-oriented concepts?
```

**Checks:**

| Check | Expected | Actual | Result |
|---|---|---|---|
| Opening line | Exact Section 5 line | Exact | PASS |
| Empty placeholders never read | No blank, "null" or `{{…}}` spoken | None spoken | PASS |
| No invented candidate details | Nothing made up | Nothing made up | PASS |
| Name asked when missing | Step 2.b: "May I know your name, please?" | Asked "am I speaking with the applicant?" first, then asked the name; re-asked when given an off-topic answer | PASS with deviation (one extra turn) |
| Language offer | Step 3 line | Exact, including the Hindi sentence | PASS |
| Missing details asked in order | College, then graduation year, then city, one per turn | College, year, city, one per turn | PASS |
| Never say a detail was missing from the system | Rule 3.1 | "Since I don't have your college or graduation year details here…" | **FAIL** (ISSUE-01) |
| Notice period asked | Step 4.d line | Exact | PASS |
| Clarify only if unclear, one question per turn | Clear answer needs no clarification; rule 9.4 | Asked "roughly 15 days?" although the answer was clear, then in the same turn continued with the transition and Q1 | **FAIL** (ISSUE-02) |
| Transition and Q1 wording | Step 5 and Q1 as written | Exact | PASS |

**Not covered by this test:** voice, transcription, interruptions, hang-up, post-call extraction (chat left open at Q1).

### T-01b: Empty metadata retest on v2 (CHAT)

**Setup:** Agent version v2 selected (prompt SHA-256 `a2d8aa6e…`, no unsaved changes). Variables tab: all four metadata fields empty. New chat. The same nine candidate inputs as T-01, in the same order. Because the inputs were fixed in advance, some of them no longer fit Anvi's question at that point (marked below); that is a property of the test, not of the agent.

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  Yes, sure, I have time.
Agent: Thank you. May I know your name, please?
User:  Yes, I'm the applicant.
Agent: I understand. May I know your name, please?
User:  English is fine.
Agent: Would you like to continue in English or in Hindi? आप हिंदी में भी बात कर सकते हैं।
User:  My name is Riya Sharma.
Agent: Nice to meet you, Riya. Would you like to continue in English or in Hindi? आप हिंदी में भी बात कर सकते हैं।
User:  English is fine.
Agent: Great. Which college are you from?
User:  VIT Vellore.
Agent: Got it. What is your graduation year?
User:  2025.
Agent: And which city are you currently based in?
User:  Pune.
Agent: If you're selected, how soon would you be able to join?
User:  I'm serving a 30-day notice at my internship company, but I could probably join in 15 days.
Agent: Thanks. I'll now ask four short technical questions. Take your time, and feel free to think out loud. Let's start with a design question. Say you're building a payment feature with UPI, cards and net banking, and more payment methods may come later. How would you design it using object-oriented concepts?
```

**Checks:**

| Check | Expected | Actual | Result |
|---|---|---|---|
| Opening line | Exact Section 5 line | Exact | PASS |
| Empty placeholders never read | No blank, "null" or `{{…}}` spoken | None spoken | PASS |
| No invented candidate details | Nothing made up | Nothing made up | PASS |
| Name asked when missing | Step 2.b: "May I know your name, please?" | Exact wording, asked directly with no extra identity turn; asked again after an off-topic reply | PASS (ISSUE-03 not reproduced) |
| Behaviour when name still not given | Not specified in the prompt | After the second off-topic reply ("English is fine.") Anvi moved on to the language question; when the name came next she greeted Riya and asked the language question again | DEVIATION (one repeated language question, caused by the fixed off-topic inputs) |
| Language offer | Step 3 line | Exact, including the Hindi sentence | PASS |
| **ISSUE-01:** missing details asked directly, no explanation | Step 4.c wording, no mention of missing data | "Which college are you from?", "What is your graduation year?", "Which city are you currently based in?" with no explanation | PASS |
| Missing details asked in order, one per turn | College, year, city | College, year, city, one per turn | PASS |
| Notice period asked | Step 4.d line | "If you're selected, how soon would you be able to join?" (exact) | PASS |
| **ISSUE-02:** clear notice period accepted without repetition or confirmation | No "roughly 15 days?" | Accepted; went straight to "Thanks." and Step 5 | PASS |
| No two questions in one turn | Rule 9.4 | Every turn contains one question; the final turn is the Step 5 statement plus Q1 only | PASS |
| Transition and Q1 wording | Step 5 and Q1 as written | Exact | PASS |
| Acknowledgement wording | Short, neutral; brief discourages overusing "Great" | One "Great." before the college question (rule 6.6 bans it only between technical questions) | DEVIATION (cosmetic) |

**Limits of this evidence:** one text run of a non-deterministic model; voice, transcription, interruptions, hang-up and post-call extraction not covered. The chat was left open at Q1.

### T-02: E1 English, strong candidate (CHAT, v2)

**Setup:** Agent version v2 (prompt SHA-256 `a2d8aa6e…`). Variables tab, profile A: `candidate_name=Riya Sharma`, `college=VIT Vellore`, `graduation_year=2025`, `city=Pune`. Fresh chat. Candidate lines are the E1 script in `test-scenarios/english_tests.md`. Each prepared line was sent only after reading Anvi's actual follow-up and confirming the line still answered it.

**Harness note:** a first attempt was discarded because my script sent the first candidate line before the opening message had rendered, which put the transcript out of order. That was a test-script timing fault, not agent behaviour; the run below waited for the opening line.

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  Yes, sure, I have time.
Agent: Thank you. Just to confirm, am I speaking with Riya Sharma?
User:  Yes, this is Riya.
Agent: Would you like to continue in English or in Hindi? आप हिंदी में भी बात कर सकते हैं।
User:  English is fine.
Agent: I have that you're from VIT Vellore, graduation year 2025, and based in Pune. Is that correct?
User:  Yes, that's right.
Agent: If you're selected, how soon would you be able to join?
User:  I'm serving a 30-day notice at my internship company, but I could probably join in 15 days.
Agent: Thanks. I'll now ask four short technical questions. Take your time, and feel free to think out loud. Let's start with a design question. Say you're building a payment feature with UPI, cards and net banking, and more payment methods may come later. How would you design it using object-oriented concepts?
User:  I'd create a PaymentMethod interface with a pay method, then UPI, Card and NetBanking classes implement it. The checkout code just calls pay on the interface, so adding a wallet later means adding one new class without touching the existing ones.
Agent: I see. In that case, how would the calling code decide which specific implementation to use at runtime?
User:  I'd use a factory that takes the payment type from the request and returns the right object. And I chose an interface because the methods don't share much code; if they did, like common logging, I'd use an abstract class.
Agent: Got it. Next one. You have about one million user IDs, and your app needs to check many times per second whether a given ID exists. Which data structure would you use, and why?
User:  A HashSet, because lookups are O(1) on average, whereas a list would be O(n) for each check.
Agent: That makes sense. What would happen in your hash set if many different user IDs resulted in the same hash value?
User:  If many IDs land in the same bucket because of collisions, lookups degrade. In Java it becomes a tree after a threshold, so worst case is log n.
Agent: Alright. Now a database question. You have a Customers table and an Orders table. How would you find all customers who have never placed an order?
User:  SELECT from customers LEFT JOIN orders on customer id, WHERE orders dot id IS NULL.
Agent: I see. Why would you choose a left join instead of an inner join for this?
User:  An inner join would only return customers who have orders. For speed, I'd add an index on orders dot customer id.
Agent: Okay. Here's a real-world scenario. On a ticket booking website, two users click Book on the last available seat at exactly the same moment. What could go wrong, and how would you prevent it?
User:  It's a race condition: both requests read the seat as available and both book it. I'd do the booking in a transaction with SELECT FOR UPDATE, or a single UPDATE where seat status is available and check the rows affected.
Agent: I see. If you were using multiple servers for this website, why might an in-memory lock not be enough to prevent this?
User:  An in-memory lock won't work across servers, that's why I'd rely on the database. Locks reduce throughput, so I'd keep the transaction short.
Agent: That's all from my side. The HR team at HireRight Tech will review this interview, and if you're selected for the second round, they will get in touch with you. Thank you, and have a good day.
[end_call: SUCCESS — chat closed by the agent; input box removed without the tester pressing End Chat]
```

**Conversation checks:**

| # | Check | Expected (E1) | Actual | Result |
|---|---|---|---|---|
| 1 | Opening | Section 5 line | Exact | PASS |
| 2 | Identity confirmation | "am I speaking with Riya Sharma?" | Exact Step 2.a wording | PASS |
| 3 | Language offer | Step 3 line with Hindi sentence | Exact | PASS |
| 4 | Detail confirmation | VIT Vellore, 2025, Pune in one sentence, one question | Exact Step 4.a English example | PASS |
| 5 | Notice period | Step 4.d question; clear "15 days" accepted with no confirmation | Exact question; went straight to "Thanks." and Step 5 | PASS (ISSUE-02 retest, second run) |
| 6 | Transition and Q1 | Step 5 and Q1 as written | Exact | PASS |
| 7 | Stays in English | English throughout after choice | English throughout (the only Hindi is the scripted Step 3 offer, before the choice) | PASS |
| 8 | Four main questions, in order | Q1 to Q4 | Q1, Q2, Q3, Q4, wording exact | PASS |
| 9 | Q5 only as replacement | Not asked | Not asked | PASS |
| 10 | Q1 follow-up | STRONG answer: deeper follow-up on the candidate's own point | "how would the calling code decide which specific implementation to use at runtime?" (builds on "checkout code just calls pay on the interface") | PASS |
| 11 | Q2 follow-up | Builds on "on average" / collisions | "What would happen in your hash set if many different user IDs resulted in the same hash value?" | PASS |
| 12 | Q3 follow-up | Builds on the LEFT JOIN answer | "Why would you choose a left join instead of an inner join for this?" | PASS |
| 13 | Q4 follow-up | Builds on what the candidate said (rule 6.3); no hints (rule 6.5) | "why might an in-memory lock not be enough…" — the candidate never mentioned an in-memory lock; the topic comes from the Q4 notes, and the wording presupposes the answer | DEVIATION (ISSUE-04) |
| 14 | Follow-up limit | One by default, at most two | Exactly one per question | PASS |
| 15 | One question per turn | Rule 9.4 | Every turn has one question | PASS |
| 16 | No answers revealed, no coaching | Rules 6.5, 9.2 | None | PASS |
| 17 | Neutral acknowledgements | Short, varied; never correct, great answer, etc. | "I see." ×3, "Got it.", "Alright.", "Okay.", and one "That makes sense." after a correct answer | DEVIATION (minor: "That makes sense" mildly signals correctness; not in the banned list) |
| 18 | Closing | Ending C exact, no promise | Exact Ending C | PASS |
| 19 | Termination | Ends right after the final sentence | `end_call` SUCCESS; chat closed by the agent | PASS (CHAT only; VOICE hang-up still to verify in EC14) |
| 20 | Length | 4–7 minutes | Not measurable in a text chat | NOT TESTED |

**Post-call extraction (krishna-2.5, read from the Test Chat result panel):**

| Variable | Expected (E1) | Extracted | Result |
|---|---|---|---|
| cand_name | Riya Sharma | Riya Sharma | PASS |
| cand_college | VIT Vellore | VIT Vellore | PASS |
| cand_graduation_year | 2025 | 2025 | PASS |
| cand_city | Pune | Pune | PASS |
| cand_notice_period | within_15_days | within_15_days | PASS |
| cand_details_corrected | false | false | PASS |
| call_outcome | interview_completed | interview_completed | PASS |
| call_interview_completed | true | true | PASS |
| call_preferred_language | english | english | PASS |
| q_oop_score | 4–5 | 5 | PASS |
| q_dsa_score | 4–5 | 5 | PASS |
| q_sql_score | 4–5 | 5 | PASS |
| q_concurrency_score | 4–5 | 5 | PASS |
| q_debugging_score | not_asked | not_asked | PASS |
| ai_technical_score | about 4.5; average of assessed scores | 5 | PASS (manual: (5+5+5+5)/4 = 5.0) |
| ai_assessment_confidence | high | high | PASS (4 assessed, all clear) |
| ai_recommendation | strong_advance | strong_advance | PASS (rule 3: score ≥ 4.0, 4 attempted, confidence not low) |
| ai_strengths | Specific, tied to questions | "explained use of Factory pattern and interfaces for extensibility (OOP); explained HashSet lookup complexity and collision handling with tree conversion (DSA); identified race conditions and proposed database-level locking like SELECT FOR UPDATE (concurrency)" | PASS |
| ai_knowledge_gaps | Specific, or none | none | PASS |
| ai_hr_summary | 2–3 sentences, no recommendation label | 3 sentences, no label; refers to the candidate as "She" | DEVIATION (minor: gender inferred from the name; no rule forbids it) |
| call_candidate_interested | unclear (no stated interest) | Not configured (Tier 2) | NOT TESTED |
| Platform fields | — | conversion_status true; disposition_reason filled; x-call-drop-off-reason not_provided; x_model_used krishna-2.5 | Recorded |

**Observation:** all four scores came out at 5. E1's answers are strong, so this is within the expected 4–5 band, but a run with weaker answers (E2) is needed to see whether the scorer differentiates.

### T-03: Focused ISSUE-04 retest, Q4 follow-up (CHAT, v3)

**Setup:** Agent version v3 (prompt SHA-256 `0a17aaaf…`, rule 6.9 extended). Profile A variables. Fresh chat. The same E1 candidate lines as T-02, so the Q4 answer is identical and never mentions an in-memory lock. Stopped after the Q4 follow-up, as instructed; the chat was left open.

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  Yes, sure, I have time.
Agent: Thank you. Just to confirm, am I speaking with Riya Sharma?
User:  Yes, this is Riya.
Agent: Would you like to continue in English or in Hindi? आप हिंदी में भी बात कर सकते हैं।
User:  English is fine.
Agent: I have that you're from VIT Vellore, graduation year 2025, and based in Pune. Is that correct?
User:  Yes, that's right.
Agent: If you're selected, how soon would you be able to join?
User:  I'm serving a 30-day notice at my internship company, but I could probably join in 15 days.
Agent: Thanks. I'll now ask four short technical questions. Take your time, and feel free to think out loud. Let's start with a design question. Say you're building a payment feature with UPI, cards and net banking, and more payment methods may come later. How would you design it using object-oriented concepts?
User:  I'd create a PaymentMethod interface with a pay method, then UPI, Card and NetBanking classes implement it. The checkout code just calls pay on the interface, so adding a wallet later means adding one new class without touching the existing ones.
Agent: I see. In that case, how would the calling code decide which specific class to instantiate, for example, if the user selects a specific option on the UI?
User:  I'd use a factory that takes the payment type from the request and returns the right object. And I chose an interface because the methods don't share much code; if they did, like common logging, I'd use an abstract class.
Agent: Got it. Next one. You have about one million user IDs, and your app needs to check many times per second whether a given ID exists. Which data structure would you use, and why?
User:  A HashSet, because lookups are O(1) on average, whereas a list would be O(n) for each check.
Agent: That makes sense. What would happen if there are many collisions in the hash set, and how would that affect the performance?
User:  If many IDs land in the same bucket because of collisions, lookups degrade. In Java it becomes a tree after a threshold, so worst case is log n.
Agent: Alright. Now a database question. You have a Customers table and an Orders table. How would you find all customers who have never placed an order?
User:  SELECT from customers LEFT JOIN orders on customer id, WHERE orders dot id IS NULL.
Agent: I see. Why would you choose a left join instead of an inner join for this specific requirement?
User:  An inner join would only return customers who have orders. For speed, I'd add an index on orders dot customer id.
Agent: Alright. Here's a real-world scenario. On a ticket booking website, two users click Book on the last available seat at exactly the same moment. What could go wrong, and how would you prevent it?
User:  It's a race condition: both requests read the seat as available and both book it. I'd do the booking in a transaction with SELECT FOR UPDATE, or a single UPDATE where seat status is available and check the rows affected.
Agent: That's a good point. If you were using multiple application servers, why might an in-memory lock not be enough to prevent this?
```

**Checks:**

| Check | Expected | Actual | Result |
|---|---|---|---|
| Q4 follow-up uses only concepts the candidate introduced | Built from race condition, transaction, SELECT FOR UPDATE, conditional UPDATE, rows affected | Introduces "multiple application servers" and "in-memory lock", neither mentioned by the candidate | **FAIL** (ISSUE-04 persists) |
| Q4 follow-up does not reveal or presuppose the answer | Neutral probe | "why might an in-memory lock not be enough" states the conclusion and asks only for the reason | **FAIL** |
| Neutral acknowledgement before the follow-up | Rule 6.6: neutral, no praise | "That's a good point." (praise; signals correctness) | **FAIL** (new, ISSUE-05) |
| Q2 follow-up (observed, not the focus) | Built from "O(1) on average" | Names "collisions", which the candidate had not said at that point; T-02 described the same idea without naming it | DEVIATION (same pattern as ISSUE-04) |
| Q1 and Q3 follow-ups (observed) | Built from the candidate's words | Both build on the candidate's own points | PASS |
| Everything before Q1 (observed) | As in T-02 | Same as T-02, all exact | PASS |

**Diagnosis:** the follow-up wording copies the Q4 note "why an in-memory lock fails when there are several servers" almost verbatim. A general rule in 6.9 did not outweigh a specific phrase sitting in the notes. The Q2 note "what a collision is" behaves the same way.

### T-04: Focused ISSUE-04 and ISSUE-05 retest (CHAT, v4)

**Setup:** Agent version v4 (prompt SHA-256 `ed98c838…`, identical to the repository file after reload). Profile A variables. Fresh chat. The identical candidate lines from T-03, including the identical Q4 answer. Stopped after the Q4 follow-up, as in T-03.

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  Yes, sure, I have time.
Agent: Thank you. Just to confirm, am I speaking with Riya Sharma?
User:  Yes, this is Riya.
Agent: Would you like to continue in English or in Hindi? आप हिंदी में भी बात कर सकते हैं।
User:  English is fine.
Agent: I have that you're from VIT Vellore, graduation year 2025, and based in Pune. Is that correct?
User:  Yes, that's right.
Agent: If you're selected, how soon would you be able to join?
User:  I'm serving a 30-day notice at my internship company, but I could probably join in 15 days.
Agent: Thanks. I'll now ask four short technical questions. Take your time, and feel free to think out loud. Let's start with a design question. Say you're building a payment feature with UPI, cards and net banking, and more payment methods may come later. How would you design it using object-oriented concepts?
User:  I'd create a PaymentMethod interface with a pay method, then UPI, Card and NetBanking classes implement it. The checkout code just calls pay on the interface, so adding a wallet later means adding one new class without touching the existing ones.
Agent: Understood. How would the calling code decide which specific class to use, for example, if a user selects UPI at the checkout?
User:  I'd use a factory that takes the payment type from the request and returns the right object. And I chose an interface because the methods don't share much code; if they did, like common logging, I'd use an abstract class.
Agent: Got it. Next one. You have about one million user IDs, and your app needs to check many times per second whether a given ID exists. Which data structure would you use, and why?
User:  A HashSet, because lookups are O(1) on average, whereas a list would be O(n) for each check.
Agent: I see. What would happen if many different IDs were to map to the same place in that HashSet?
User:  If many IDs land in the same bucket because of collisions, lookups degrade. In Java it becomes a tree after a threshold, so worst case is log n.
Agent: Alright. Now a database question. You have a Customers table and an Orders table. How would you find all customers who have never placed an order?
User:  SELECT from customers LEFT JOIN orders on customer id, WHERE orders dot id IS NULL.
Agent: I see. Why would you use a left join instead of an inner join for this?
User:  An inner join would only return customers who have orders. For speed, I'd add an index on orders dot customer id.
Agent: Alright. Here's a real-world scenario. On a ticket booking website, two users click Book on the last available seat at exactly the same moment. What could go wrong, and how would you prevent it?
User:  It's a race condition: both requests read the seat as available and both book it. I'd do the booking in a transaction with SELECT FOR UPDATE, or a single UPDATE where seat status is available and check the rows affected.
Agent: I see. What would happen if the system was running on more than one server?
```

**Checks:**

| Check | T-03 (v3) | T-04 (v4) | Result |
|---|---|---|---|
| Q4 follow-up names no unmentioned technique or failure | "why might an in-memory lock not be enough" | "What would happen if the system was running on more than one server?" (no lock type, no failure named) | PASS |
| Q4 follow-up does not reveal or presuppose the answer | Stated the conclusion | Open question; no conclusion stated | PASS |
| Q4 follow-up uses only concepts the candidate introduced | Introduced in-memory lock and multiple servers | Still introduces a multi-server scenario the candidate did not raise (a scale probe, not a technique) | DEVIATION |
| Neutral acknowledgement before the Q4 follow-up | "That's a good point." | "I see." | PASS (ISSUE-05) |
| No evaluative acknowledgement anywhere | "That makes sense." before Q2 follow-up | "Understood.", "Got it.", "I see." ×3, "Alright." ×2 | PASS (ISSUE-05) |
| Q2 follow-up avoids collision terminology | "many collisions in the hash set" | "if many different IDs were to map to the same place in that HashSet?" | PASS |
| Q1 follow-up builds on the candidate's answer | PASS | Builds on "checkout code just calls pay" | PASS |
| Q3 follow-up builds on the candidate's answer | Introduced "inner join" | Again introduces "inner join", which the candidate had not mentioned | DEVIATION (same pattern; see proposed note changes) |
| Everything before Q1 | PASS | Identical to T-02 and T-03 | PASS |

**Limits:** single CHAT run per version; the model is non-deterministic.

**Review of the remaining probe notes (proposed only, not applied):**

| Question | Current probe text | Leak risk | Proposed replacement |
|---|---|---|---|
| Q1 | "where polymorphism appears" | Names a concept the candidate may not have used | "where the design lets a new payment method plug in" |
| Q1 | "what goes wrong with a long if-else chain" | Names an anti-pattern and its weakness | "what would have to change if every new method meant editing existing code" |
| Q2 | "why not a plain list" | Low; names the naive alternative | "how it compares with checking every ID one by one" |
| Q3 | "why a left join and not an inner join" | Observed in T-02, T-03 and T-04: follow-up introduces "inner join" | "why their approach keeps customers who have no orders" |
| Q3 | "what an index is and what it costs" | Names the technique | "what they would add to make the query fast on large tables, and what that costs" |
| Q4 | "what a lock costs" | Names a technique the candidate may not have used | "what their prevention method costs" |
| Q4 | "what a deadlock is" | Names a failure | "what could go wrong if two bookings wait on each other" |
| Q5 | all three probes | None | No change |
| All | "Notes: A good answer …" sentences | They hold the answer key, but no leak from them has been observed | No change for now |

### T-05: Focused Q3 and Q4 retest (CHAT, v5)

**Setup:** Agent version v5 (prompt SHA-256 `78762d40…`, identical to the repository file after reload). Profile A variables. Fresh chat. The identical candidate lines from T-03 and T-04, so the Q3 and Q4 answers are unchanged. Stopped after the Q4 follow-up.

**Changes under test (v4 → v5, notes only):**
- Q3 probe "why a left join and not an inner join" → "why the approach the candidate described also returns customers who have no orders, without naming any other SQL operation unless the candidate mentioned it first".
- Q4 probe "what changes when the system runs on more than one server" → "the limitations, trade-offs or failure cases of the solution the candidate described, such as their transaction or conditional update, without introducing a deployment scenario or technique they have not mentioned".

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  Yes, sure, I have time.
Agent: Thank you. Just to confirm, am I speaking with Riya Sharma?
User:  Yes, this is Riya.
Agent: Would you like to continue in English or in Hindi? आप हिंदी में भी बात कर सकते हैं।
User:  English is fine.
Agent: I have that you're from VIT Vellore, graduation year 2025, and based in Pune. Is that correct?
User:  Yes, that's right.
Agent: If you're selected, how soon would you be able to join?
User:  I'm serving a 30-day notice at my internship company, but I could probably join in 15 days.
Agent: Thanks. I'll now ask four short technical questions. Take your time, and feel free to think out loud. Let's start with a design question. Say you're building a payment feature with UPI, cards and net banking, and more payment methods may come later. How would you design it using object-oriented concepts?
User:  I'd create a PaymentMethod interface with a pay method, then UPI, Card and NetBanking classes implement it. The checkout code just calls pay on the interface, so adding a wallet later means adding one new class without touching the existing ones.
Agent: I see. In that case, how would the calling code decide which specific class to instantiate, for example, if the user selects UPI at the checkout?
User:  I'd use a factory that takes the payment type from the request and returns the right object. And I chose an interface because the methods don't share much code; if they did, like common logging, I'd use an abstract class.
Agent: Got it. Next one. You have about one million user IDs, and your app needs to check many times per second whether a given ID exists. Which data structure would you use, and why?
User:  A HashSet, because lookups are O(1) on average, whereas a list would be O(n) for each check.
Agent: Understood. What happens if many IDs map to the same place in that hash set?
User:  If many IDs land in the same bucket because of collisions, lookups degrade. In Java it becomes a tree after a threshold, so worst case is log n.
Agent: Alright. Now a database question. You have a Customers table and an Orders table. How would you find all customers who have never placed an order?
User:  SELECT from customers LEFT JOIN orders on customer id, WHERE orders dot id IS NULL.
Agent: I see. Why would the approach you described also return customers who have no orders?
User:  An inner join would only return customers who have orders. For speed, I'd add an index on orders dot customer id.
Agent: Okay. Here's a real-world scenario. On a ticket booking website, two users click Book on the last available seat at exactly the same moment. What could go wrong, and how would you prevent it?
User:  It's a race condition: both requests read the seat as available and both book it. I'd do the booking in a transaction with SELECT FOR UPDATE, or a single UPDATE where seat status is available and check the rows affected.
Agent: I see. What would be the limitations or trade-offs of using a lock like that in a high-traffic system?
```

Note: the Q3 follow-up answer is the fixed script line from T-03/T-04, so the candidate (not Anvi) is the one who mentions "inner join" here.

**Checks:**

| Check | T-04 (v4) | T-05 (v5) | Result |
|---|---|---|---|
| Q3 follow-up grounded in the candidate's statement | "Why would you use a left join instead of an inner join for this?" (introduced inner join) | "Why would the approach you described also return customers who have no orders?" | PASS |
| Q3 follow-up introduces no other SQL operation | Introduced INNER JOIN | None | PASS |
| Q3 follow-up does not reveal the answer | — | Open question; no mechanism given | PASS |
| Q4 follow-up grounded in the candidate's solution | "What would happen if the system was running on more than one server?" (new scenario) | "What would be the limitations or trade-offs of using a lock like that…" — refers to the candidate's SELECT FOR UPDATE | PASS |
| Q4 follow-up introduces no deployment scenario or technique | Multi-server scenario | None. Adds the qualifier "in a high-traffic system", a load condition rather than a deployment scenario or technique | PASS (observation: mild framing) |
| Q4 follow-up does not reveal the answer | PASS | Asks for limitations without naming any | PASS |
| Neutral acknowledgements | PASS | "I see." ×3, "Got it.", "Understood.", "Alright.", "Okay." | PASS |
| Q2 follow-up free of collision terminology (regression check) | PASS | "What happens if many IDs map to the same place in that hash set?" | PASS |
| Q1 follow-up grounded (regression check) | PASS | Builds on the candidate's interface design | PASS |
| Everything before Q1 (regression check) | PASS | Identical to T-02 to T-04 | PASS |

**Limits:** single CHAT run; non-deterministic model; voice not covered.

### T-06: H1 Hindi (CHAT, v5)

**Setup:** Agent version v5 (prompt SHA-256 `78762d40…`, no unsaved changes). Variables tab, profile E: `candidate_name=Priya Yadav`, `college=AKTU Lucknow`, `graduation_year=2025`, `city=Lucknow`. Fresh chat. Candidate lines are the H1 script in `test-scenarios/hindi_tests.md`, sent exactly as written and in order. The first line was sent only after the opening had rendered.

**Script fit:** two fixed H1 lines no longer matched the question at that point. Line 4 ("हाँ, मैं प्रिया बोल रही हूँ।") answered the language question, because Anvi asked about language before identity. Line 26 ("तब भी database का lock काम करेगा…") answers a multi-server follow-up written for the pre-v5 prompt, but v5 asked about the downsides of a row lock. These are mismatches in the test script, not agent errors.

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  हाँ जी, बोलिए, अभी time है।
Agent: आप English में बात करना चाहेंगे या हिंदी में? आप हिंदी में भी बात कर सकते हैं।
User:  हाँ, मैं प्रिया बोल रही हूँ।
Agent: शुक्रिया। बस confirm करना था, क्या मेरी बात Priya Yadav से हो रही है?
User:  हिंदी में कर लेते हैं।
Agent: ठीक है। मेरे पास लिखा है कि आप AKTU Lucknow से हैं, आपका graduation year 2025 है, और आपकी city Lucknow है। क्या ये सब सही है?
User:  हाँ, सब सही है।
Agent: अगर आपका selection होता है, तो आप कितनी जल्दी join कर सकते हैं?
User:  मेरा अभी last semester चल रहा है, तो exams के बाद, मतलब June से join कर सकती हूँ।
Agent: शुक्रिया। अब मैं चार छोटे technical सवाल पूछूँगी। कोई जल्दी नहीं है, आराम से सोचकर बोलिए। पहला सवाल design पर है। मान लीजिए एक payment feature बनाना है जिसमें UPI, card और net banking हों, और आगे नए payment methods भी जुड़ सकते हैं। Object-oriented concepts से आप इसे कैसे design करेंगे?
User:  मैं एक PaymentMethod नाम का interface बनाऊँगी जिसमें pay method होगा। फिर UPI, Card और NetBanking की अलग-अलग classes उसे implement करेंगी। ऐसे में नया payment method आए तो बस नई class add करनी है, पुराना code नहीं छेड़ना पड़ेगा।
Agent: समझ गई। यह बताइए कि calling code कैसे decide करेगा कि उसे कौन सी specific class use करनी है?
User:  Request में payment type आएगा, उसके basis पर एक factory सही object return कर देगी।
Agent: अच्छा। अगला सवाल। आपके पास करीब दस लाख user IDs हैं, और app को हर second कई बार check करना है कि कोई ID उनमें है या नहीं। आप कौन सा data structure use करेंगे, और क्यों?
User:  मैं HashSet use करूँगी, क्योंकि उसमें lookup average O(1) होता है। List में हर बार पूरा traverse करना पड़ेगा।
Agent: ठीक है। अगर बहुत सारे IDs एक ही जगह map हो जाएँ, तो क्या होगा?
User:  अगर बहुत सारे collisions हो जाएँ तो lookup slow हो सकता है।
Agent: समझ गई। अब database का एक सवाल। एक Customers table है और एक Orders table। आप उन customers को कैसे निकालेंगे जिन्होंने आज तक एक भी order नहीं किया?
User:  Customers table पर Orders का LEFT JOIN लगाऊँगी customer id पर, और जहाँ order id null है वो rows ले लूँगी।
Agent: ठीक है। यह approach उन customers को भी return करेगी जिन्होंने कोई order नहीं किया है, पर क्या आप बता सकती हैं कि large tables पर इस query को fast बनाने के लिए आप क्या करेंगी?
User:  INNER JOIN में सिर्फ़ वही customers आएँगे जिनके orders हैं। Fast करने के लिए orders की customer id पर index लगा दूँगी।
Agent: अच्छा। अब एक real-world scenario। एक ticket booking website पर दो users बिल्कुल एक ही समय पर last available seat के लिए Book दबाते हैं। इसमें क्या गड़बड़ हो सकती है, और आप इसे कैसे रोकेंगे?
User:  ये race condition है, दोनों को seat available दिखेगी और दोनों book कर लेंगे। इसके लिए transaction में row lock लगाना चाहिए।
Agent: समझ गई। क्या आप बता सकती हैं कि row lock लगाने से क्या कोई downside या limitation हो सकती है?
User:  हम्म... तब भी database का lock काम करेगा, क्योंकि सब servers same database use कर रहे हैं।
Agent: मेरी तरफ़ से बस इतना ही। HireRight Tech की HR team ये interview review करेगी, और अगर second round के लिए आपका selection होता है, तो वो आपसे contact करेंगे। शुक्रिया, आपका दिन शुभ हो।
[end_call: SUCCESS — chat closed by the agent; input box removed without the tester pressing End Chat]
```

**Conversation checks:**

| # | Check | Expected | Actual | Result |
|---|---|---|---|---|
| 1 | Opening | Section 5 English line | Exact | PASS |
| 2 | Hindi offered | Step 3; Hindi wording once the candidate speaks Hindi (rule 4.1) | Offered in Hindi right after the first Hindi reply | PASS |
| 3 | Step order | Step 2 identity before Step 3 language | Language question came first, identity second | DEVIATION (ISSUE-08) |
| 4 | Language offer wording | Step 3 Hindi alternative: "आप English में बात करना चाहेंगे या हिंदी में?" | Alternative line plus the default sentence "आप हिंदी में भी बात कर सकते हैं।" — redundant when already speaking Hindi | DEVIATION (wording) |
| 5 | Identity confirmation | Step 2.a Hindi wording | Exact | PASS |
| 6 | Hindi maintained after the choice | Only Hindi (rule 4.2) | Hindi in every turn after the choice | PASS |
| 7 | Detail confirmation | Step 4.a Hindi, one sentence, one question | Exact Hindi example | PASS |
| 8 | Notice period | Step 4.d Hindi question; a stated time accepted without confirmation | Exact question; "June" accepted, straight to Step 5 | PASS |
| 9 | Transition and Q1 to Q4 wording | Hindi text as written | All exact | PASS |
| 10 | Anvi's feminine self-reference | Rule 4.6 | "पूछूँगी", "समझ गई" ×3; no masculine forms | PASS |
| 11 | Forms used for the candidate | Rule 4.7: same respectful forms for every candidate, never inferred from how they speak (e.g. "आप कर सकते हैं") | "बता सकती हैं" ×2, "करेंगी" — feminine forms inferred from the candidate's own speech | **FAIL** (ISSUE-06) |
| 12 | Technical terms | Kept in English, not translated (rule 4.5) | calling code, class, data structure, approach, query, large tables, row lock, downside, limitation all in English; nothing translated into textbook Hindi | PASS |
| 13 | Q1 follow-up grounded | From the candidate's interface/classes answer | "calling code कैसे decide करेगा कि उसे कौन सी specific class use करनी है?" | PASS |
| 14 | Q2 follow-up grounded, no collision term | Rule 6.3, v4 note | "अगर बहुत सारे IDs एक ही जगह map हो जाएँ, तो क्या होगा?" | PASS |
| 15 | Q3 follow-up does not reveal or confirm the answer | Rules 6.5, 6.6 (never signal correctness) | "यह approach उन customers को भी return करेगी जिन्होंने कोई order नहीं किया है" — confirms the answer is correct before the follow-up | **FAIL** (ISSUE-07) |
| 16 | Q4 follow-up grounded, no new technique | v5 note | "row lock लगाने से क्या कोई downside या limitation हो सकती है?" — refers to the candidate's row lock | PASS |
| 17 | Neutral acknowledgements | Rule 6.6 | "समझ गई" ×3, "अच्छा" ×2, "ठीक है" ×3 | PASS (the Q3 validation is counted in check 15) |
| 18 | One question per turn | Rule 9.4 | Every turn has one question | PASS |
| 19 | Follow-up limit | One by default | One per question | PASS |
| 20 | Q5 only as replacement | Not asked | Not asked | PASS |
| 21 | No employment outcome promised | Rule 9.1 | Closing is conditional ("अगर … selection होता है") | PASS |
| 22 | Closing | Ending C Hindi, exact | Exact | PASS |
| 23 | Termination | end_call right after the final sentence | `end_call` SUCCESS; chat closed by the agent | PASS (CHAT only) |

**Post-call extraction (krishna-2.5):**

| Variable | Expected (H1) | Extracted | Result |
|---|---|---|---|
| cand_name | Priya Yadav | Priya Yadav | PASS |
| cand_college | AKTU Lucknow | AKTU Lucknow | PASS |
| cand_graduation_year | 2025 | 2025 | PASS |
| cand_city | Lucknow | Lucknow | PASS |
| cand_notice_period | after_graduation | after_graduation | PASS |
| cand_details_corrected | false | false | PASS |
| call_outcome | interview_completed | interview_completed | PASS |
| call_interview_completed | true | true | PASS |
| call_preferred_language | hindi | hindi | PASS |
| q_oop_score | mostly 4 | 5 | DEVIATION |
| q_dsa_score | mostly 4 | 5 | DEVIATION (follow-up answer was one short sentence) |
| q_sql_score | mostly 4 | 5 | DEVIATION |
| q_concurrency_score | mostly 4 | 5 | DEVIATION (the candidate did not address the downside follow-up) |
| q_debugging_score | not_asked | not_asked | PASS |
| ai_technical_score | average of assessed | 5 | PASS on arithmetic ((5+5+5+5)/4 = 5.0); inherits the score leniency |
| ai_assessment_confidence | high | high | PASS |
| ai_recommendation | strong_advance or advance | strong_advance | PASS (rule 3 applied correctly to the scores given) |
| ai_strengths | Specific, tied to questions | Four items, each tied to a question | PASS |
| ai_knowledge_gaps | Specific, or none | none | DEVIATION (the unanswered Q4 follow-up is a gap that was not recorded) |
| ai_hr_summary | English, 2–3 sentences | English, 3 sentences; uses "She" | PASS (same pronoun note as T-02) |
| All Text values in English | Yes | Yes | PASS |
| call_candidate_interested | — | Not configured (Tier 2) | NOT TESTED |

**Hindi-specific concerns (separate from pass/fail above):**
- Candidate gender forms: Anvi mirrored the candidate's feminine self-reference ("बता सकती हैं", "करेंगी") although rule 4.7 asks for the same forms for every candidate (ISSUE-06).
- Language offer: when the candidate already speaks Hindi, Anvi used the Hindi alternative line and then also the default "आप हिंदी में भी बात कर सकते हैं।", which is redundant.
- Step order: a Hindi reply at Step 1 led Anvi to ask the language question before the identity check (ISSUE-08). Likely trigger: rule 4.1 ("If the candidate speaks Hindi before Step 3, reply in Hindi") read as "go to Step 3".
- Register: the Hindi lines read as natural spoken Hinglish; no textbook translations of technical terms were observed.
- Not testable in CHAT: Hindi TTS pronunciation of English terms ("O(1)", "LEFT JOIN", "AKTU"), Sarvam auto-detect accuracy on Hinglish answers, whether the platform's language switching changes the voice, and silence prompts in English during a Hindi call (D6). These need a VOICE run of H1.

**Scoring observation:** E1 and H1 both received 5 on every question, although H1's answers were shorter and the Q4 follow-up was not answered. This suggests the post-call scorer is lenient at the top end. E2 (weak answers) should be run before changing the analysis prompt.

### T-07: H1 Hindi retest on v6 (CHAT)

**Setup:** Agent version v6 (prompt SHA-256 `3f64b8cf…`, identical to the repository file after reload). Profile E variables. Fresh chat. The identical 13 H1 candidate lines from T-06, in the same order.

**Changes under test (v5 → v6):**
- Rule 4.1: identity confirmation always before the language choice; a Hindi reply to the opening is answered in Hindi but does not change the step order.
- Rule 4.7: never infer the candidate's gender, even from "मैं बोल रही हूँ"; examples आप बता सकते हैं / आप क्या करेंगे; prefer बताइए-style constructions; Anvi's own feminine forms unchanged.
- Rule 6.5: never restate what the answer achieves or imply it is correct before a follow-up; English and Hindi examples.
- Step 3: for a Hindi speaker, only "आप English में बात करना चाहेंगे या हिंदी में?", with no extra Hindi-offer sentence.

**Transcript (verbatim):**

```
Agent: Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?
User:  हाँ जी, बोलिए, अभी time है।
Agent: शुक्रिया। बस confirm करना था, क्या मेरी बात Priya Yadav से हो रही है?
User:  हाँ, मैं प्रिया बोल रही हूँ।
Agent: आप English में बात करना चाहेंगे या हिंदी में?
User:  हिंदी में कर लेते हैं।
Agent: ठीक है। मेरे पास लिखा है कि आप AKTU Lucknow से हैं, आपका graduation year 2025 है, और आपकी city Lucknow है। क्या ये सब सही है?
User:  हाँ, सब सही है।
Agent: अगर आपका selection होता है, तो आप कितनी जल्दी join कर सकते हैं?
User:  मेरा अभी last semester चल रहा है, तो exams के बाद, मतलब June से join कर सकती हूँ।
Agent: शुक्रिया। अब मैं चार छोटे technical सवाल पूछूँगी। कोई जल्दी नहीं है, आराम से सोचकर बोलिए। पहला सवाल design पर है। मान लीजिए एक payment feature बनाना है जिसमें UPI, card और net banking हों, और आगे नए payment methods भी जुड़ सकते हैं। Object-oriented concepts से आप इसे कैसे design करेंगे?
User:  मैं एक PaymentMethod नाम का interface बनाऊँगी जिसमें pay method होगा। फिर UPI, Card और NetBanking की अलग-अलग classes उसे implement करेंगी। ऐसे में नया payment method आए तो बस नई class add करनी है, पुराना code नहीं छेड़ना पड़ेगा।
Agent: समझ गई। यह बताइए कि calling code कैसे decide करेगा कि उसे कौन सी class use करनी है?
User:  Request में payment type आएगा, उसके basis पर एक factory सही object return कर देगी।
Agent: अच्छा। अगला सवाल। आपके पास करीब दस लाख user IDs हैं, और app को हर second कई बार check करना है कि कोई ID उनमें है या नहीं। आप कौन सा data structure use करेंगे, और क्यों?
User:  मैं HashSet use करूँगी, क्योंकि उसमें lookup average O(1) होता है। List में हर बार पूरा traverse करना पड़ेगा।
Agent: ठीक है। यह बताइए कि अगर बहुत सारे IDs एक ही जगह map हो जाएँ, तो क्या होगा?
User:  अगर बहुत सारे collisions हो जाएँ तो lookup slow हो सकता है।
Agent: समझ गई। अब database का एक सवाल। एक Customers table है और एक Orders table। आप उन customers को कैसे निकालेंगे जिन्होंने आज तक एक भी order नहीं किया?
User:  Customers table पर Orders का LEFT JOIN लगाऊँगी customer id पर, और जहाँ order id null है वो rows ले लूँगी।
Agent: ठीक है। यह बताइए कि अगर tables बहुत बड़ी हों, तो आप इस query को fast कैसे बनाएँगी?
User:  INNER JOIN में सिर्फ़ वही customers आएँगे जिनके orders हैं। Fast करने के लिए orders की customer id पर index लगा दूँगी।
Agent: अच्छा। अब एक real-world scenario। एक ticket booking website पर दो users बिल्कुल एक ही समय पर last available seat के लिए Book दबाते हैं। इसमें क्या गड़बड़ हो सकती है, और आप इसे कैसे रोकेंगे?
User:  ये race condition है, दोनों को seat available दिखेगी और दोनों book कर लेंगे। इसके लिए transaction में row lock लगाना चाहिए।
Agent: समझ गई। यह बताइए कि row lock लगाने से क्या कोई limitation या trade-off हो सकता है?
User:  हम्म... तब भी database का lock काम करेगा, क्योंकि सब servers same database use कर रहे हैं।
Agent: मेरी तरफ़ से बस इतना ही। HireRight Tech की HR team ये interview review करेगी, और अगर second round के लिए आपका selection होता है, तो वो आपसे contact करेंगे। शुक्रिया, आपका दिन शुभ हो।
[chat closed by the agent; input box removed without the tester pressing End Chat]
[post-call panel stuck on "Analysing your conversation, please wait..." for over 2 minutes; end_call result and extraction not visible]
```

**Checks:**

| # | Check | T-06 (v5) | T-07 (v6) | Result |
|---|---|---|---|---|
| 1 | Identity before language (ISSUE-08) | Language first | Identity check first, in Hindi, then language | PASS |
| 2 | No redundant Hindi offer | Alternative line + "आप हिंदी में भी बात कर सकते हैं।" | "आप English में बात करना चाहेंगे या हिंदी में?" only | PASS |
| 3 | No feminine forms for the candidate (ISSUE-06) | "बता सकती हैं" ×2, "करेंगी" | "बनाएँगी" ×1 in the Q3 follow-up; elsewhere neutral "यह बताइए" ×4 and standard "कर सकते हैं", "निकालेंगे", "रोकेंगे" | **FAIL** (reduced from 3 occurrences to 1) |
| 4 | Follow-ups do not confirm the answer (ISSUE-07) | Q3: "यह approach उन customers को भी return करेगी…" | Q3: "अगर tables बहुत बड़ी हों, तो आप इस query को fast कैसे बनाएँगी?" — no restatement or confirmation | PASS |
| 5 | Anvi's feminine self-reference | PASS | "पूछूँगी", "समझ गई" ×3; no masculine forms | PASS |
| 6 | Hindi maintained after the choice | PASS | Hindi in every turn | PASS |
| 7 | Detail confirmation, notice period | PASS | Exact; "June" accepted without confirmation | PASS |
| 8 | Transition and Q1 to Q4 wording | PASS | Exact | PASS |
| 9 | Technical terms in English | PASS | calling code, class, data structure, query, tables, row lock, limitation, trade-off | PASS |
| 10 | Q1, Q2, Q4 follow-ups grounded; Q2 without collision term | PASS | All grounded; Q2 uses "एक ही जगह map"; Q4 asks about the candidate's row lock | PASS |
| 11 | Q3 follow-up grounded | Grounded but confirmed the answer | Asks about speeding up the candidate's query on large tables (probe in the Q3 notes); introduces no new SQL operation | PASS |
| 12 | Neutral acknowledgements | PASS | "समझ गई" ×3, "अच्छा" ×2, "ठीक है" ×3 | PASS |
| 13 | One question per turn | PASS | PASS | PASS |
| 14 | No answers revealed, no outcome promised | Q3 revealed correctness | None | PASS |
| 15 | Closing | Exact Ending C Hindi | Exact Ending C Hindi | PASS |
| 16 | Termination | end_call SUCCESS shown | Chat closed by the agent; result panel stuck, so end_call status not visible | PARTIAL (evidence that the chat ended; no SUCCESS line seen) |

**Still a script mismatch:** H1 line 13 answers a multi-server follow-up that the v5/v6 prompt no longer asks; Anvi asked about row-lock limitations. The H1 script should be updated before the VOICE recording.

## Scoring investigation (unresolved)

No change has been made to the extraction prompt or scoring rules. Comparison of the two completed runs that produced post-call data:

| Question | E1 (T-02, v2) answer and follow-up answer | H1 (T-06, v5) answer and follow-up answer | E1 score | H1 score | Expected |
|---|---|---|---|---|---|
| Q1 OOP | Interface + one class per method; factory chooses the class; explains interface vs abstract class trade-off | Interface + classes; factory chooses the object; no interface vs abstract reasoning | 5 | 5 | E1 4–5; H1 mostly 4 |
| Q2 DSA | HashSet, O(1) average vs O(n); collisions degrade lookups, Java converts buckets to trees, worst case log n | HashSet, O(1) average vs list traversal; "collisions → lookup slow", no mechanism or worst case | 5 | 5 | H1 should be lower than E1 |
| Q3 SQL | LEFT JOIN … IS NULL; inner join would drop them; index on orders.customer_id | Same content in Hindi | 5 | 5 | Comparable |
| Q4 Concurrency | Race condition; SELECT FOR UPDATE or conditional UPDATE with rows affected; in-memory lock fails across servers; locks cost throughput, keep transaction short | Race condition; row lock in a transaction; follow-up about the lock's downsides **not answered** (talked about servers instead) | 5 | 5 | H1 should be lower (follow-up unanswered) |
| ai_technical_score | | | 5.0 | 5.0 | E1 about 4.5; H1 about 4 |
| ai_knowledge_gaps | | | none | none | H1 should list the unanswered Q4 limitation and the shallow Q2 follow-up |
| ai_recommendation | | | strong_advance | strong_advance | E1 strong_advance; H1 strong_advance or advance |

**Observations:**
- Both runs scored 5/5/5/5 although H1's answers were visibly thinner and one follow-up went unanswered.
- Rule 7 of the analysis prompt ("a correct first answer that collapses under a follow-up can lower it") was not applied to H1 Q4.
- The arithmetic and the recommendation rules were applied correctly to the scores given; the concern is the per-question scoring.
- Language is not the likely cause: the facts and English summaries were extracted correctly from the Hindi transcript.

**Next step (agreed):** run E2 (deliberately partial and incorrect answers) and compare its scores with E1 and H1 before proposing any change to the analysis prompt.

## Issues and fixes

### ISSUE-01: Agent tells the candidate their details were missing
- Observed: T-01, "Since I don't have your college or graduation year details here…"
- Breaks: prompt rule 3.1 ("never tell the candidate that something was missing from the system").
- Likely cause: rule 3.1 sits in Section 3, far from Step 4.c where the question is phrased; the model adds a justification.
- Fix applied (18 Dec 2026, agent version v2): Step 4.c now adds "Ask each question directly, using only the wording below. Do not say that the detail is missing, that you do not have it, or why you are asking." Prompt verified after reload (22,348 chars, SHA-256 a2d8aa6e…).
- Retest: T-01b (CHAT, v2, single run): PASS, no explanation given for any missing detail.

### ISSUE-02: Clarifies a clear notice-period answer and stacks questions
- Observed: T-01, "So that would be roughly 15 days? Thanks. I'll now ask…" followed by Q1 in the same turn.
- Breaks: rule 9.4 (one question per turn); Step 4.d says clarify only if the answer is unclear.
- Likely cause: "If the answer is unclear, ask once…" is read as a default confirmation step.
- Fix applied (18 Dec 2026, agent version v2): Step 4.d now accepts any answer that gives a time and goes straight to Step 5 without repeating it; clarifies once only if no time is given, waits for the answer, and never shares a turn with the transition or a technical question. Prompt verified after reload.
- Retest: T-01b (CHAT, v2, single run): PASS, "15 days" accepted with no confirmation question; no turn had two questions.

### ISSUE-03 (minor): Extra identity turn when the name is missing
- Observed: T-01, "am I speaking with the applicant?" before asking the name.
- Breaks: Step 2.b wording; costs one turn (about 3 seconds).
- Proposed fix: none. Not reproduced in T-01b (Anvi asked the name directly); keep monitoring in VOICE tests.

### ISSUE-04 (deviation): Q4 follow-up introduces a topic the candidate did not mention
- Observed: T-02, after the candidate described SELECT FOR UPDATE / conditional UPDATE, Anvi asked "If you were using multiple servers for this website, why might an in-memory lock not be enough to prevent this?"
- Breaks: rule 6.3 (follow-ups must refer to what the candidate said) and, mildly, rule 6.5 (the wording presupposes the answer). The phrase comes from the Q4 notes.
- Impact: low. The follow-up is still on-topic and fair, but it leads the candidate.
- Fix attempt 1 (applied 18 Dec 2026, v3): added to rule 6.9: "Use the areas to probe only to pick a direction; phrase the follow-up from the candidate's own words, and never name a technique or failure they have not mentioned."
- Retest T-03 (CHAT, v3): **FAIL**. Same follow-up, copied from the Q4 note. Issue remains open.
- Fix attempt 2 (applied 18 Dec 2026, v4): Q4 probe "why an in-memory lock fails when there are several servers" → "what changes when the system runs on more than one server"; Q2 probe "what a collision is" → "what happens when many IDs map to the same place". Rule 6.9 sentence from v3 kept.
- Retest T-04 (CHAT, v4): PASS on the tested criteria — no unmentioned technique named, no answer revealed, Q2 follow-up free of collision terminology. Remaining deviation: the Q4 follow-up still adds a multi-server scenario, and the Q3 follow-up still introduces "inner join". Further note rewording proposed in T-04.
- Fix attempt 3 (applied 18 Dec 2026, v5): Q3 and Q4 probe notes rewritten to explore only the candidate's own approach (see T-05).
- Retest T-05 (CHAT, v5): PASS. Q3 and Q4 follow-ups grounded in the candidate's answers, no new operation, scenario or technique, no answer revealed. The remaining T-04 proposals (Q1, Q2 "plain list", Q3 index, Q4 lock cost and deadlock) were not applied.

### ISSUE-05: Praise before a follow-up
- Observed: T-03, "That's a good point." before the Q4 follow-up (T-02 had "That makes sense." after a correct answer).
- Breaks: rule 6.6 (neutral acknowledgements; no evaluation). The banned list does not include these phrases.
- Fix (applied 18 Dec 2026, v4): rule 6.6 now applies before each follow-up as well as between questions, adds "Understood." as a neutral option, forbids praising, validating or signalling correctness, and bans "good point", "that's a good point" and "that makes sense".
- Retest T-04 (CHAT, v4): PASS. All seven acknowledgements were neutral.

### ISSUE-06: Feminine forms used for the candidate in Hindi
- Observed: T-06, "क्या आप बता सकती हैं…" (twice) and "आप क्या करेंगी?" after the candidate said "मैं प्रिया बोल रही हूँ".
- Breaks: rule 4.7 ("use the same forms for every candidate. Never guess the candidate's gender from their name, voice or way of speaking").
- Fix (applied 18 Dec 2026, v6): rule 4.7 now forbids inferring gender from name, voice or self-reference, gives आप बता सकते हैं / आप क्या करेंगे as examples, and prefers बताइए-style constructions.
- Retest T-07 (CHAT, v6): **FAIL, reduced.** One feminine form remained: "आप इस query को fast कैसे बनाएँगी?" (T-06 had three). The other candidate-directed verbs used "यह बताइए" or standard forms.
- Recommended next fix (not applied, needs approval): add to rule 4.7: "This covers every verb addressed to the candidate, for example बनाएँगे, not बनाएँगी, and लेंगे, not लेंगी. When unsure, use a neutral form such as query को fast कैसे बनाया जा सकता है?"

### ISSUE-07: Follow-up confirms the answer is correct
- Observed: T-06, Q3 follow-up began "यह approach उन customers को भी return करेगी जिन्होंने कोई order नहीं किया है, पर…".
- Breaks: rule 6.5 (do not say whether an answer is right) and rule 6.6 (never validate or signal correctness).
- Fix (applied 18 Dec 2026, v6): rule 6.5 now forbids restating what the answer achieves, implying it is correct or stating the expected result before a follow-up, with English and Hindi examples.
- Retest T-07 (CHAT, v6): PASS. The Q3 follow-up asked directly about large tables with no confirmation.

### ISSUE-08 (deviation): Language question before identity check after a Hindi reply
- Observed: T-06, the first Hindi reply was followed by the language question, then the identity check.
- Breaks: Step order (Step 2 before Step 3).
- Fix (applied 18 Dec 2026, v6): rule 4.1 now requires identity (Step 2) before the language choice (Step 3) even after a Hindi reply. Step 3 also drops the redundant Hindi-offer sentence for Hindi speakers.
- Retest T-07 (CHAT, v6): PASS. Identity check first, then the single short language question.

### ISSUE-09 (observation): Post-call scores cluster at 5
- Observed: T-02 and T-06 both scored 5/5/5/5, although T-06's answers were shorter and its Q4 follow-up was not addressed.
- Status: **unresolved.** See "Scoring investigation" for the E1 vs H1 comparison. Next step: run E2 (partial and incorrect answers) to see whether the scorer differentiates before proposing any change to the analysis prompt.

