# HireRight Adaptive AI Interviewer

A bilingual (English / Hindi / Hinglish) voice agent that runs first-round SDE screening calls for **HireRight Tech**, built on the **[CallKaro AI](https://callkaro.ai)** voice-agent platform as a Forward Deployed Engineer assignment.

**Agent name on CallKaro:** `HireRight Anvi SDE Screener` · **Persona:** Anvi, an AI interviewer

## Status

This table is the honest state of the project. A box is ticked only after the item is configured on the dashboard **and** tested on a real call.

| Item | Written | Configured on CallKaro | Tested (text chat) | Tested (voice) |
|---|---|---|---|---|
| System prompt (v6) | ✅ | ✅ v6 saved, not yet published | ✅ T-01 to T-07 | ⬜ |
| Voice / LLM / transcriber | ✅ | ✅ | n/a | ⬜ |
| Language switching | ✅ | ✅ | ✅ H1 (T-06, T-07) | ⬜ |
| Metadata handling (incl. empty values) | ✅ | ✅ | ✅ T-01b, T-02, T-07 | ⬜ |
| Post-call variables (Tier 1) | ✅ | ✅ 20 variables | ✅ T-02, T-06 (scoring leniency open) | ⬜ |
| `end_call` termination | ✅ | ✅ | ✅ T-02, T-06 | ⬜ |
| English test call (E1) | ✅ script | n/a | ✅ T-02 | ⬜ |
| Hindi test call (H1) | ✅ script | n/a | ✅ T-07, 1 open issue | ⬜ |
| Edge cases | ✅ scenarios | n/a | EC7 only (T-01b) | ⬜ |

Full evidence, verbatim transcripts and open issues: [`evaluation/test_results.md`](evaluation/test_results.md). Live dashboard values: section 0 of [`configuration/agent_configuration.md`](configuration/agent_configuration.md).

**Open issues at submission:** one remaining feminine verb form for the candidate in Hindi (ISSUE-06, reduced); post-call scores cluster at 5 (ISSUE-09, unresolved); voice, transcription and phone hang-up untested.

## Business problem

HireRight Tech's HR team can't phone every SDE applicant. Applicant records are incomplete: some have name, college, graduation year and city, others have gaps. HR needs every applicant screened, and needs results it can shortlist from **without listening to recordings**.

## Solution

An outbound voice agent that, in about five minutes:

1. Discloses that it is an AI and checks it is a good time.
2. Lets the candidate choose English or Hindi, and follows switches.
3. Confirms the details HR has, asks only for what is missing, and always asks the notice period.
4. Asks four scenario-based technical questions (OOP design, data structures, SQL, concurrency) with follow-ups that react to what the candidate actually said.
5. Closes without promising anything, and hands HR a structured assessment.

## Key features

- **Adaptive follow-ups.** Each answer is classified (strong, partial, incorrect, vague, not sure, don't know, unclear) and gets a matching follow-up that references the candidate's own words. Details in [`prompts/adaptive_questioning.md`](prompts/adaptive_questioning.md).
- **Interviewer, not tutor.** No "correct!", no hints, no answers; neutral, varied acknowledgements.
- **Safe metadata.** Empty, null or unrendered variables are never read aloud; corrections overwrite metadata in the extracted data.
- **Equal Hindi experience.** Hindi questions are natural spoken rewrites with English technical terms, not literal translations.
- **HR-ready data.** 39 post-call variables (20 core) that separate candidate facts (`cand_`), call status (`call_`), per-question evidence (`q_`) and AI judgement (`ai_`).
- **Fairness built in.** Scoring excludes accent, fluency, confidence and language; gender detection is off.

## Architecture and flow

See [`docs/architecture.md`](docs/architecture.md) for component and call-flow diagrams.

## Repository

```
prompts/            system_prompt.md (paste into CallKaro), adaptive_questioning.md
configuration/      agent_configuration.md, metadata_variables.md, extraction_schema.md
test-scenarios/     english_tests.md, hindi_tests.md, edge_cases.md
evaluation/         evaluation_framework.md, test_results.md
docs/               architecture.md, design_decisions.md, deployment_checklist.md
```

## Bilingual support

Opening in English, then an explicit English or Hindi choice. Hindi is spoken in Devanagari with technical terms in English. The prompt and the platform's Language Switching use the same rule, so they don't disagree. Transcription uses Sarvam (CallKaro's recommended provider for Hindi and Hinglish), with Soniox plus a technical keyword list as the tested fallback.

## Post-call data extraction

See [`configuration/extraction_schema.md`](configuration/extraction_schema.md). Scores use a 1–5 rubric; unasked questions are `not_asked` and never scored; the recommendation is advisory and rule-based on the average score, with a confidence level.

## Evaluation and testing

[`evaluation/evaluation_framework.md`](evaluation/evaluation_framework.md) defines the candidate rubric and the agent-quality rubric. Test scripts cover a strong candidate, partial and incorrect answers, Hinglish switching, a busy candidate, a wrong number, corrected and empty metadata, result-seeking and prompt injection. Real results, including failures and fixes, are logged in [`evaluation/test_results.md`](evaluation/test_results.md).

## Limitations and future improvements

- Callbacks are recorded for HR, not booked; CallKaro Auto Rescheduling could handle this in production.
- Question set is fixed per role; a larger bank with rotation would reduce answer sharing between candidates.
- Assessment comes from a single short call and an LLM judge; it is advisory and should be calibrated against HR decisions.
- Numeric silence and endpointing values are starting points, tuned on a small number of test calls.

No recordings, phone numbers, account emails or credentials are stored in this repository.
