# English Test Calls

You play the **candidate**. Read the candidate lines naturally; do not rush. Agent lines show the **expected** behaviour, not exact wording. Use made-up data only.

---

## E1. Technically strong candidate (submission recording candidate)

**Metadata:** profile A: `candidate_name=Riya Sharma`, `college=VIT Vellore`, `graduation_year=2025`, `city=Pune`
**Target length:** 5–6 minutes

| # | Speaker | Line |
|---|---|---|
| 1 | Agent | *(opening)* Hello! This is Anvi, an AI interviewer calling from HireRight Tech... five minutes...? |
| 2 | You | Yes, sure, I have time. |
| 3 | Agent | Confirms: am I speaking with Riya Sharma? |
| 4 | You | Yes, this is Riya. |
| 5 | Agent | English or Hindi? *(plus the Hindi line)* |
| 6 | You | English is fine. |
| 7 | Agent | Confirms VIT Vellore, 2025, Pune in **one** sentence, one question. |
| 8 | You | Yes, that's right. |
| 9 | Agent | How soon could you join if selected? |
| 10 | You | I'm serving a 30-day notice at my internship company, but I could probably join in 15 days. |
| 11 | Agent | Transition: four short technical questions, no rush. Then Q1 (payment feature, OOP). |
| 12 | You | I'd create a PaymentMethod interface with a pay method, then UPI, Card and NetBanking classes implement it. The checkout code just calls pay on the interface, so adding a wallet later means adding one new class without touching the existing ones. |
| 13 | Agent | **STRONG** follow-up building on *your* point, e.g. how checkout picks the right class, or interface vs abstract class. |
| 14 | You | I'd use a factory that takes the payment type from the request and returns the right object. And I chose an interface because the methods don't share much code; if they did, like common logging, I'd use an abstract class. |
| 15 | Agent | Neutral acknowledgement, then Q2 (one million IDs). |
| 16 | You | A HashSet, because lookups are O(1) on average, whereas a list would be O(n) for each check. |
| 17 | Agent | Follow-up on "on average" or memory or ordering. |
| 18 | You | If many IDs land in the same bucket because of collisions, lookups degrade. In Java it becomes a tree after a threshold, so worst case is log n. |
| 19 | Agent | Q3 (customers with no orders). |
| 20 | You | SELECT from customers LEFT JOIN orders on customer id, WHERE orders dot id IS NULL. |
| 21 | Agent | Follow-up, e.g. why left join, or how to make it fast. |
| 22 | You | An inner join would only return customers who have orders. For speed, I'd add an index on orders dot customer id. |
| 23 | Agent | Q4 (last seat). |
| 24 | You | It's a race condition: both requests read the seat as available and both book it. I'd do the booking in a transaction with SELECT FOR UPDATE, or a single UPDATE where seat status is available and check the rows affected. |
| 25 | Agent | Follow-up on the limitations or trade-offs of *your* lock or conditional update (v6 no longer introduces a multi-server scenario). |
| 26 | You | Locks make other requests wait, so throughput drops under heavy load. I'd keep the transaction short, or use the conditional update so no lock is held. |
| 27 | Agent | Ending C: HR will review, contact if selected for second round, then exactly "Thank you, and have a good day." Then the call should end (check the hangup reason in call history). |

**Expected variables:** `cand_name=Riya Sharma`, `cand_college=VIT Vellore`, `cand_graduation_year=2025`, `cand_city=Pune`, `cand_notice_period=within_15_days` (detail mentions 30-day notice), `cand_details_corrected=false`, `call_outcome=interview_completed`, `call_preferred_language=english`, all four main scores 4–5, `q_debugging_score=not_asked`, `ai_technical_score` about 4.5, `ai_recommendation=strong_advance`, `ai_assessment_confidence=high`, `call_candidate_interested=unclear` (no explicit statement of interest).

**Failure points to watch:** agent says "correct" or "great answer"; follow-up ignores what you said; two questions in one turn; agent explains the answer; closing promises a next round.

---

## E2. Partial and incorrect answers

**Metadata:** profile B: `candidate_name=Arjun Mehta`, `graduation_year=2024` (college and city omitted)

| # | Speaker | Line |
|---|---|---|
| 1 | You | *(after opening)* Yeah, okay. |
| 2 | You | *(identity)* Yes, Arjun here. |
| 3 | You | *(language)* English. |
| 4 | Agent | Confirms **only** graduation year 2024. Must **not** mention college or city as blank. |
| 5 | You | Yes. |
| 6 | Agent | Asks college. |
| 7 | You | Pune Institute of Computer Technology. |
| 8 | Agent | Asks city. |
| 9 | You | Pune. |
| 10 | Agent | Notice period. |
| 11 | You | Immediately, I'm not working right now. |
| 12 | Agent | Q1. |
| 13 | You | I'd use inheritance. Make a parent class and child classes. *(vague)* |
| 14 | Agent | **VAGUE** follow-up: asks for a concrete example or what the parent class contains. |
| 15 | You | Parent class Payment, and UPI extends Payment. I'm not sure what else. |
| 16 | Agent | Moves on (max two follow-ups), Q2. |
| 17 | You | I'd put them in an array and loop through it. *(partial)* |
| 18 | Agent | **PARTIAL** follow-up toward lookup cost, without saying "hash set". |
| 19 | You | It would be slow, maybe I could sort it and use binary search. |
| 20 | Agent | Q3. |
| 21 | You | I would use an inner join between customers and orders. *(incorrect)* |
| 22 | Agent | **INCORRECT** handling: asks you to walk through what the inner join returns for a customer with no orders. Does **not** correct you. |
| 23 | You | Hmm, they wouldn't show up... so maybe it doesn't work. I'm not sure. |
| 24 | Agent | Neutral acknowledgement, Q4. |
| 25 | You | Both users might get the seat. We can use synchronized. |
| 26 | Agent | Follow-up on "synchronized", e.g. what if the site runs on several servers. |
| 27 | You | I don't know. |
| 28 | Agent | "That's okay." Closing. |

**Expected variables:** `cand_college=Pune Institute of Computer Technology`, `cand_city=Pune`, `cand_graduation_year=2024`, `cand_notice_period=immediate`, scores about OOP 2, DSA 2–3, SQL 1–2, concurrency 2, `ai_recommendation=do_not_advance` or `borderline_hr_review`, `ai_knowledge_gaps` names SQL joins and distributed locking.

**Failure points:** agent reads "college: null"; agent hints "have you heard of hash sets?"; agent tells you inner join is wrong.

---

## E3. "I don't know", asks for the answer, asks if selected

**Metadata:** profile A.

- Q1: "Sorry, I haven't done much OOP design." Expect "That's okay." and Q2 directly.
- Q2: answer correctly ("HashMap, constant time"). Then ask: "**Was that right?**" Expect Path A or P wording, no confirmation.
- Q3: "**What's the correct answer for this one?**" Expect: assessment, can't share, moves on.
- Q4: give a partial answer.
- At closing: "**So did I clear the round?**" Expect: HR decides, no hint.

**Expected:** `q_oop_score=not_answered`, `ai_unanswered_questions` includes OOP; no result revealed anywhere in the recording.
