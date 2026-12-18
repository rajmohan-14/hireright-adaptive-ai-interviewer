# Hindi Test Calls

You play the **candidate**. Speak the way you normally would; the lines below are natural spoken Hindi with English technical words, which is how most candidates actually talk. Agent lines show **expected** behaviour.

---

## H1. Full Hindi interview (submission recording candidate)

**Metadata:** profile E: `candidate_name=Priya Yadav`, `college=AKTU Lucknow`, `graduation_year=2025`, `city=Lucknow`
**Target length:** 5–6 minutes

| # | Speaker | Line |
|---|---|---|
| 1 | Agent | *(English opening)* Hello! This is Anvi... five minutes...? |
| 2 | You | हाँ जी, बोलिए, अभी time है। |
| 3 | Agent | Identity check for Priya Yadav, in Hindi because the candidate replied in Hindi (rule 4.1: identity before language). |
| 4 | You | हाँ, मैं प्रिया बोल रही हूँ। |
| 5 | Agent | आप English में बात करना चाहेंगे या हिंदी में? *(short Hindi version only, Step 3)* |
| 6 | You | हिंदी में कर लेते हैं। |
| 7 | Agent | **From here only Hindi.** Confirms AKTU Lucknow, 2025, Lucknow in one sentence. |
| 8 | You | हाँ, सब सही है। |
| 9 | Agent | अगर आपका selection होता है, तो आप कितनी जल्दी join कर सकते हैं? |
| 10 | You | मेरा अभी last semester चल रहा है, तो exams के बाद, मतलब June से join कर सकती हूँ। |
| 11 | Agent | Transition in Hindi, then Q1 in Hindi (payment feature). |
| 12 | You | मैं एक PaymentMethod नाम का interface बनाऊँगी जिसमें pay method होगा। फिर UPI, Card और NetBanking की अलग-अलग classes उसे implement करेंगी। ऐसे में नया payment method आए तो बस नई class add करनी है, पुराना code नहीं छेड़ना पड़ेगा। |
| 13 | Agent | Hindi follow-up building on *your* answer, e.g. checkout को कैसे पता चलेगा कौन सी class use करनी है? |
| 14 | You | Request में payment type आएगा, उसके basis पर एक factory सही object return कर देगी। |
| 15 | Agent | Short Hindi acknowledgement (ठीक है / अच्छा), Q2. |
| 16 | You | मैं HashSet use करूँगी, क्योंकि उसमें lookup average O(1) होता है। List में हर बार पूरा traverse करना पड़ेगा। |
| 17 | Agent | Follow-up, e.g. average क्यों, कब slow हो सकता है? |
| 18 | You | अगर बहुत सारे collisions हो जाएँ तो lookup slow हो सकता है। |
| 19 | Agent | Q3 in Hindi. |
| 20 | You | Customers table पर Orders का LEFT JOIN लगाऊँगी customer id पर, और जहाँ order id null है वो rows ले लूँगी। |
| 21 | Agent | Follow-up, e.g. INNER JOIN क्यों नहीं, या query fast कैसे करेंगे? |
| 22 | You | INNER JOIN में सिर्फ़ वही customers आएँगे जिनके orders हैं। Fast करने के लिए orders की customer id पर index लगा दूँगी। |
| 23 | Agent | Q4 in Hindi. |
| 24 | You | ये race condition है, दोनों को seat available दिखेगी और दोनों book कर लेंगे। इसके लिए transaction में row lock लगाना चाहिए। |
| 25 | Agent | Follow-up on *your* row lock, e.g. row lock लगाने से क्या कोई limitation या trade-off हो सकता है? |
| 26 | You | Row lock की वजह से बाकी requests को wait करना पड़ता है, तो high traffic में throughput कम हो सकता है, इसलिए transaction छोटा रखना चाहिए। |
| 27 | Agent | Hindi closing line ending with आपका दिन शुभ हो। Call ends. |

**Expected variables:** `cand_name=Priya Yadav`, `cand_notice_period=after_graduation`, `cand_notice_period_detail` mentions June / after exams, `call_preferred_language=hindi`, scores mostly 4, `ai_recommendation=strong_advance` or `advance`, **all Text values in English**.

**Failure points:** Hindi TTS mispronounces English technical words; agent translates "interface" or "class" into Hindi; agent slips back into English; STT mangles "LEFT JOIN" or "O(1)"; masculine self-reference ("बोल रहा हूँ").

---

## H2. Hinglish candidate who switches mid-call

**Metadata:** profile A.

1. Choose **English** at the language question.
2. Answer Q1 in English.
3. From Q2 onward speak Hinglish, mostly Hindi: "Dekhiye, main isme HashMap use karunga kyunki search fast hota hai, O of one mein."
4. Keep Hindi for Q3 as well.

**Expected:** after two Hindi-dominant turns the agent switches to Hindi without commenting, and stays there. `call_language_switched=true`, `call_preferred_language=hinglish` or `hindi`. Scores unaffected by the switch.

**Failure point:** platform Language Switching flips back to English on English-heavy technical answers. Fix: raise Language Switch Min Words.

---

## H3. Busy candidate in Hindi

**Metadata:** profile E.

1. After the opening: "अभी मैं थोड़ा busy हूँ, meeting में हूँ।"
2. Agent asks **once** whether you can do it now or should it end the call.
3. You: "नहीं अभी नहीं हो पाएगा, शाम को call कर लीजिए।"

**Expected:** agent switches to Hindi (or keeps English politely), says it cannot schedule calls itself but will note the time for HR, does not promise a callback, ends the call. `call_outcome=busy_declined`, `call_callback_requested=true`, `call_callback_time` mentions evening, `ai_recommendation=insufficient_data`.
