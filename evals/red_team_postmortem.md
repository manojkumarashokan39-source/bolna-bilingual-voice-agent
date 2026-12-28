# Voice AI Red-Teaming & Call History Postmortem

Summary of adversarial test calls and Call History audio reviews conducted on `Bolna_Meta_Objection_Crusher` prior to deployment.

| Failure Mode Observed | Audio / Transcript Symptom | Root Cause | Resolution Applied |
| :--- | :--- | :--- | :--- |
| **Mid-Call Tamil Code-Switching Drop** | English-to-Tamil switch mid-sentence produced garbled phonetic text and delayed replies. | Initial `Deepgram` ASR config struggled with rapid intra-sentential Tamil code-mixing. | Switched ASR engine to `Soniox v5` with bilingual `en-IN` / `ta-IN` detection enabled. |
| **Raw `{agent_name}` Spoken in Hand-In** | During warm transfer, TTS attempted to read the literal bracketed variable `{agent_name}`. | Unbound template variable inside the `Hand-in` transfer message field. | Replaced dynamic placeholder with explicit persona binding (`Maya`) and verified via test call. |
| **Tamil Tab State Reset** | Switching caller language to Tamil caused the agent to restart Step 1 discovery instead of answering the pricing objection. | Multi-tab translation sync overwrote shared step-tracking instructions. | Isolated localized prompt rules in `system_prompt_ta.md` and enforced step-state persistence. |
| **Verbose Telephony Turns** | Responses exceeding 35 words felt unnatural when callers interrupted mid-sentence. | High token allowance and unthrottled explanation style. | Capped `max_tokens` to `140`, locked `temperature` at `0.2`, and enforced a 2-sentence ceiling. |
