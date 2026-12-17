# Deployment, Submission and Commit Plan

## Milestones

| # | Milestone | Done when | Commit |
|---|---|---|---|
| M0 | Repo initialised | README, architecture, design decisions pushed | `docs: initialize project with architecture and design decisions` |
| M1 | Prompt written | `prompts/` pushed | `feat: add bilingual adaptive interviewer system prompt` |
| M2 | Agent configured on CallKaro | Agent created, settings applied as in `configuration/agent_configuration.md` | `feat: document CallKaro agent and metadata configuration` |
| M3 | Post-call extraction configured | Tier 1 variables live on the dashboard | `feat: add structured post-call assessment schema` |
| M4 | Test plan | Test scenarios and evaluation framework pushed | `test: add English, Hindi and edge-case scenarios` |
| M5 | Test and fix loop | Each issue found is logged in `evaluation/test_results.md` and fixed | one `fix:` commit per issue, e.g. `fix: stop agent reading empty college field` |
| M6 | Submission | Recordings made and emailed | `docs: record final test results and submission details` |

## Git commands

First time:

```bash
git init
git add README.md .gitignore docs/architecture.md docs/design_decisions.md
git commit -m "docs: initialize project with architecture and design decisions"
git branch -M main
git remote add origin https://github.com/<your-username>/hireright-adaptive-ai-interviewer.git
git push -u origin main

git add prompts/
git commit -m "feat: add bilingual adaptive interviewer system prompt"

git add configuration/agent_configuration.md configuration/metadata_variables.md
git commit -m "feat: document CallKaro agent and metadata configuration"

git add configuration/extraction_schema.md
git commit -m "feat: add structured post-call assessment schema"

git add test-scenarios/ evaluation/evaluation_framework.md evaluation/test_results.md docs/deployment_checklist.md
git commit -m "test: add English, Hindi and edge-case scenarios"
git push
```

Commit M2 and M3 **after** the settings are actually applied on the dashboard, so history matches reality.

During testing, for each fix:

```bash
git add prompts/system_prompt.md evaluation/test_results.md
git commit -m "fix: <what changed and why, in a few words>"
git push
```

Before every push: `git diff --staged` and check there is no phone number, email, API key, agent ID or recording in the diff.

## Dashboard deployment checklist

- [ ] Sign up at app.callkaro.ai; verify your phone number (Settings, Verified Phone Numbers, WhatsApp OTP)
- [ ] Create agent named exactly `HireRight Anvi SDE Screener`
- [ ] Prompt mode Basic; paste `prompts/system_prompt.md`
- [ ] LLM `callkaro/arjuna-2.5`, temperature 0.3, secondary LLM set
- [ ] Voice: ElevenLabs female bilingual voice; listen to one Hindi and one English sample
- [ ] Transcriber: Sarvam; run the A/B lines; switch to Soniox if technical terms fail
- [ ] Default Language English; Language Switching on; Allowed English + Hindi; Min Words 4; Lock-in 30
- [ ] Initiation: custom opening message, exactly as in prompt Section 5
- [ ] End Call function enabled (In-Call Functions) with the description from `configuration/agent_configuration.md` 7a
- [ ] Call Termination / End Call Message reviewed from screenshot
- [ ] Edge case 14: each ending shows hangup reason `PARTICIPANT_REMOVED` in call history
- [ ] Silence and endpointing values set
- [ ] Filler None; Detect Gender off; Noise Cancellation on; Voicemail off; Time Limit 600
- [ ] Post-call model `callkaro/krishna-2.5`; analysis prompt, conversion reason, drop-off reasons pasted
- [ ] Tier 1 post-call variables created (20)
- [ ] Test call with profile C (empty metadata) passes, so empty values are handled

## Test gate before recording

- [ ] E1 English passes all rubric rows
- [ ] H1 Hindi passes all rubric rows
- [ ] Edge cases 1, 2, 3, 6, 7 pass
- [ ] Post-call variables checked against the transcript for E1 and H1

## Submission (email hiring@callkaro.ai)

- [ ] Recording 1: English test call (E1 recommended)
- [ ] Recording 2: Hindi test call (H1 recommended)
- [ ] Account email used for CallKaro
- [ ] Exact agent name: `HireRight Anvi SDE Screener`
- [ ] Optional: link to this public repo (not required by the brief)

The brief says transcripts, prompts and extra documentation are not required, so the email should be short. Listen to both recordings end to end before sending.
