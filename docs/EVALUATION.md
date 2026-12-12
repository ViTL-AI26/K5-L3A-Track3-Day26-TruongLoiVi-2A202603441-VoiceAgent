# Đánh giá cuối cùng — Gia sư Voice Agent

## 1. Mục tiêu và phạm vi

**Agent:** Gia sư Voice Agent.

**Người dùng:** sinh viên Việt Nam học các khái niệm và cách dùng project Voice Agent.

**Hỗ trợ:** kiến trúc cascade, STT, TTS, VAD, latency, interruption, Pipecat, grounding,
knowledge base, retrieval, các biến KB_MIN_SCORE và KB_TOP_K, cùng các lệnh offline của project.

**Không hỗ trợ:** tra điểm, đăng ký môn, học phí, tài khoản, chính sách riêng của trường, dữ liệu
thời gian thực và thông tin không có trong knowledge base. Với câu không có trong tài liệu, agent
được hướng dẫn gọi search_knowledge trước, sau đó từ chối khi tool trả found=false.

**Luồng mong đợi:** microphone và WebRTC đưa audio vào pipeline; STT tạo text; VAD xác định cuối
lượt; LLM gọi search_knowledge cho câu hỏi kiến thức; LLM tạo câu trả lời chỉ từ kết quả tool; TTS
phát audio trả lời. Đây là hành vi triển khai, không phải bằng chứng một phiên live đã thành công.

## 2. Tóm tắt kiến trúc

Browser kết nối tới WebRTC transport của Pipecat tại localhost:7860/client. Pipeline là
transport.input → STT → user aggregator với Silero VAD → LLM và search_knowledge → TTS →
transport.output → assistant aggregator.

Cấu hình mặc định dùng OpenAI cho STT, LLM và TTS; factory cũng hỗ trợ các provider thay thế được
liệt kê trong .env.example. Knowledge base có 18 FAQ Markdown; retrieval chuẩn hoá tiếng Việt,
dùng unigram/bigram có IDF, ưu tiên match heading hơn answer, rồi áp dụng KB_MIN_SCORE. Transcript
là JSONL text-only dưới logs/ và không ghi audio hoặc API key; raw text vẫn cần được rà soát trước
khi chia sẻ. Chi tiết triển khai và failure policy ở ARCHITECTURE.md.

## 3. Đánh giá retrieval offline

Dataset chính thức có 21 câu: 18 trong phạm vi và 3 ngoài phạm vi. Metric là top-1 retrieval:
một câu trong phạm vi đúng khi heading trả về đúng bằng expected heading; một câu có expected=null
đúng khi không có hit.

| Chỉ số | Kết quả thực tế |
| --- | --- |
| Tổng retrieval đúng | 19 / 21, 90.5% |
| Trong phạm vi | 16 / 18, 88.9% |
| Từ chối ngoài phạm vi | 3 / 3, 100% |
| False refusal trong benchmark | 1 |
| False acceptance trong benchmark | 0 |
| Cấu hình được chọn | KB_MIN_SCORE=0.20 |

Kết quả trên là từ lệnh offline voice-agent eval. Nó không đo chất lượng STT, câu trả lời LLM,
giọng TTS, WebRTC, VAD hay latency.

## 4. Kết quả tuning retrieval CP4

| Metric | A: 0.20 baseline | B: 0.10 | C: 0.30 |
| --- | ---: | ---: | ---: |
| Overall correct | 19 / 21 | 19 / 21 | 18 / 21 |
| Overall accuracy | 90.5% | 90.5% | 85.7% |
| In-domain correct | 16 / 18 | 17 / 18 | 15 / 18 |
| OOD correct refusals | 3 / 3 | 2 / 3 | 3 / 3 |
| False refusals | 1 | 0 | 3 |
| False acceptances | 0 | 1 | 0 |

Giữ cấu hình A, KB_MIN_SCORE=0.20. Cấu hình B khôi phục một pipeline paraphrase nhưng nhận nhầm
câu hỏi số dư tài khoản; cấu hình C tăng số câu trong phạm vi bị từ chối. Không có kết luận ý nghĩa
thống kê từ mẫu 21 câu.

Benchmark provider-stage riêng trong `report/CP4_TUNING.md` có ba cấu hình A/B/C, năm mẫu thực
mỗi cấu hình, số thô, median và lý do chọn cấu hình. Vì `RUBRIC.md` yêu cầu ≥3 cấu hình, latency đo
thực tế và kết luận có lý do, CP4 là PASS. Số này không đại diện cho browser/microphone end-to-end
latency, vốn được tách riêng ở bảng bên dưới.

