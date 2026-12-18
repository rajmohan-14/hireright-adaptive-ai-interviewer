# CallKaro Agent Configuration

Field names below come from the CallKaro documentation (docs.callkaro.ai, read 17 Dec 2026). The docs name the settings but give **no default values or numeric recommendations** for most of them. Where this file suggests a number, it is a **starting value to test**, not a documented default. Record the value you actually used in [`../evaluation/test_results.md`](../evaluation/test_results.md).

Legend: **[DOC]** the docs describe this setting · **[START]** suggested starting value, tune on test calls · **[VERIFY]** check your dashboard; send a screenshot if it looks different.

---

## 0. Live configuration on CallKaro (authoritative)

Read back from the dashboard on 18 Dec 2026. Agent ID `6b24f2f5ac3ca1eab4cbacf9`, Basic prompt mode. Where the planning sections below differ, **this table is what is actually configured.**

| Area | Configured value |
|---|---|
| Versions | v1 published (original prompt). v2 to v6 unpublished; **v6 is the current, frozen version** (prompt = `prompts/system_prompt.md`, 24,034 chars, SHA-256 `3f64b8cf…`). All versions share the settings below. |
| LLM | `callkaro/arjuna-2.5`, temperature 0.3. Secondary LLM not set. |
| Voice | Eleven Labs `eleven_v4_turbo`, "Tarini - Calm & Assertive Recovery Agent" (hi), speed 1.0, stability 0.5 |
| Transcriber | Sarvam `saaras:v4`, language `unknown` (auto-detect), mode Transcribe, transcriber prompt listing technical terms (Sarvam has no keyword field). Secondary transcriber not set. |
| Filler | None |
| Call initiation | Custom begin message for outbound and inbound = prompt Section 5 opening line; delay 1 s; initial-message interruption on |
| Call termination | End-call messages "Thank you, and have a good day." and "शुक्रिया, आपका दिन शुभ हो।" |
| Functions | `end_call`, description: use only right after the Section 10 final sentence |
| Silence / turn-taking | Silence strategy Basic, count 2, wait 8 s, silence message language English, Default prompts; silence duration 600 ms; endpointing 0.5 s / 6 s; interrupt min words 3 with the platform's non-interruptible word list; preemptive synthesis on; detect gender off |
| Language switching | On; allowed Hindi + English; lock-in 30 s; min words 4; platform instruction template kept with the interview rule appended. Switch Agent Language panel toggles all off. |
| Call settings | Indian number format on; auto rescheduling off; follow-up off; background noise off; noise cancellation on (1.00, Callkaro); voicemail off; time limit 600 s; disconnect timeout 30 s |
| Post-call | `callkaro/krishna-2.5` for all buckets; conversion reason and analysis prompt from `extraction_schema.md`; 20 Tier 1 variables; 8 drop-off reasons |
| Test data | Variables tab in the editor's right panel (`metadata.*` fields) |

Verified only through dashboard Test Chat (text). Voice, transcription, interruption handling and phone hang-up have **not** been tested.

## 1. Identity

| Setting | Value | Why |
|---|---|---|
| Agent name | `HireRight Anvi SDE Screener` | Exact string to submit. Plain ASCII, no special characters, so it matches when typed into the email. |
| Persona name (in prompt) | Anvi | Short, easy to say in both languages, sounds natural in Hindi and English. |
| Description (if the form has one) | `Bilingual (English/Hindi) AI interviewer for HireRight Tech. Runs 5-minute first-round SDE screenings with adaptive follow-ups and structured post-call assessment for HR.` | |

## 2. Prompt

| Setting | Value | Why |
|---|---|---|
| Prompt mode [DOC] | **Basic** (single box) | Fastest to paste and edit under time pressure. The prompt already follows CallKaro's 8-section structure, so it can be split into Advanced mode boxes later (Role, Goal, Instructions, Call Flow, Guardrails, Rebuttals). |
| System prompt | Paste the whole of [`../prompts/system_prompt.md`](../prompts/system_prompt.md) | Uses the documented `{{metadata.key}}` syntax. No emojis or arrows, as the docs advise. |

## 3. LLM

| Setting | Value | Why |
|---|---|---|
| Model [DOC] | `callkaro/arjuna-2.5` | The docs recommend it for real-time voice conversations. |
| Temperature [DOC] [START] | `0.3` | Range is 0–1. Low enough to follow the flow and guardrails, high enough for follow-ups that react to the answer rather than sounding canned. |
| Secondary LLM [DOC] | Any GPT or Gemini model your dropdown offers [VERIFY] | Failover if the primary is down. |

