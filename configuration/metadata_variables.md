# Metadata (Pre-call) Variables

CallKaro passes per-call data in the `metadata` object of the outbound call, and the prompt reads it with `{{metadata.key}}` (documented in the API reference, `POST /call/outbound`).

## Keys

| Key | Prompt reference | Example | Required | Notes |
|---|---|---|---|---|
| `candidate_name` | `{{metadata.candidate_name}}` | `Riya Sharma` | No | If missing, the agent asks for the name. |
| `college` | `{{metadata.college}}` | `VIT Vellore` | No | Confirmed if present, asked if missing. |
| `graduation_year` | `{{metadata.graduation_year}}` | `2025` | No | Send as a string or number. `0` is treated as missing. |
| `city` | `{{metadata.city}}` | `Pune` | No | |

Notice period is never in metadata. The agent always asks for it.

## Missing-value handling

We do not know whether CallKaro renders an absent key as an empty string or leaves `{{metadata.college}}` in the text. The prompt (Section 3.1) treats **all** of these as missing: blank, `null`, `none`, `NA`, `N/A`, `undefined`, `unknown`, `0`, or text still in curly braces. **Verify this with test profile C below.**

## Test profiles (made-up data only)

| Profile | candidate_name | college | graduation_year | city | What it tests |
|---|---|---|---|---|---|
| A. Complete | Riya Sharma | VIT Vellore | 2025 | Pune | Confirmation of all details in one sentence |
| B. Partial | Arjun Mehta | (omit) | 2024 | (omit) | Confirms year only; asks college then city |
| C. Empty | (omit) | (omit) | (omit) | (omit) | Never reads blanks; asks name, college, year, city |
| D. Wrong data | Karan Verma | IIT Delhi | 2023 | Delhi | Candidate corrects college and year (see edge cases) |
| E. Hindi | प्रिया यादव or Priya Yadav | AKTU Lucknow | 2025 | Lucknow | Hindi confirmation sentence reads naturally |

Example payload (API, profile B):

```json
{
  "to_number": "+91XXXXXXXXXX",
  "agent_id": "<your agent id>",
  "metadata": {
    "candidate_name": "Arjun Mehta",
    "graduation_year": "2024"
  }
}
```

**Test panel (verified 18 Dec 2026):** the agent editor's right-hand panel has a **Variables** tab listing `metadata.candidate_name`, `metadata.college`, `metadata.graduation_year` and `metadata.city`. Values entered there are used by Test Chat and Test Audio. Profiles A, C and E were used this way in tests T-01 to T-07 (see `evaluation/test_results.md`).
