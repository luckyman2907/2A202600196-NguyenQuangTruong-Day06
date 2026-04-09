# Individual reflection — Nguyễn Quang Trường (2A202600196)

## 1. Role
Mini AI Spec + test/eval support

## 2. Đóng góp cụ thể
- Viết Mini AI Spec gồm 1 trang tóm tắt: giải gì, cho ai, auto/aug, quality, risk, data flywheel
- Viết code tạo 1 con agent basic so sánh độ tương thích của câu trả lời mà Bot AI đưa ra với bộ testcases được tạo sẵn rồi cho kết quả trong phần testcase.

## 3. SPEC mạnh/yếu
- Mạnh: Phần Failure Modes nhận diện đúng rủi ro tài xế mô tả mơ hồ và đưa ra giải pháp hỏi lại (follow-up).
- Yếu: Phần ROI còn sơ sài, 3 kịch bản chỉ khác nhau về số lượng user mà chưa tách biệt rõ các giả định thực tế.

## 4. Đóng góp khác
- Hỗ trợ demo + đánh giá khả năng của Bot AI so với các mô hình LLM khác. 

## 5. Điều học được
Trước Hackathon, nghĩ AI là về Engineering (kỹ thuật). Sau Hackathon, hiểu AI là về Product Trust (niềm tin sản phẩm) — xây dựng một hệ thống biết nói 'không' khi không chắc chắn quan trọng hơn một hệ thống cố gắng trả lời mọi thứ

## 6. Nếu làm lại
Nâng cấp quy trình đánh giá (Eval Pipeline)
Thay vì chỉ dừng lại ở script eval_agent.py cơ bản, nên triển khai:

- Chạy Eval song song với Dev: Mỗi khi đồng đội thay đổi code trong retrieval_advanced.py hay agent_graph_v4.py, script eval phải tự động chạy lại trên 100 câu mẫu để so sánh chỉ số delta (biến động tăng/giảm) ngay lập tức.

- Đo lường Latency chi tiết: Không chỉ đo tổng thời gian mà phải đo riêng độ trễ của từng node (Classify vs. Rerank) để tối ưu hóa trải nghiệm cho tài xế đang chạy ca.

## 7. AI giúp gì / AI sai gì
- **Giúp:** 
  - Cải thiện hiệu suất tra cứu: Hệ thống RAG giúp tài xế tìm kiếm thông tin từ các tài liệu PDF dài một cách tức thì bằng ngôn ngữ tự nhiên, tiết kiệm thời gian chờ đợi hotline (giảm trung bình 8 phút mỗi cuộc gọi).
  - Hỗ trợ ra quyết định (Augmentation): AI đóng vai trò là một trợ lý gợi ý, cung cấp nguồn trích dẫn trực tiếp từ tài liệu chính thức để tài xế tự xác thực, giúp họ tự tin hơn khi xử lý sự cố.
  - Tối ưu hóa quy trình kiểm thử: AI hỗ trợ việc chạy các script đánh giá tự động (eval_agent.py), giúp so sánh nhanh chóng độ tương thích giữa câu trả lời của Bot với bộ dữ liệu chuẩn (testcases) thay vì phải đối soát thủ công.
- **Sai/mislead:** 
  - Hiện tượng Hallucination về con số
  - Nhầm lẫn ngữ cảnh (Misclassify): Khi tài xế mô tả tình huống mơ hồ, AI có thể phân loại sai loại sự cố, dẫn đến việc trích dẫn sai quy trình xử lý (SOP) và khiến tài xế không thu thập đủ bằng chứng bảo vệ mình.
  - Phản hồi dựa trên dữ liệu cũ: Nếu quy trình cập nhật kiến thức (Knowledge Base) bị trễ, AI có thể dẫn dắt người dùng thực hiện theo các chính sách đã hết hạn, dẫn đến việc tài xế bị phạt oan.