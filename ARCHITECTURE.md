# Voice Agent Architecture Record

## 1. System overview

**Domain:** Hỗ trợ sinh viên Việt Nam học các khái niệm và cách dùng project Voice Agent.
**Người dùng:** sinh viên cần hỏi nhanh về pipeline, retrieval, cấu hình và giới hạn của agent.
**Phạm vi:** kiến thức đã có trong knowledge/faq.md. Agent không xác minh điểm, học phí, tài
khoản, quy định riêng của trường, dữ liệu thời gian thực hay dữ liệu cá nhân.

```mermaid
flowchart LR
    U[Người dùng trên trình duyệt] --> W[WebRTC transport]
    W --> S[STT]
    S --> V[User aggregator và Silero VAD]
    V --> L[LLM]
    L <-->|search_knowledge| K[(knowledge/faq.md)]
    L --> T[TTS]
    T --> W
    V -. transcript người dùng .-> G[(logs JSONL)]
    L -. lịch sử hội thoại .-> A[Assistant aggregator]
    A -. transcript trợ lý .-> G
```

Browser kết nối WebRTC tới Pipecat tại localhost:7860/client. create_transport tạo transport có
audio input và output; pipeline không chứa frontend tự viết riêng.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model mặc định | Tham số chính | Trạng thái |
| --- | --- | --- | --- |
| STT | OpenAI gpt-4o-transcribe | AGENT_LANGUAGE=vi | Provider stage đã đo bằng audio benchmark; chưa xác minh microphone/browser. |
| LLM | OpenAI gpt-4.1-mini | temperature=0.3, max_tokens=300 | Provider stage đã đo; có thể đổi Anthropic hoặc endpoint OpenAI-compatible. |
| Tool | search_knowledge | KB_TOP_K=3, KB_MIN_SCORE=0.20 | Thuần Python, có kiểm thử offline. |
| TTS | OpenAI gpt-realtime-2.1-mini, voice marin | speed=1.0, instructions trong .env | Provider audio-first-byte đã đo; chưa xác minh browser playback. |
| VAD / turn-taking | Silero VAD | stop_secs=0.2, confidence=0.7, ALLOW_INTERRUPTIONS=true | VAD được đưa vào user aggregator; chưa có thử nghiệm microphone. |
| Transport | Pipecat WebRTC | audio input/output bật | Browser và micro chưa được benchmark định lượng. |
| Knowledge base | 18 FAQ thuộc domain Voice Agent | Markdown heading cấp 2 | Được parse và benchmark offline. |

Mọi cấu hình đọc từ .env; .env.example có giá trị mẫu và không chứa credential thật. config.py
kiểm tra provider, range, đường dẫn KB, key placeholder và voice ID Cartesia trước khi chạy agent.

## 3. Grounding, retrieval và an toàn

System prompt yêu cầu gọi search_knowledge trước mọi câu hỏi kiến thức, dùng chỉ thông tin tool
trả về, từ chối khi found=false, giới hạn câu trả lời phù hợp voice, và hỏi lại khi câu mơ hồ.
Chào hỏi, cảm ơn và tạm biệt là ngoại lệ không cần tool.

KnowledgeBase parse từng heading bắt đầu bằng ## thành một Entry. Khi tìm kiếm, hệ thống:
1. chuẩn hoá chữ thường và bỏ dấu tiếng Việt;
2. bỏ stopword tiếng Việt và English function words;
3. tạo unigram và bigram;
4. tính IDF theo số entry chứa mỗi gram;
5. cộng match ở heading với trọng số 1.0 hoặc match ở answer với trọng số 0.6;
6. chia tổng điểm cho tổng trọng số gram của query;
7. lọc theo KB_MIN_SCORE và trả kết quả giảm dần.

KB_MIN_SCORE cao giảm false acceptance nhưng có thể tạo false refusal. KB_TOP_K chỉ số mục gửi cho
LLM; evaluator luôn ép top_k=1 để đo đúng heading đầu tiên. Tool trả về found, query và results.
Khi found=false, prompt yêu cầu câu từ chối rõ ràng thay vì thêm thông tin không có trong KB.

## 4. Tuning retrieval offline và provider-stage latency

Môi trường retrieval cố định: Python 3.12.16, pipecat-ai 1.18.0, knowledge/faq.md 18 entries,
eval/questions.json 21 cases, cùng evaluator top-1. Bảng sau là benchmark offline; không được
nhầm với số đo provider-stage ở bảng kế tiếp.

| # | Cấu hình | Latency TB | Đúng / tổng | In-domain | OOD từ chối đúng | False refusal | False acceptance | Nhận xét |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| A | KB_MIN_SCORE=0.20, baseline | Không đo: offline retrieval | 19 / 21 | 16 / 18 | 3 / 3 | 1 | 0 | Pipeline paraphrase bị từ chối; STT bị xếp sai heading. |
| B | KB_MIN_SCORE=0.10 | Không đo: offline retrieval | 19 / 21 | 17 / 18 | 2 / 3 | 0 | 1 | Pipeline đạt ở 0.16, nhưng câu số dư tài khoản nhận nhầm search_knowledge ở 0.11. |
| C | KB_MIN_SCORE=0.30 | Không đo: offline retrieval | 18 / 21 | 15 / 18 | 3 / 3 | 3 | 0 | Từ chối thêm pipeline, STT và knowledge-base-format. |

