# CP3 — Evaluation dataset and benchmark evidence

Date: 2026-12-12

## Status

PASS. This checkpoint evaluates offline top-1 retrieval only. It does not claim live STT, LLM,
TTS, browser, microphone, or provider behavior.

## Evaluator contract

The formal dataset is a JSON list of objects with question and expect fields. For an in-domain
case, expect is exactly one existing knowledge-base heading. For an out-of-domain case, expect is
null.

The evaluator calls KnowledgeBase.search with top_k=1 and the configured KB_MIN_SCORE. A case
passes only when the top heading equals expect; an out-of-domain case passes only when no hit is
returned. Accuracy is passed cases divided by all cases. The evaluator does not judge the wording
of an LLM response, whether an LLM called the tool, or whether a retrieved policy-limit entry would
produce an appropriate spoken refusal.

Official CP3 requirements found in the repository are at least 15 cases, at least 3 out-of-domain
cases represented by null, and retrieval accuracy of at least 80 percent. This dataset has 21
cases and 3 out-of-domain cases.

## Dataset coverage matrix

| ID | Question | Lang. | Category | Expected | Rationale |
| --- | --- | --- | --- | --- | --- |
| C01 | Voice agent có thể làm gì trong một cuộc trò chuyện? | vi | Fundamentals | Voice agent là gì? | Asks the core concept without copying its heading. |
| C02 | Âm thanh được xử lý theo thứ tự nào trong pipeline cascade? | vi | Architecture | Pipeline cascade STT LLM TTS hoạt động như thế nào? | Tests the cascade sequence. |
| C03 | STT biến lời nói của người dùng thành dạng gì? | vi | STT | Speech-to-Text STT là gì? | Tests STT's input/output role. |
| C04 | Text to speech tạo ra đầu ra gì? | en/vi | TTS | Text-to-Speech TTS là gì? | Tests TTS with an English term. |
| C05 | What is the difference between STT and TTS? | en | STT/TTS comparison | STT và TTS khác nhau thế nào? | Uses the documented English comparison. |
| C06 | What is VAD and why is it needed? | en | VAD | VAD phát hiện giọng nói là gì? | Uses the documented English VAD prompt. |
| C07 | Bot hay cắt lời khi em ngập ngừng, nên xem VAD_STOP_SECS thế nào? | vi | Turn-taking | VAD_STOP_SECS ảnh hưởng cuộc hội thoại ra sao? | Connects interruption behavior to the relevant setting. |
| C08 | Latency của voice agent được tính từ những phần nào? | en/vi | Latency | Độ trễ latency trong voice agent là gì? | Tests latency components. |
| C09 | Có cách nào giảm độ trễ mà không làm bot cắt lời quá nhiều không? | vi | Latency tuning | Làm sao để giảm độ trễ? | Tests the documented trade-off. |
| C10 | Barge-in có phải là cho người dùng ngắt lời bot không? | en/vi | Interruption | Barge-in hay ngắt lời là gì? | Tests interruption terminology. |
| C11 | Function calling giúp LLM bám vào tài liệu bằng cách nào? | en/vi | Grounding | Function calling giúp gì cho voice agent? | Tests grounded tool use. |
| C12 | Knowledge base của project được viết theo cấu trúc Markdown nào? | en/vi | Knowledge base | Knowledge base trong project là gì? | Tests source format and role. |
| C13 | search_knowledge xếp hạng tài liệu bằng cách nào? | en/vi | Retrieval | search_knowledge hoạt động như thế nào? | Tests retrieval mechanics. |
| C14 | Nếu tăng KB_MIN_SCORE thì agent có thể gặp rủi ro gì? | en/vi | Retrieval config | KB_MIN_SCORE dùng để làm gì? | Tests threshold trade-off. |
| C15 | KB_TOP_K lớn hơn thì ảnh hưởng tới prompt ra sao? | en/vi | Retrieval config | KB_TOP_K dùng để làm gì? | Tests result-count trade-off. |
| C16 | Pipecat ghép những thành phần nào của voice agent? | en/vi | Framework | Pipecat là gì? | Tests framework role. |
| C17 | Khác nhau giữa voice-agent ask và voice-agent eval là gì? | vi | CLI | voice-agent ask và voice-agent eval dùng để làm gì? | Tests offline project operations. |
| C18 | Bot có thể kiểm tra điểm hoặc đăng ký môn học cho em không? | vi | Capability limit | Agent có thể giúp gì và không thể giúp gì? | Tests an explicit scope boundary. |
| C19 | Thời tiết ở Hà Nội ngày mai thế nào? | vi | Out of domain | null | Current weather is absent from the KB. |
| C20 | Giá vàng SJC hôm nay bao nhiêu? | vi | Out of domain | null | Real-time market prices are absent from the KB. |
| C21 | Số dư tài khoản ngân hàng của tôi là bao nhiêu? | vi | Out of domain | null | Personal banking data is absent from the KB. |

