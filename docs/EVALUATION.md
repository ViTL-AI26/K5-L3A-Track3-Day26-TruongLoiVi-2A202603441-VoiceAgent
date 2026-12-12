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
| 1–21 | Các câu trong `eval/questions.json` | Không chép transcript raw vào tài liệu để tránh đưa nội dung phiên người dùng vào repository. | Không có bản tóm tắt theo từng câu đã được kiểm chứng độc lập để công bố. | Chưa chấm theo từng câu trong tài liệu này. | Audit metadata cục bộ đã ghi nhận 3 session, 24 user rows không rỗng, 29 assistant rows và 3 assistant rows `interrupted=true`; các count không thay thế bảng đánh giá từng câu. |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 16 / 18 — retrieval offline |
| Từ chối đúng (ngoài phạm vi) | 3 / 3 — retrieval offline |
| Câu bịa thông tin | 0 false acceptance trong benchmark retrieval offline; không có kết luận định lượng cho hội thoại voice live. |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | Chưa có bảng transcript theo từng câu đã được kiểm chứng để đếm; có 24 user rows không rỗng trong audit metadata. |
| Latency trung bình (s) | Provider-stage median: A 4.146s, B 2.954s, C 3.050s (mỗi cấu hình n=5); không phải browser end-to-end latency. |

## 4. Phân tích lỗi

1. **Pipeline cascade paraphrase bị false refusal.** Câu diễn đạt “Âm thanh được xử lý theo thứ tự nào
   trong pipeline cascade?” không đạt ngưỡng retrieval. Nguyên nhân là lexical retrieval chưa khớp
   đủ với cách diễn đạt paraphrase. Đề xuất cải thiện có kiểm thử riêng là bổ sung synonym/normalization
   hoặc retrieval semantic; chưa thay đổi production default chỉ để tăng điểm benchmark.
2. **Câu về STT bị xếp nhầm heading.** Câu “STT biến lời nói của người dùng thành dạng gì?” trả về
   heading so sánh STT/TTS thay vì heading định nghĩa STT. Nguyên nhân là từ khoá STT/TTS chồng lấp
   trong scoring. Cần cải tiến weighting/disambiguation kèm regression test trước khi sửa knowledge
   base hoặc thuật toán.
3. **Giới hạn bằng chứng end-to-end.** Benchmark latency đã gọi OpenAI STT, LLM và TTS thật, nhưng
   không đo VAD, microphone, WebRTC hoặc speaker playback. Vì vậy các số latency ở trên được ghi rõ
   là provider-stage, không suy diễn thành latency từ lúc người dùng ngừng nói đến lúc nghe audio bot.
