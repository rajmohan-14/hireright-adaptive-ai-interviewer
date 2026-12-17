# Architecture

Everything runs on **CallKaro AI**. This repository holds the configuration and prompts that are pasted into the CallKaro dashboard, plus tests and design notes. There is no separate backend.

## Components

```mermaid
flowchart LR
    HR[HR applicant record<br/>name, college, year, city] -->|metadata| CK
    subgraph CK[CallKaro agent: HireRight Anvi SDE Screener]
        OPEN[Custom opening message<br/>AI disclosure] --> LLM
        STT[Transcriber<br/>Sarvam, Hindi + Hinglish] --> LLM[LLM callkaro/arjuna-2.5<br/>system prompt]
        LLM --> TTS[Voice<br/>ElevenLabs, female, bilingual]
        LANG[Language switching<br/>English + Hindi] -.-> STT
        LANG -.-> TTS
    end
    CK <-->|phone call| C[Candidate]
    CK -->|transcript| PC[Post-call analysis<br/>callkaro/krishna-2.5]
    PC --> VARS[Post-call variables<br/>cand_ / call_ / q_ / ai_]
    VARS --> HRV[HR shortlist view<br/>call history / export]
```

## Call flow

```mermaid
flowchart TD
    A[Opening: AI disclosure + good time?] -->|wrong number| W[Apologise, end]
    A -->|busy| B{Ask once: now or end?}
    B -->|no| BE[Note for HR, end]
    B -->|yes| ID
    A -->|not interested| N[Respect, end]
    A -->|yes| ID[Confirm identity / ask name]
    ID -->|not the applicant| W
    ID --> L[English or Hindi?]
    L --> V[Confirm present details in one sentence]
    V --> M[Ask missing details one by one]
    M --> NP[Notice period]
    NP --> T[Q1 OOP, Q2 DSA, Q3 SQL, Q4 Concurrency<br/>Q5 Debugging only as replacement]
    T --> F{Classify answer}
    F -->|strong| FD[Deeper follow-up]
    F -->|partial| FC[Clarifying follow-up]
    F -->|incorrect| FR[Ask for reasoning]
    F -->|vague| FE[Ask for example]
    F -->|don't know| NX[That's okay, next]
    FD & FC & FR & FE --> NX
    NX --> T
    T -->|done| C[Close: HR will review, no promises, end]
```

## Where each requirement lives

| Requirement | Implemented in |
|---|---|
| AI disclosure | Custom opening message (deterministic) + prompt 1.1 |
| Hindi / English / Hinglish | Prompt Section 4 + Language Switching settings + Sarvam STT |
| Never read empty metadata | Prompt 3.1 (covers blank, null, unrendered braces) |
| Ask only missing details + notice period | Prompt Step 4 |
| 3–5 questions with follow-ups | Prompt Section 6 (4 questions, 1 substitute) |
| No promises | Prompt Step 7 + guardrail 9.1 |
| Busy / wrong number / not interested | Prompt Section 7 paths B, W, N |
| Silence | Prompt Path S + platform silence settings (same rule in both) |
| HR-ready data | Post-call variables, `configuration/extraction_schema.md` |