If follow-ups come out generic in testing (not referring to what the candidate said), try a GPT-family model from the dropdown as primary and compare on the same test script before switching.

## 4. Voice (TTS)

| Setting | Value | Why |
|---|---|---|
| Provider [DOC] | **ElevenLabs** | The docs recommend it for Hindi and English agents. |
| Voice | A **female** voice that handles both Indian English and Hindi [VERIFY] | The prompt uses feminine Hindi forms ("बोल रही हूँ"), so the voice must match. Listen to a Hindi sample before choosing. |
| Voice Speed [DOC] [START] | Slightly below default (about 0.95) | Technical questions are long; a slightly slower pace improves comprehension on phone audio. |
| Voice Stability [DOC] [START] | Middle of the range | Too low sounds erratic; too high sounds robotic. |
| Breaktime [DOC] | On | Short pauses after commas make long scenario questions easier to follow. |
| Alternative | Sarvam `bulbul:v4-flash` [DOC] | Cheaper, Indian-native voices. A/B it against ElevenLabs if Hindi pronunciation is weak. |

## 5. Transcriber (STT)

| Setting | Value | Why |
|---|---|---|
| Provider [DOC] | **Sarvam** | The docs call it the top pick for Hindi and Indian-language calls and say it handles Hinglish naturally. |
| Transcriber Model / Language [DOC] [VERIFY] | Hindi or the code-mixed option if offered | Candidates mix English technical terms into Hindi sentences. |
| Fallback | **Soniox** with English and Hindi both selected, plus Keywords [DOC] | Soniox allows multiple languages and a keyword list, useful for technical vocabulary. |

**Quick A/B test (10 minutes):** make two test calls, one per transcriber, and read the same three lines:
1. "I would use a HashSet because lookup is O of one on average."
2. "Main LEFT JOIN use karunga aur jahan order ID null hai woh rows lunga."
3. "Yeh race condition hai, isko row lock ya optimistic locking se handle karenge."

Keep the provider that gets the technical terms right. Write the result in `evaluation/test_results.md`.

**Keywords list (for Soniox, Deepgram or Azure):**
`HashSet, HashMap, binary search, linked list, array, polymorphism, inheritance, interface, abstract class, encapsulation, SQL, LEFT JOIN, INNER JOIN, NOT EXISTS, index, primary key, foreign key, transaction, race condition, deadlock, mutex, optimistic locking, thread, process, API, REST, 500 error, stack trace, UPI, net banking, notice period`

## 6. Language switching

| Setting | Value | Why |
|---|---|---|
| Default Language [DOC] | English | The brief says start in English. |
| Language Switching [DOC] | On | Lets the platform switch voice/STT handling when the candidate moves to Hindi. |
| Allowed Languages [DOC] | English, Hindi | Stops accidental switches into other languages. |
| Language Switch Min Words [DOC] [START] | 4 | Hinglish answers contain English technical words; a low threshold would flip back and forth. |
| Language Lock-in Time [DOC] [START] | 30 sec | Prevents rapid flip-flopping mid-answer. |
| Language Switching V1 (consent) [DOC] | Off | The prompt already asks the candidate's preference explicitly; a second consent step would be redundant. |
| Language Switching Instructions [DOC] | `Switch to Hindi when the candidate chooses Hindi or speaks mostly Hindi for two turns in a row. Switch to English when the candidate chooses English or speaks mostly English for two turns in a row. English technical words inside a Hindi sentence do not count as English.` | Same rule as prompt Section 4, so prompt and platform never disagree. |

Watch for one failure: the platform and the prompt disagreeing about the language. If the agent switches against the candidate's choice in testing, raise Min Words first.

## 7. Call initiation and termination

| Setting | Value | Why |
|---|---|---|
| Initiation [DOC] | **Agent Initiates with Custom Message** | Guarantees the AI disclosure is spoken identically on every call, and the line can be cached. |
| Custom message | `Hello! This is Anvi, an AI interviewer calling from HireRight Tech about your application for the Software Development Engineer role. Do you have about five minutes for a short technical screening call right now?` | Contains no metadata, so it never reads an empty name. Must match the line quoted in prompt Section 5. |
| Initial Delay for Outbound Calls [DOC] [START] | 1 sec | Gives the candidate time to say "hello" without talking over them. |
| Allow Initial Message Interruption [DOC] | On | A wrong-number or busy person can cut in immediately. |
| End Call function (In-Call Functions) [DOC] [VERIFY] | **Enable** | Primary way the call actually hangs up. See section 7a. |
| Call Termination / End Call Message [DOC] [VERIFY] | See section 7a | |

