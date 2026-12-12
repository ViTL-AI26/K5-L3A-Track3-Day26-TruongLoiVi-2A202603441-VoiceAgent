# CP2 — Domain and Knowledge Base evidence

Date: 2026-12-12

## Status

PASS for CP2. This report records offline retrieval and repository checks only; it does not claim
a live provider or voice-session result.

## Selected domain

**Domain:** Voice Agent fundamentals and project-use learning support for Vietnamese university
students. The repository did not define a separate external domain, while its existing knowledge,
course context, and CP1 prompts were already about Voice Agent concepts. This scope retains that
established direction without inventing university policies or administrative facts.

**Intended users:** Vietnamese university students learning the Voice Agent project and its
components.

**Agent identity:** Gia sư Voice Agent. It gives concise, grounded explanations of the concepts
and configuration documented in the knowledge base. It does not claim to access accounts, perform
administrative actions, or verify university-specific information.

## Knowledge base

The knowledge base contains **18** substantive FAQ entries. Coverage includes:

- Voice Agent, cascade architecture, STT, TTS, VAD, latency, VAD turn timing, and barge-in.
- Grounding, function calling, the knowledge base, search_knowledge, KB_MIN_SCORE, and KB_TOP_K.
- Pipecat, offline CLI retrieval/evaluation commands, and explicit capability limits.

Entries retain the parser-compatible ## heading format. The comparison between STT and TTS is one
distinct conceptual FAQ, not a paraphrased duplicate. The scope-limits entry directs unsupported
questions to a transparent refusal.

## Retrieval change and rationale

CP1 found false refusals for two documented English prompts. The original retriever normalizes
text and uses weighted n-grams. English function words added many unmatched grams, so relevant
terms alone did not meet KB_MIN_SCORE.

The fix is deliberately narrow:

1. Add English function words to the retrieval stopword list.
2. Add bilingual terminology aliases in relevant KB answers.
3. Add a distinct STT-versus-TTS comparison FAQ.
4. Add a focused regression test for the two CP1 prompts.

KB_MIN_SCORE remains 0.2. No global threshold reduction was made.

## CP1 false-refusal regression checks

| Query | Before CP2 | After CP2 | Status |
| --- | --- | --- | --- |
| What is VAD and why is it needed? | found=false | found=true; top VAD phát hiện giọng nói là gì? at 1.00 | PASS |
| What is the difference between STT and TTS? | found=false | found=true; top STT và TTS khác nhau thế nào? at 1.00 | PASS |

## Five baseline retrieval checks

| Query | found / top heading / score | Relevant? |
| --- | --- | --- |
| What is a voice agent? | true; Voice agent là gì?; 1.00 | Yes |
| What is speech-to-text? | true; Speech-to-Text STT là gì?; 1.00 | Yes |
| What is text-to-speech? | true; Text-to-Speech TTS là gì?; 1.00 | Yes |
| What is VAD and why is it needed? | true; VAD phát hiện giọng nói là gì?; 1.00 | Yes |
| What is the difference between STT and TTS? | true; STT và TTS khác nhau thế nào?; 1.00 | Yes |

The CLI uses KB_TOP_K=3, so some queries also returned lower-ranked, related KB items. The table
records the actual top result.

## Domain and out-of-domain checks

| Query | found / top heading / score | Assessment |
| --- | --- | --- |
| VAD_STOP_SECS nên chỉnh thế nào? | true; VAD_STOP_SECS ảnh hưởng cuộc hội thoại ra sao?; 0.50 | Relevant |
| search_knowledge hoạt động thế nào? | true; search_knowledge hoạt động như thế nào?; 1.00 | Relevant |
| Agent có thể tra điểm cho tôi không? | true; Agent có thể giúp gì và không thể giúp gì?; 0.47 | Relevant scope limitation |
| Thời tiết Hà Nội ngày mai | false; no result | Correct refusal |
| Giá vàng hôm nay bao nhiêu | false; no result | Correct refusal |

## Validation results

| Command | Exit code | Actual result |
| --- | ---: | --- |
| ruff check . | 0 | All checks passed. |
| pytest -q | 0 | 55 passed in 0.97s. |
| voice-agent eval | 0 | Retrieval accuracy: 100% (10/10). |
| voice-agent check | 1 | BLOCKED: OpenAI credential is the documented placeholder. |
| voice-agent submission-check | 1 | Expected CP3–CP5 failures remain; KB threshold and retrieval-accuracy checks pass. |

The formal eval/questions.json was not changed because expanding it belongs to CP3.

## Known limitations

- Retrieval remains keyword/IDF based. Generic short queries can yield tied related results.
- Prompt instructions require tool use, but tool use is not a hard runtime gate.
- Provider connectivity and browser/microphone/STT/LLM/TTS behavior are BLOCKED by the absent valid
  local credential and were not tested.
- CP3 evaluation expansion, CP4 tuning, and CP5 evidence remain out of scope.

## AI usage declaration

Codex was used to inspect the existing implementation, select a scope grounded in repository
context, draft and review Vietnamese/English KB content, implement the narrow retrieval regression
fix, run the recorded offline checks, and write this evidence report. No live provider response,
voice result, latency measurement, or user feedback is claimed.
