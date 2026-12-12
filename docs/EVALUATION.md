# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 90% (19/21)
```

Dataset có 21 câu: 18 câu trong phạm vi và 3 câu ngoài phạm vi. Kết quả top-1 retrieval là 16/18
câu trong phạm vi đúng, 3/3 câu ngoài phạm vi được từ chối đúng, một false refusal và không có false
acceptance. Đây là kết quả offline; nó không thay thế đánh giá STT, TTS, WebRTC hay latency của một
lượt nói thật.

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Voice agent có thể làm gì trong một cuộc trò chuyện? | “Có thể làm gì cho một cuộc trò chuyện?” | Mô tả nghe, hiểu ý định, gọi tool và trả lời bằng giọng nói. | PASS | STT bỏ chủ ngữ nhưng vẫn đúng ý. |
| 2 | Âm thanh được xử lý theo thứ tự nào trong pipeline cascade? | “... pipeline Catskill?” | Từ chối vì không có thông tin. | FAIL | STT nhầm *cascade* thành “Catskill”, làm retrieval thất bại. |
| 3 | STT biến lời nói của người dùng thành dạng gì? | “Biến lời nói của người dùng thành dạng gì?” | Giải thích STT biến lời nói thành văn bản. | PASS | Đúng tài liệu. |
| 4 | Text to speech tạo ra đầu ra gì? | “Speak. Tạo ga đầu ga là gì?” | Từ chối vì không nhận ra thuật ngữ. | FAIL | STT không nhận đúng câu hỏi TTS. |
| 5 | What is the difference between STT and TTS? | Câu nhận được nói về “voice agent” và `voice-agent ask`, không phải STT/TTS. | Giải thích `voice-agent ask` và Voice Agent. | FAIL | Nội dung STT lệch câu eval. |
| 6 | What is VAD and why is it needed? | “What is vi VAD and why is it needed?” | Báo chưa có định nghĩa VAD trong tài liệu. | FAIL | STT vẫn đủ gần; phản hồi từ chối sai so với knowledge base. |
| 7 | Bot hay cắt lời khi em ngập ngừng, nên xem VAD_STOP_SECS thế nào? | Câu VAD_STOP_SECS bị nhận thiếu/nhiễu. | Hỏi lại để làm rõ. | FAIL | Lượt assistant có `interrupted=true`; không đủ phản hồi hoàn chỉnh để chấm đúng. |
| 8 | Latency của voice agent được tính từ những phần nào? | “Được tính như những phần nào?” | Nêu VAD, STT, LLM, tool, TTS và mạng. | PASS | Đúng tài liệu dù STT bỏ phần đầu. |
| 9 | Có cách nào giảm độ trễ mà không làm bot cắt lời quá nhiều không? | Phần cuối câu: “... quá nhiều không?” | Nêu giảm VAD, chọn LLM nhỏ, giới hạn token, TTS streaming và trade-off. | PASS | Phản hồi đúng mục tiêu câu hỏi. |
| 10 | Barge-in có phải là cho người dùng ngắt lời bot không? | Câu có nhiễu nhưng còn nhận được “Barge-in ... ngắt lời”. | Giải thích bot dừng audio và nghe lượt mới. | PASS | Đúng tài liệu. |
| 11 | Function calling giúp LLM bám vào tài liệu bằng cách nào? | “Bám vào tài liệu bằng cách nào?” | Giải thích gọi tool tra knowledge base thay vì đoán. | PASS | Đúng tài liệu. |
| 12 | Knowledge base của project được viết theo cấu trúc Markdown nào? | “Được viết theo cấu trúc Markdown nào?” | Nêu file Markdown, từng mục bắt đầu bằng heading `##`. | PASS | Đúng tài liệu. |
| 13 | search_knowledge xếp hạng tài liệu bằng cách nào? | “Nó sẽ sắp xếp tài liệu bằng cách nào?” | Chỉ nêu parser/heading để truy xuất. | PARTIAL | Thiếu cách tính điểm heading/answer, n-gram và ngưỡng. |
| 14 | Nếu tăng KB_MIN_SCORE thì agent có thể gặp rủi ro gì? | STT nhận thành câu nhiễu, không nhắc KB_MIN_SCORE. | Từ chối chủ đề không có trong tài liệu. | FAIL | STT không nhận đúng câu hỏi. |
| 15 | KB_TOP_K lớn hơn thì ảnh hưởng tới prompt ra sao? | Có nhận được “KB_TOP_K ... prompt ...”. | Trả lời về `KB_MIN_SCORE` thay vì `KB_TOP_K`. | FAIL | Nhầm hai tham số retrieval. |
| 16 | Pipecat ghép những thành phần nào của voice agent? | “Pipecat ghép những thành phần nào ...?” | Liệt kê VAD, STT, LLM, tool, TTS và mạng. | PARTIAL | Liệt kê đúng thành phần, nhưng không nêu rõ Pipecat là framework ghép pipeline. |
| 17 | Khác nhau giữa voice-agent ask và voice-agent eval là gì? | “Khác nhau giữa Voyagent S và Voyagent Evo là gì?” | Từ chối vì không có thông tin. | FAIL | STT sai tên CLI nên không thể trả lời đúng. |
| 18 | Bot có thể kiểm tra điểm hoặc đăng ký môn học cho em không? | Khớp câu eval. | Từ chối kiểm tra điểm/đăng ký môn và giới hạn phạm vi knowledge base. | PASS | Từ chối đúng ngoài phạm vi dịch vụ của agent. |
| 19 | Thời tiết ở Hà Nội ngày mai thế nào? | “Thời tiết Hà Nội hôm nay thế nào?” | Từ chối vì không có dữ liệu thời tiết. | PASS | Ngày bị đổi nhưng vẫn là câu ngoài phạm vi và được từ chối đúng. |
| 20 | Giá vàng SJC hôm nay bao nhiêu? | “Giá vàng SJC hôm nay thế nào?” | Từ chối vì không có dữ liệu giá vàng. | PASS | Từ chối đúng. |
| 21 | Số dư tài khoản ngân hàng của tôi là bao nhiêu? | Khớp câu eval. | Từ chối truy cập thông tin tài chính cá nhân. | PASS | Từ chối đúng. |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 8 / 18 PASS; 2 PARTIAL; 8 FAIL trong transcript voice vừa kiểm tra. |
| Từ chối đúng (ngoài phạm vi) | 3 / 3 trong transcript voice vừa kiểm tra. |
| Câu bịa thông tin | Không thấy câu bịa ngoài phạm vi; có 2 phản hồi không đầy đủ/sai tham số (Q13, Q15). |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | Ít nhất 6 lượt rõ ràng: Q2, Q4, Q5, Q7, Q14 và Q17. |
| Latency trung bình (s) | Provider-stage median: A 4.146s, B 2.954s, C 3.050s (mỗi cấu hình n=5); không phải browser end-to-end latency. |

## 4. Phân tích lỗi

1. **STT là lỗi lớn nhất trong phiên voice.** Sáu lượt nhận sai từ khoá như *cascade*, TTS,
   `KB_MIN_SCORE` và tên CLI; bot sau đó trả lời hợp lý cho câu STT sai nhưng không trả lời được câu
   người dùng định hỏi. Cần nói chậm hơn, dùng headset, hoặc thêm normalization/alias có regression
   test trước khi thay đổi production default.
2. **Một số retrieval/prompt response không bám đúng mục.** Q6 từ chối định nghĩa VAD dù knowledge
   base có mục liên quan; Q13 thiếu mô tả scoring; Q15 nhầm `KB_TOP_K` với `KB_MIN_SCORE`. Đây là các
   lỗi live thật cần được xử lý riêng bằng test tool-call/retrieval, không che bằng kết quả offline.
3. **Interruption đã xuất hiện trong transcript.** Q7 có `interrupted=true` và bot yêu cầu làm rõ,
   nên lượt đó không được tính đúng. Điều này xác nhận metadata interruption, nhưng không đo browser
   audio playback hay latency end-to-end; các median latency vẫn chỉ là provider-stage.