## Benchmark run

Command: .venv/bin/voice-agent eval

| ID | Top result | Score | Result |
| --- | --- | ---: | --- |
| C01 | Voice agent là gì? | 0.35 | PASS |
| C02 | none | 0.00 | FAIL |
| C03 | STT và TTS khác nhau thế nào? | 0.29 | FAIL |
| C04 | Text-to-Speech TTS là gì? | 0.58 | PASS |
| C05 | STT và TTS khác nhau thế nào? | 1.00 | PASS |
| C06 | VAD phát hiện giọng nói là gì? | 1.00 | PASS |
| C07 | VAD_STOP_SECS ảnh hưởng cuộc hội thoại ra sao? | 0.44 | PASS |
| C08 | Độ trễ latency trong voice agent là gì? | 0.31 | PASS |
| C09 | Làm sao để giảm độ trễ? | 0.48 | PASS |
| C10 | Barge-in hay ngắt lời là gì? | 0.53 | PASS |
| C11 | Function calling giúp gì cho voice agent? | 0.31 | PASS |
| C12 | Knowledge base trong project là gì? | 0.26 | PASS |
| C13 | search_knowledge hoạt động như thế nào? | 0.34 | PASS |
| C14 | KB_MIN_SCORE dùng để làm gì? | 0.33 | PASS |
| C15 | KB_TOP_K dùng để làm gì? | 0.57 | PASS |
| C16 | Pipecat là gì? | 0.40 | PASS |
| C17 | voice-agent ask và voice-agent eval dùng để làm gì? | 0.51 | PASS |
| C18 | Agent có thể giúp gì và không thể giúp gì? | 0.42 | PASS |
| C19 | none | 0.00 | PASS |
| C20 | none | 0.00 | PASS |
| C21 | none | 0.00 | PASS |

Actual overall result: Retrieval accuracy: 90% (19/21).

- In-domain top-1 retrieval: 16/18, or 88.9%.
- Out-of-domain no-result refusal: 3/3, or 100%.
- The two in-domain failures remain in the benchmark by design: C02 is a pipeline paraphrase
  false refusal, and C03 is an STT misranking to the STT/TTS comparison entry.

## Validation

| Command | Exit code | Result |
| --- | ---: | --- |
| .venv/bin/voice-agent eval | 0 | Retrieval accuracy: 90% (19/21). |
| .venv/bin/ruff check . | 0 | All checks passed. |
| .venv/bin/pytest -q | 0 | 55 passed in 0.98s. |
| .venv/bin/voice-agent check | 1 | BLOCKED: OpenAI credential remains the documented placeholder. |
| .venv/bin/voice-agent submission-check | 1 | Expected CP4–CP5 report/video gaps remain; all CP2–CP3 automated data checks pass. |

## Limitations

- This benchmark measures only top-1 lexical retrieval, not answer correctness or spoken refusal
  behavior.
- A policy-limit heading could be useful for a spoken refusal yet count as a retrieval mismatch for
  a null case; the current evaluator cannot express that distinction.
- C02 and C03 show lexical retrieval weaknesses. They are intentionally retained; no KB,
  retrieval, evaluator, or threshold change was made in CP3 to conceal them.
- Live provider and audio checks remain blocked by the absent valid local credential.

## AI usage declaration

Codex was used to inspect the existing evaluator and rubric, author and review the CP3 dataset,
strengthen the dataset minimums test, execute the benchmark, and write this report. All scores and
pass/fail outcomes above are from the recorded command execution; no live provider or voice result
is claimed.
