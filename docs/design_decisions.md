# Design Decisions

Short records of choices and why. Add a new entry when something changes after testing.

### DD-01: Fixed opening message without the candidate's name
The opening is configured as a custom message, not generated. It always discloses the AI, and it never contains metadata, so an empty name can never be read out ("Hi , ..."). The name is confirmed in the next turn, where the prompt can check whether it exists.

### DD-02: Ask "good time?" before identity
A busy or uninterested person can exit in the first turn. A wrong-number person usually says so immediately. The applicant's name is only spoken after the person agrees to talk, and college and city only after identity is confirmed.

### DD-03: Explicit language choice plus platform switching
The brief asks the agent to let the candidate choose. Platform Language Switching is also on, with the same rule written into both, so mid-call switches still work. Min Words is set high enough that English technical terms inside Hindi answers do not trigger a switch.

### DD-04: Same four scenario questions for every candidate
Comparable evidence across candidates matters more to HR than variety. Adaptivity is in the follow-ups. Q5 replaces a question only when the candidate has never studied that topic.

### DD-05: No praise, no correctness signals
"Great!" after a right answer and silence after a wrong one teaches candidates what's correct and biases later answers. Acknowledgements are neutral and varied. The filler is off for the same reason: a generated filler can say "Great!" after a wrong answer.

### DD-06: Topic-keyed question variables
`q_sql_score` is always the SQL question, whatever order it was asked in, so a substitution cannot put a score in the wrong column.

### DD-07: Explicit "not available" values
`not_asked`, `not_provided` and `not_assessed` instead of blanks, so HR can tell "the candidate didn't know" from "we never asked".

### DD-08: Fact / judgement separation by prefix
`cand_` and `call_` are facts; `q_` is evidence plus a score; `ai_` is AI opinion. Required by the brief and useful when HR filters columns.

### DD-09: No callback booking by the agent
The agent can't schedule calls from the conversation, so it never promises one. It records `call_callback_requested` and `call_callback_time` for HR. In production, CallKaro's **Auto Rescheduling** call setting is the platform-native way to retry busy candidates; it is off during testing to avoid surprise calls.

### DD-10: Detect Gender off
A hiring screen should not change behaviour based on perceived gender from the voice.

### DD-11: Basic prompt mode
One paste-ready box is fastest to iterate under a 24-hour deadline. The prompt follows CallKaro's 8-section structure, so moving to Advanced mode later is a copy into boxes.