## 7a. How the call actually ends

The prompt **cannot hang up a call by itself.** Saying "have a good day" ends nothing unless the dashboard is set up for it.

| Layer | Controlled by | What it does |
|---|---|---|
| What is said at the end | **Prompt** Section 10 | Seven endings (C, W, B, N, S, L, X). Each finishes with one fixed sentence: "Thank you, and have a good day." / "शुक्रिया, आपका दिन शुभ हो।" Then the prompt tells the agent to use the End Call function. |
| Hanging up | **Dashboard**, In-Call Functions, **End Call** [DOC] | Documented as ending the call from the agent's side once its task is done. Enable it and give it a description such as: `Use this immediately after you have said the final sentence of an ending from Section 10 of your instructions. Never use it at any other time.` |
| Closing-message trigger | **Dashboard**, Call Termination / End Call Message [DOC] [VERIFY] | Documented as: once the agent speaks the configured message, it ends the call. The docs do not say whether matching is exact, whether more than one message is allowed, or whether it works per language. **Screenshot needed.** If it accepts only one English message, test whether Hindi calls still end via the End Call function; do not rely on this field alone. |
| Backstop: silence | **Dashboard**, Silence Message Count + Disconnect Timeout | Ends unresponsive calls even if the agent never reaches an ending. |
| Backstop: time | **Dashboard**, Time Limit (600 s) | Hard stop; shows in call history as `SESSION_TIMEOUT`. |

**How to verify:** call history shows a hangup reason. `PARTICIPANT_REMOVED` means the AI agent hung up (what we want). `CLIENT_INITIATED` means you hung up, so the ending did not work. Run edge case 14 for endings C, W, B and N.

## 8. Silence and turn-taking (Agent Configurations)

| Setting | Value [START] | Why |
|---|---|---|
| Wait Till User Reply (sec) | 8 | Candidates think before answering technical questions; a short wait makes the agent nag. |
| Silence Message Count | 2 | Matches prompt Path S: check once, then close. |
| Silence Mode | Dynamic, if available | Lets the silence prompt follow the call language. |
| Silence Instructions | `First silence: ask "Are you still there?" and briefly repeat the current question in the call language. Second silence: say "It seems we're having trouble hearing each other, so I'll end the call here. Thank you, and have a good day." or the Hindi version from Ending S, then end the call.` | Same rule as prompt Path S. |
| Silence Duration (ms) | 1000 | Explanations contain mid-sentence pauses; too short and the agent cuts the candidate off. |
| Min / Max Endpointing Delay (sec) | 0.6 / 3 | Same reason; tune down if the agent feels slow. |
| Interrupt Min Words | 2 | "Hmm" or "okay" should not stop the agent mid-question. |
| Preemptive Synthesis | On | Lower perceived latency. Turn off if the agent starts replying before the candidate finishes. |
| TTS Caching Strategy | Sentence-Level | Fixed lines (opening, closing, questions) benefit; follow-ups stay dynamic. |
| Detect Gender | **Off** | A hiring screen should not personalise by perceived gender. |

## 9. Filler

| Setting | Value | Why |
|---|---|---|
| Filler type [DOC] | **None** to start | A static list would play English fillers in Hindi calls. A dynamic filler can say "Great!" after a wrong answer, which leaks evaluation. Enable Dynamic only if pauses feel long, with this filler prompt: `One to three neutral words in the language the candidate is speaking, such as okay, hmm, ठीक है. Never evaluate the answer. No questions.` |

## 10. Call settings

| Setting | Value | Why |
|---|---|---|
| Format To Number As Indian | On | Test numbers are Indian 10-digit. |
| Auto Rescheduling | Off for testing | Avoids surprise calls to your test phone. In production it is the platform-native way to handle busy candidates (see design decisions). |
| Followup | Off | Each screening should be independent. |
| Background Noise | Off | A clean line suits an interview. |
| Noise Cancellation | On, strength 1.00, strategy Callkaro | Docs recommendation. Candidates often call from hostels and streets. |
| Leave Voicemail Message | Off | An interview should not be left as a voicemail. |
| Time Limit (sec) | 600 | Hard stop at 10 minutes; normal calls take 4–7. |
| Disconnect Timeout (sec) [START] | 30 | |

## 11. Post-call analysis

See [`extraction_schema.md`](extraction_schema.md). Post Call Strategy Model: `callkaro/krishna-2.5` (docs recommendation for analysis and extraction).
