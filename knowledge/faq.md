# Gia sư Voice Agent — kiến thức nền tảng cho sinh viên

Tài liệu này là nguồn thông tin duy nhất cho Gia sư Voice Agent. Phạm vi là các khái niệm và
cách dùng project Voice Agent trong học phần; agent không xác minh quy định học vụ, điểm số,
học phí, tài khoản, hay dữ liệu cá nhân.

## Voice agent là gì?
Voice agent là hệ thống trò chuyện bằng giọng nói: nghe người dùng nói, hiểu ý định, có thể gọi
công cụ để lấy thông tin, rồi trả lời lại bằng giọng nói theo thời gian thực. English term: voice
agent.

## Pipeline cascade STT LLM TTS hoạt động như thế nào?
Pipeline cascade gồm ba bước nối tiếp. Speech-to-Text chuyển giọng nói thành văn bản, mô hình
ngôn ngữ LLM đọc văn bản và tạo câu trả lời, sau đó Text-to-Speech đọc câu trả lời thành giọng
nói. Ưu điểm là dễ thay từng thành phần và dễ debug.

## Speech-to-Text STT là gì?
Speech-to-Text, hay STT hoặc nhận dạng giọng nói, là mô hình chuyển âm thanh thành văn bản.
Ví dụ trong project có OpenAI STT và Deepgram STT. Chất lượng STT ảnh hưởng trực tiếp tới việc
agent hiểu đúng câu hỏi.

## Text-to-Speech TTS là gì?
Text-to-Speech, hay TTS hoặc tổng hợp giọng nói, là mô hình tạo âm thanh từ văn bản. Có thể chỉnh
giọng đọc, tốc độ và phong cách. TTS dạng streaming giúp phát âm thanh sớm hơn khi câu trả lời
đang được tạo.

## STT và TTS khác nhau thế nào?
STT chuyển lời nói thành văn bản để hệ thống hiểu người dùng. TTS chuyển văn bản thành lời nói để
người dùng nghe câu trả lời. Hai thành phần ở hai đầu ngược nhau của pipeline cascade. English
alias: What is the difference between STT and TTS?

## VAD phát hiện giọng nói là gì?
VAD, viết tắt của Voice Activity Detection, xác định lúc nào người dùng đang nói và lúc nào im
lặng. Dự án này dùng Silero VAD; VAD_STOP_SECS quyết định im lặng bao lâu thì coi là người dùng
đã nói xong. English alias: What is VAD and why is it needed? VAD is needed to detect a user turn
before sending audio to STT.

## VAD_STOP_SECS ảnh hưởng cuộc hội thoại ra sao?
Giá trị nhỏ làm bot phản hồi nhanh hơn nhưng có thể cắt lời khi người dùng ngập ngừng. Giá trị lớn
giúp lượt nói tự nhiên hơn nhưng tăng thời gian chờ. Cần đo bằng các lượt nói thật trước khi chọn
giá trị cuối cùng.

## Độ trễ latency trong voice agent là gì?
Độ trễ là khoảng thời gian từ lúc người dùng ngừng nói đến lúc nghe được âm thanh đầu tiên của
bot. Nó gồm thời gian chờ VAD, STT, LLM, tool, TTS và mạng; số đo thực tế phụ thuộc provider và
môi trường chạy.

## Làm sao để giảm độ trễ?
Có thể thử giảm thời gian chờ VAD, chọn LLM nhỏ hơn, giới hạn số token trả lời, dùng TTS streaming
và đặt dịch vụ gần người dùng. Không có một giá trị đúng cho mọi trường hợp: giảm VAD quá nhiều có
thể làm bot cắt ngang câu nói.

## Barge-in hay ngắt lời là gì?
Barge-in là khả năng người dùng nói chen khi bot đang nói. Khi phát hiện người dùng nói, bot dừng
phát âm thanh và lắng nghe lượt mới. Trong project, ALLOW_INTERRUPTIONS bật hoặc tắt hành vi
này; dùng tai nghe giúp hạn chế bot nghe lại tiếng loa của chính nó.

## Function calling giúp gì cho voice agent?
Function calling cho phép LLM gọi công cụ như tra cứu tài liệu. Trong project này, công cụ
search_knowledge lấy thông tin từ knowledge base để câu trả lời dựa trên dữ liệu có sẵn thay vì
mô hình tự đoán.

## Knowledge base trong project là gì?
Knowledge base là file Markdown chứa các mục hỏi đáp đã được xác nhận cho domain. Mỗi mục bắt đầu
bằng heading ## và có câu trả lời bên dưới; parser dùng heading làm tên mục để retrieval và eval
đối chiếu.

## search_knowledge hoạt động như thế nào?
Tool search_knowledge chuẩn hoá tiếng Việt, bỏ dấu, so khớp unigram và bigram với heading cùng
câu trả lời, rồi xếp hạng theo trọng số IDF. Kết quả có found, câu truy vấn và các mục phù hợp;
khi found=false, agent phải từ chối thay vì tự bổ sung thông tin.

## KB_MIN_SCORE dùng để làm gì?
KB_MIN_SCORE là điểm tối thiểu để một mục được coi là tìm thấy. Tăng ngưỡng giúp giảm lấy nhầm
mục nhưng có thể từ chối câu diễn đạt khác; giảm ngưỡng có thể tăng false positive. Chỉ nên đổi sau
khi kiểm tra cả câu trong phạm vi và câu ngoài phạm vi.

## KB_TOP_K dùng để làm gì?
KB_TOP_K giới hạn số mục retrieval trả về cho LLM. Giá trị lớn hơn đưa thêm ngữ cảnh nhưng cũng
có thể làm kết quả chứa mục kém liên quan và tăng độ dài prompt. Cần giữ câu trả lời chỉ dựa trên
những mục thực sự phù hợp.

## Pipecat là gì?
Pipecat là framework mã nguồn mở bằng Python để xây dựng voice agent thời gian thực. Project dùng
Pipecat để ghép transport WebRTC, STT, LLM, TTS, VAD và function calling thành một pipeline.

## voice-agent ask và voice-agent eval dùng để làm gì?
voice-agent ask kiểm tra retrieval bằng văn bản và hiển thị các mục, điểm số. voice-agent eval
chạy bộ câu hỏi trong eval/questions.json để đo retrieval; đây là kiểm tra offline, không chứng
minh STT, LLM hay TTS đã hoạt động.

## Agent có thể giúp gì và không thể giúp gì?
Gia sư Voice Agent giải thích các khái niệm và cấu hình có trong tài liệu này. Agent không thể đăng
ký môn học, tra điểm, kiểm tra học phí, truy cập tài khoản, xác nhận chính sách của trường, hay đưa
ra thông tin không có trong knowledge base. Với những câu đó, agent cần nói rõ là chưa có thông tin
trong tài liệu.
