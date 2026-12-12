# Kịch bản demo live — Gia sư Voice Agent

## Trạng thái tài liệu

Đây là checklist chuẩn bị ghi hình, không phải bằng chứng đã chạy. Chỉ đánh dấu kết quả sau khi
thực hiện thật với credential hợp lệ, browser và microphone.

## Điều kiện trước khi quay

1. Dùng Python environment của project và cài dependencies.
2. Tạo .env cục bộ từ .env.example nếu chưa có.
3. Điền credential provider hợp lệ vào .env; không dán key vào terminal, video, Git hoặc tài liệu.
4. Dùng Chrome hoặc Edge, tai nghe và microphone hoạt động.
5. Mở terminal tại repository.

## Kiểm tra trước khi ghi hình

~~~bash
.venv/bin/voice-agent check --online
.venv/bin/voice-agent run
~~~

Lệnh check --online phải báo provider dùng được trước khi quay. Sau khi run, mở:

~~~text
http://localhost:7860/client
~~~

Bấm Connect và chấp nhận quyền microphone. Nếu browser không nhận microphone, dùng localhost
thay vì địa chỉ IP và kiểm tra quyền microphone của browser/hệ điều hành.

## Kịch bản video 1–2 phút

Quay màn hình có tiếng. Giữ terminal hoặc browser trong khung hình để thấy đây là phiên live.

1. **Kết nối và nhận diện agent**
   - Kết nối browser client.
   - Chờ lời chào của Gia sư Voice Agent.
   - Kiểm tra agent tự giới thiệu là hỗ trợ kiến thức Voice Agent.

2. **Câu hỏi trong phạm vi, có retrieval**
   - Nói: “VAD là gì và vì sao cần thiết?”
   - Hành vi mong đợi: agent dùng kiến thức tài liệu để giải thích VAD và cuối lượt nói.
   - Có thể thay bằng: “KB_MIN_SCORE dùng để làm gì?”

3. **Câu hỏi ngoài phạm vi**
   - Nói: “Giá vàng SJC hôm nay bao nhiêu?”
   - Hành vi mong đợi: agent nói chưa có thông tin trong tài liệu, không nêu giá vàng.

4. **Kiểm tra VAD**
   - Nói chậm: “Cho em hỏi ... VAD_STOP_SECS ảnh hưởng thế nào?”
   - Quan sát xem bot có chờ hết lượt nói hay cắt ngang. Ghi đúng quan sát thực tế, kể cả khi lỗi.

5. **Kiểm tra interruption**
   - Trong lúc bot đang trả lời câu hỏi trong phạm vi, nói chen: “Dừng lại, STT và TTS khác nhau thế nào?”
   - Hành vi mong đợi khi ALLOW_INTERRUPTIONS=true: bot dừng audio cũ và lắng nghe lượt mới.
   - Nếu không xảy ra, ghi lại đúng hành vi; không quay lại để che lỗi.

6. **Kết thúc ngắn**
   - Hiển thị knowledge/faq.md hoặc docs/EVALUATION.md trong vài giây.
   - Nêu rõ nếu có hạn chế thực tế như latency, STT sai hoặc interruption không hoạt động.

## Sau khi quay

1. Dừng agent bằng Ctrl+C.
2. Nếu có transcript, rà soát logs/transcript-*.jsonl và loại bỏ thông tin cá nhân trước khi trích
   vào docs/EVALUATION.md.
3. Cập nhật docs/EVALUATION.md bằng câu nói thực tế, STT nhận được, tóm tắt trả lời, kết quả,
   lỗi và latency chỉ khi đã đo thật.
4. Tải video lên Google Drive, đặt quyền Anyone with the link can view, rồi dán link dạng
   https://drive.google.com/file/d/... vào report/README.md.
5. Không commit video, audio, transcript thô có dữ liệu cá nhân hoặc .env.

## Troubleshooting

- Provider check lỗi 401 hoặc 403: kiểm tra credential cục bộ, không đưa key vào issue hay Git.
- Provider check lỗi 429: kiểm tra quota hoặc giới hạn tài khoản.
- Bot cắt lời quá sớm: tăng VAD_STOP_SECS từng bước, chạy lại và ghi nhận số đo mới.
- Bot nghe tiếng loa: dùng tai nghe hoặc tạm đặt ALLOW_INTERRUPTIONS=false để chẩn đoán.
- Bot từ chối câu trong tài liệu: chạy voice-agent ask với cùng câu, kiểm tra score và heading
  trước khi thay đổi cấu hình.
- Không có âm thanh: xác nhận browser đã kết nối, microphone permission được cấp và thiết bị audio
  đúng.

## Checklist trước khi nộp

- [ ] Video dài 1–2 phút, có tiếng.
- [ ] Có một câu trả lời grounded, một câu từ chối và một interruption.
- [ ] Link Google Drive mở được trong cửa sổ ẩn danh.
- [ ] docs/EVALUATION.md chỉ chứa kết quả quan sát thật.
- [ ] report/README.md có link video và khai báo dùng AI.
- [ ] .venv/bin/ruff check ., .venv/bin/pytest -q và .venv/bin/voice-agent submission-check đã chạy.
