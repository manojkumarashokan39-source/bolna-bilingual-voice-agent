# Bilingual Outbound Voice AI Agent (`Bolna_Meta_Objection_Crusher`)

Low-latency conversational voice AI agent built on **Bolna AI Agent Studio** for outbound B2B sales, D2C objection handling, COD confirmation, and demo scheduling across **English and Tamil**.

- **Live 60s Call Recording (English + Tamil Barge-In Demo):** [Watch Demo Video](https://drive.google.com/file/d/10fsO9s6VBFXkYr4M_JcxaL_qQlUdU3Y-/view?usp=drive_link)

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
- `prompts/system_prompt_en.md` - English outbound sales, objection-handling, and hand-in system prompt
- `prompts/system_prompt_ta.md` - Tamil code-switching localized prompt and conversational guardrails
- `config/agent_pipeline.json` - Sanitized ASR, TTS, LLM temperature, and barge-in configuration
- `evals/red_team_postmortem.md` - Live Call History edge cases, root causes, and production fixes

## Key Engineering Features
- **Dynamic Bilingual Switching:** Seamless mid-call transitions between English and Tamil without dropping context
- **Barge-In & Interruption Handling:** Configured with `incremental_delay: 200ms`, `number_of_words_for_interruption: 1`, and `hangup_after_silence: 8s`
- **Anti-Hallucination & Guardrails:** Enforces strict step-by-step discovery before quoting pricing, preventing off-script discounts or fabricated policy claims

## Deployment & Verification
1. Clone the repository and review the system prompts in `/prompts/`.
2. Import `config/agent_pipeline.json` into your Bolna AI Agent Studio workspace.
3. Run the evaluation scenarios documented in `evals/red_team_postmortem.md` before placing live outbound calls.

*Built by Manoj Kumar Ashokan*
