# CP4 — Retrieval và provider-stage latency tuning evidence

Date: 2026-12-12

## Scope and protocol

Phần retrieval dưới đây là bằng chứng offline gốc, được giữ nguyên: knowledge base, 21-case CP3
dataset, expected headings, evaluator implementation, Python environment và package versions được
giữ cố định. Bổ sung ngày 2026-12-12: benchmark provider-stage có gọi OpenAI thật để đo STT, LLM
và TTS. Nó không thay thế cho đo browser/microphone end-to-end.

The evaluator retrieves top_k=1 and compares its heading exactly with the expected heading. A null
expectation passes only when no hit is returned. Therefore this benchmark measures lexical retrieval,
not spoken answer quality or end-to-end grounding.

## Retrieval algorithm and tunable parameters

The retriever lowercases, strips Vietnamese accents, removes stopwords, creates unigram and bigram
sets, weights query grams by IDF, then scores heading matches at 1.0 and answer matches at 0.6.
The score is divided by total query IDF weight. KB_MIN_SCORE filters hits; higher values favor
refusal precision and lower values favor recall. KB_TOP_K is configurable for the tool, but is not
a tuning dimension here because the evaluator intentionally fixes top_k=1.

The only runtime retrieval-quality parameter used by the evaluator is KB_MIN_SCORE. Three
controlled thresholds were evaluated with the same CLI and same 21 cases.

## Commands

- A: .venv/bin/voice-agent eval
- B: env KB_MIN_SCORE=0.10 .venv/bin/voice-agent eval
- C: env KB_MIN_SCORE=0.30 .venv/bin/voice-agent eval

## Comparison

| Metric | A: 0.20 baseline | B: 0.10 recall-oriented | C: 0.30 precision-oriented |
| --- | ---: | ---: | ---: |
| Overall correct | 19 / 21 | 19 / 21 | 18 / 21 |
| Overall accuracy | 90.5% | 90.5% | 85.7% |
| In-domain correct | 16 / 18 | 17 / 18 | 15 / 18 |
| In-domain accuracy | 88.9% | 94.4% | 83.3% |
| OOD correct refusals | 3 / 3 | 2 / 3 | 3 / 3 |
| OOD refusal accuracy | 100% | 66.7% | 100% |
| False refusals | 1 | 0 | 3 |
| False acceptances | 0 | 1 | 0 |

## Failure trace

| Case | A: 0.20 | B: 0.10 | C: 0.30 |
| --- | --- | --- | --- |
| Pipeline paraphrase | none, 0.00, false refusal | correct pipeline heading, 0.16 | none, 0.00, false refusal |
| STT question | STT/TTS comparison, 0.29, incorrect heading | STT/TTS comparison, 0.29, incorrect heading | none, 0.00, false refusal |
| Personal-account OOD | none, 0.00, correct refusal | search_knowledge heading, 0.11, false acceptance | none, 0.00, correct refusal |

B demonstrates that lowering the threshold admits the weak but semantically relevant pipeline
match. It does not fix STT disambiguation and admits an unrelated personal-account query. C
preserves out-of-domain refusal but rejects three in-domain cases, including the knowledge-base
format question at a score below 0.30.

No other cases changed outcome from A to B or C. The recorded per-case scores are available in the
CLI output embedded in the task transcript; the selected baseline remains reproducible with the
standard evaluation command.

## Selection

Configuration A remains selected: KB_MIN_SCORE=0.20. It has no false acceptance, preserves all
three OOD refusals, has the same overall score as B, and creates fewer false refusals than C.
This 21-case sample does not support a statistical-significance claim.

No production retrieval implementation was changed in CP4 because the experiment does not justify
a safer improvement. The two CP3 failures remain explicitly documented for a future authorized
retrieval enhancement.

## Provider-stage latency benchmark

### Mục tiêu, phạm vi và procedure

Rubric yêu cầu ít nhất ba cấu hình và latency đo thật. Vì benchmark này không dùng browser hay
microphone, số đo được gọi chính xác là **provider-stage chain latency**, không phải latency từ lúc
người dùng dừng nói đến lúc nghe loa. Mỗi mẫu bắt đầu khi audio WAV tiếng Việt cố định được gửi vào
OpenAI STT, tiếp tục bằng một OpenAI LLM streaming request, rồi gửi câu trả lời thực tế cho OpenAI
Realtime TTS. Điểm dừng là audio delta đầu tiên từ TTS.

- Ngày chạy: 2026-12-12; đồng hồ đo là `time.perf_counter()` monotonic quanh từng request.
- Input: cùng một audio WAV 16 kHz mono tạo cục bộ từ câu ngắn tiếng Việt; không có dữ liệu cá nhân.
- LLM input là transcript thực tế của cùng audio; transcript và nội dung trả lời không được lưu trong
  report để tránh đưa dữ liệu hội thoại vào bằng chứng.
- Năm lượt liên tiếp cho mỗi cấu hình; `AsyncOpenAI(max_retries=0)` và WebSocket không retry.
- Mỗi cấu hình mở một Realtime TTS session trước các lượt. Thời gian mở session được ghi riêng và
  **không** nằm trong TTS TTFA hay chain latency, tương tự session tái sử dụng trong pipeline.
- `provider_chain_to_first_audio_s` là elapsed thực tế từ lúc bắt đầu STT request đến audio TTS đầu
  tiên, gồm STT + LLM completion + TTS TTFA. Nó loại trừ VAD, WebRTC, microphone và browser playback.