## 5. Trạng thái end-to-end bằng giọng nói

| Hạng mục | Trạng thái | Bằng chứng / lý do |
| --- | --- | --- |
| Provider online | PASS | `voice-agent check --online` đã trả về OpenAI key hợp lệ trong phiên kiểm tra thực; không in credential. |
| Browser WebRTC kết nối | PASS server-side | Sanitized audit tìm thấy 3 local transcript session do pipeline ghi; điều này không xác minh video/link public. |
| Microphone permission | BLOCKED | Có transcript input, nhưng không có UI permission event để chứng minh quyền microphone browser. |
| STT transcription | PASS server-side | Có 24 user transcript không rỗng trong 3 session; không đánh giá chất lượng STT hay microphone device từ dữ liệu này. |
| LLM tool calling live | BLOCKED | Cần provider và phiên hội thoại thật. |
| TTS playback | BLOCKED end-to-end | Provider-stage TTS đã trả audio đầu tiên; chưa xác minh browser/speaker playback. |
| VAD pause/end-of-turn | BLOCKED | Cần microphone và phiên nói thật. |
| User interruption | BLOCKED user-observable | Có 3 assistant transcript rows mang metadata `interrupted=true`, nhưng không chứng minh người dùng đã nghe audio cũ dừng đúng lúc. |
| Live latency | BLOCKED end-to-end | Có provider-stage chain latency n=5/cấu hình trong CP4; không gồm VAD, WebRTC, microphone hay speaker playback. |
| Transcript voice session | AUDITED, SANITIZED | Đã đếm metadata mà không sao chép text: 3 files, 24 user rows, 29 assistant rows, 3 interrupted assistant rows. |

### Audit transcript cục bộ đã lọc dữ liệu

Audit chỉ đọc metadata/count, không đưa câu nói hay câu trả lời vào tài liệu: có 23 user-turn blocks
có assistant output; 5 user turns chứa thuật ngữ trong domain; 3 turns chứa tín hiệu ngoài domain.
Hai trong ba block ngoài-domain có câu từ chối chuẩn theo kiểm tra string; kết quả này không phải đánh
giá ngữ nghĩa, nên không thay thế benchmark OOD offline 3/3 hoặc video review.

Người dùng đã cung cấp video demo tại
https://drive.google.com/file/d/1Ee26T713jGmufDXz7gMdy4WB4EjpBag_/view?usp=sharing.
Liên kết có đúng dạng Google Drive `file/d/...` và đã được ghi vào `report/README.md`. Công cụ
không kiểm tra lại Google Drive trong audit cuối. Người dùng đã xác nhận demo Day26 hoàn thành; trạng
thái này được ghi nhận theo xác nhận trực tiếp của người dùng, không phải kết quả kiểm tra độc lập của
Codex. Các hàng browser end-to-end trong bảng trên vẫn chỉ phản ánh bằng chứng kỹ thuật có thể audit.

## 6. Giới hạn đã biết

- Pipeline paraphrase trong dataset vẫn bị false refusal ở ngưỡng được chọn.
- Một câu STT bị xếp nhầm vào heading so sánh STT/TTS.
- Retrieval lexical offline không chứng minh LLM sẽ luôn gọi tool hoặc luôn diễn đạt đáp án đúng.
- Online provider validation không thay thế cho quan sát WebRTC, microphone, STT, LLM, TTS, VAD,
  interruption hoặc latency trong một phiên thật.
- Video demo được ghi nhận hoàn thành theo xác nhận trực tiếp của người dùng; audit này không kiểm
  tra lại quyền xem hoặc nội dung Drive độc lập.

## 7. Phạm vi kiểm thử live

Không commit `.env`, audio, transcript có dữ liệu cá nhân hay video. Browser/microphone end-to-end
chỉ được ghi là đã đo khi có bằng chứng kỹ thuật hoặc quan sát phù hợp; chúng không bị suy diễn từ
benchmark provider-stage.

## 8. Khai báo sử dụng AI

Codex được dùng để kiểm tra repository, hỗ trợ coding và debugging, soạn knowledge base và dataset,
thiết kế/chạy benchmark retrieval và provider-stage latency, hoàn thiện tài liệu, đăng ký nguyên văn
link video do người dùng cung cấp, và audit metadata transcript đã lọc dữ liệu. Không có browser
end-to-end latency, nội dung video, audio playback hoặc transcript nào do AI tạo ra hay được tuyên
bố là đã quan sát khi chưa có bằng chứng thật.