**Kết luận:** giữ cấu hình A với KB_MIN_SCORE=0.20. B cải thiện recall trong domain nhưng làm
mất một từ chối ngoài domain, không cải thiện điểm tổng. C an toàn với OOD hơn nhưng tăng false
refusal. Mẫu 21 câu quá nhỏ để suy luận ý nghĩa thống kê; lựa chọn dựa trên cân bằng an toàn,
độ ổn định và độ đơn giản.

### Provider-stage latency (2026-12-12)

Ba cấu hình OpenAI thực được đo năm lần với cùng audio WAV tiếng Việt và cùng procedure:
STT `gpt-4o-transcribe` → LLM `gpt-4.1-mini` → Realtime TTS
`gpt-realtime-2.1-mini`, dừng ở audio delta đầu tiên. Đây là latency provider-stage từ STT request
đến audio TTS đầu tiên; không gồm VAD, microphone, WebRTC hay speaker playback. Số đo thô, procedure
và giới hạn đầy đủ ở `report/CP4_TUNING.md`.

| Cfg | Runtime parameters | n | Median STT | Median LLM complete | Median TTS first audio | Median provider chain |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| A | VAD 0.2s, max_tokens 300, voice marin | 5 | 1.395s | 1.167s | 0.790s | 4.146s |
| B | VAD 0.6s, max_tokens 150, voice cedar | 5 | 0.690s | 1.100s | 0.693s | 2.954s |
| C | VAD 1.0s, max_tokens 80, voice alloy | 5 | 0.556s | 1.119s | 0.696s | 3.050s |

Giữ A làm default: B có median provider chain thấp hơn trong n=5, nhưng VAD lớn hơn chưa được đo
trên lượt nói thật và variance provider/network không chứng minh thay đổi voice/max tokens là nguyên
nhân. Không có thay đổi `.env` production. CP4 đáp ứng rubric bằng ba cấu hình, số latency thực và
kết luận có lý do. Đây không phải số đo end-to-end từ lúc người dùng ngừng nói tới âm thanh browser:
benchmark không có VAD/transport/playback.

## 5. Pipeline, transcript và failure policy

Pipeline trong bot.py là transport.input → STT → user aggregator → LLM → TTS → transport.output
→ assistant aggregator. User aggregator dùng Silero VAD và AlwaysUserMuteStrategy khi
ALLOW_INTERRUPTIONS=false. LLM đăng ký handler cho search_knowledge và dùng ToolsSchema để khai
báo function calling.

TranscriptLogger ghi JSONL theo session trong logs/: timestamp, session, role, text và metadata
như interrupted hoặc greeting. Không ghi audio hay API key. Nội dung text vẫn có thể chứa dữ liệu
cá nhân; logs bị gitignore và cần được rà soát, rút gọn trước khi đưa vào tài liệu.

| Tình huống | Hành vi code / cấu hình | Trạng thái kiểm tra |
| --- | --- | --- |
| Câu ngoài KB | Tool trả found=false; prompt yêu cầu từ chối lịch sự. | Offline: 3/3 câu OOD trong eval trả no result ở cấu hình A. |
| Câu diễn đạt khó | Retrieval có thể từ chối hoặc xếp sai do lexical matching. | Offline: pipeline paraphrase và STT case còn lỗi trong CP3. |
| Câu mơ hồ / STT sai | Prompt yêu cầu hỏi lại một câu ngắn. | Chưa xác minh trong phiên voice. |
| Người dùng ngắt lời | Barge-in do VAD và ALLOW_INTERRUPTIONS điều khiển. | Chưa xác minh microphone/browser. |
| Provider 401, 403, 429 | voice-agent check --online phân loại lỗi theo HTTP. | Online check và provider-stage calls OpenAI đã thành công; các trạng thái lỗi riêng chưa được kích hoạt. |
| Người dùng im lặng lâu | Agent chờ; không có idle prompt trong baseline. | Chưa xác minh microphone/browser. |

## 6. Reproducibility và giới hạn

- Python 3.12.16; pipecat-ai 1.18.0; python-dotenv 1.2.4; pytest 8.4.2; Ruff 0.17.7.
- Baseline benchmark: .venv/bin/voice-agent eval.
- Controlled threshold runs: env KB_MIN_SCORE=0.10 .venv/bin/voice-agent eval and
  env KB_MIN_SCORE=0.30 .venv/bin/voice-agent eval.
- Quality checks: .venv/bin/ruff check . and .venv/bin/pytest -q.
- Online provider và provider-stage STT/LLM/TTS latency đã được đo bằng harness n=5/configuration.
  Browser connection, microphone permission, VAD end-of-turn, WebRTC/speaker playback, end-to-end
  latency và interruption vẫn chưa được đo định lượng.
- The grounding rule is prompt-enforced rather than a hard runtime gate; retrieval benchmark
  accuracy therefore does not prove end-to-end answer grounding.
