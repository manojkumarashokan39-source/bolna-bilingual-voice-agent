# Bilingual Outbound Voice AI Agent (`Bolna_Meta_Objection_Crusher`)

Low-latency conversational voice AI agent built on **Bolna AI Agent Studio** for outbound B2B sales, D2C objection handling, COD confirmation, and demo scheduling across **English and Tamil**.

- **Live 60s Call Recording (English + Tamil Barge-In Demo):** [[Watch Demo Video]([url]((https://drive.google.com/file/d/1xxNu5s4CzU5WzrT2ubR4nrmLhlmo2Uuh/view?usp=drive_link))]

## Voice & LLM Pipeline Architecture

```text
Caller Audio (EN / TA)
       │
       ▼
[ Soniox v5 ASR ] ──► Mid-Call Code-Switching & Barge-In Detection
       │
       ▼
[ LLM Guardrail Layer (Temp: 0.2) ] ──► Step-by-Step Objection & Hand-In State Control
       │
       ▼
[ ElevenLabs Flash v2.5 TTS ] ──► Low-Latency Natural Voice Synthesis ("Monika Sogam")
```

- **ASR:** `Soniox v5` (configured for real-time English-Tamil code-switching and mid-sentence interruption recovery)
- **TTS:** `ElevenLabs Flash v2.5` (`Monika Sogam` voice profile for natural Indian cadence)
- **Prompt Guardrails:** Temperature locked at `0.2` to prevent hallucinated pricing claims while keeping responses concise for telephony latency

## Repository Structure
- `prompts/system_prompt_en.md` — English outbound sales, objection-handling, and hand-in system prompt
- `prompts/system_prompt_ta.md` — Tamil code-switching localized prompt and conversational guardrails
- `config/agent_pipeline.json` — Sanitized ASR, TTS, LLM temperature, and barge-in configuration
- `evals/red_team_postmortem.md` — Live Call History edge cases, root causes, and production fixes

## Conversation Flow & Objection Pathways
1. **Discovery & Hook:** Identifies B2B/D2C cart-abandonment pain point in under 12 seconds.
2. **Objection Handling:** Counters pricing/ROI skepticism with concrete benchmarks (GoKwik 18-lakh cart recovery proof and 4 cents/min unit economics).
3. **Conversion & Hand-In:** Locks a 4:00 PM calendar slot and executes a deterministic warm transfer state.

## Production Red-Teaming & Call History Fixes
During live test calls in Bolna Call History, the following edge cases were identified and resolved:
1. **Mid-Call Tamil Code-Switching Failure:** Initial `Deepgram` ASR struggled when callers switched mid-sentence from English to Tamil; migrating to `Soniox v5` restored accurate bilingual transcription.
2. **Hand-In Template Rendering Artifact:** Caught an unpopulated `{agent_name}` variable breaking the call-transfer line during `Hand-in` execution and replaced it with a deterministic persona string.
3. **Multi-Tab Translation State Reset:** Diagnosed a sync overwrite where switching to the Tamil tab reset conversation state back to Step 1 discovery instead of firing the objection counter; isolated prompt state rules per language flow.