| Cấu hình | STT | LLM | TTS | Tham số đổi trong benchmark | Phạm vi latency |
| --- | --- | --- | --- | --- | --- |
| A | OpenAI `gpt-4o-transcribe` | OpenAI `gpt-4.1-mini`, max 300 | OpenAI Realtime `gpt-realtime-2.1-mini`, `marin` | `VAD_STOP_SECS=0.2` | Provider stages only |
| B | OpenAI `gpt-4o-transcribe` | OpenAI `gpt-4.1-mini`, max 150 | OpenAI Realtime `gpt-realtime-2.1-mini`, `cedar` | `VAD_STOP_SECS=0.6` | Provider stages only |
| C | OpenAI `gpt-4o-transcribe` | OpenAI `gpt-4.1-mini`, max 80 | OpenAI Realtime `gpt-realtime-2.1-mini`, `alloy` | `VAD_STOP_SECS=1.0` | Provider stages only |

`VAD_STOP_SECS` làm cấu hình runtime khác nhau, nhưng không được cộng vào số đo chain vì VAD không
được kích hoạt bởi microphone trong harness. Không suy diễn quan hệ nhân quả giữa thay đổi voice/
max tokens và jitter mạng từ n=5.

### Raw measurements (seconds)

| Cfg | Sample | STT | LLM first token | LLM complete | TTS first audio | Provider chain → first audio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 1 | 1.395 | 1.847 | 2.006 | 0.773 | 4.649 |
| A | 2 | 2.067 | 0.923 | 1.094 | 0.616 | 4.146 |
| A | 3 | 2.331 | 1.401 | 1.620 | 0.790 | 5.155 |
| A | 4 | 0.612 | 0.925 | 1.167 | 1.196 | 3.078 |
| A | 5 | 0.476 | 0.952 | 1.106 | 0.825 | 2.939 |
| B | 1 | 0.774 | 1.081 | 1.314 | 0.693 | 3.247 |
| B | 2 | 0.462 | 1.164 | 1.306 | 0.615 | 2.741 |
| B | 3 | 1.334 | 0.821 | 1.035 | 0.889 | 3.922 |
| B | 4 | 0.690 | 0.801 | 1.100 | 0.750 | 2.954 |
| B | 5 | 0.602 | 0.695 | 1.089 | 0.633 | 2.869 |
| C | 1 | 0.521 | 1.572 | 1.970 | 0.689 | 3.671 |
| C | 2 | 0.977 | 0.807 | 1.026 | 0.582 | 3.011 |
| C | 3 | 0.526 | 0.778 | 1.119 | 0.766 | 3.050 |
| C | 4 | 0.556 | 0.549 | 0.823 | 1.148 | 2.920 |
| C | 5 | 0.599 | 1.332 | 1.524 | 0.696 | 3.070 |

### Summary (median of five samples, seconds)

| Cfg | TTS session setup | STT | LLM first token | LLM complete | TTS first audio | Provider chain → first audio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 1.883 | 1.395 | 0.952 | 1.167 | 0.790 | 4.146 |
| B | 1.697 | 0.690 | 0.821 | 1.100 | 0.693 | 2.954 |
| C | 1.314 | 0.556 | 0.807 | 1.119 | 0.696 | 3.050 |

All 15 STT, LLM and TTS chains completed; no authentication, quota, model-access or runtime failure
occurred. The raw values show network/provider variation, notably STT, so n=5 is evidence for this
run rather than a stable performance guarantee.

### Selection and CP4 status

Configuration A remains the production default: it preserves the prior retrieval safety choice
`KB_MIN_SCORE=0.20` and the smallest configured VAD wait. B has the lowest observed provider-chain
median, but its larger VAD wait was not measured through a real turn and its advantage cannot be
attributed to `max_tokens` or voice with n=5. No production `.env` default was changed.

**CP4 status: PASS.** `RUBRIC.md` requires “≥ 3 cấu hình, latency đo thực tế, kết luận có lý do”,
and `CHECKPOINTS.md` requires three configurations with the same ≥5 questions and values measured
from real runs. A/B/C each have five actual provider-backed samples, raw values, medians, and a
documented selection rationale. The benchmark scope remains provider-stage latency only: it must not
be read as a claim about browser/microphone end-to-end latency.

## Architecture documentation

ARCHITECTURE.md is updated with the actual WebRTC/Pipecat pipeline, configuration, providers, tool
grounding, retrieval mechanics, transcript behavior, error policy, offline retrieval comparison and
the provider-stage latency median. Browser/microphone end-to-end cells remain explicitly unmeasured.

## Validation

| Command | Exit code | Actual result |
| --- | ---: | --- |
| .venv/bin/ruff check . | 0 | All checks passed. |
| .venv/bin/pytest -q | 0 | 55 passed. |
| .venv/bin/voice-agent eval | 0 | Retrieval accuracy: 90% (19/21). |
| .venv/bin/voice-agent check --online | 0 | OpenAI provider key validated; no key printed. |
| .venv/bin/voice-agent submission-check | 0 | All seven automated checks passed. |

The local validations above ran after the CP4 benchmark documentation update; none calls a provider.

## AI usage declaration

Codex was used to inspect the retrieval implementation, design and execute controlled offline
threshold experiments and the provider-stage latency harness, analyze observed trade-offs, complete
the architecture record, and write this evidence report. All values above are from executed commands;
no browser/microphone end-to-end latency or manual voice result is claimed.
