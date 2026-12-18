# Module 06: Đưa AI vào Quy trình Team Marketing & Vận hành Bền vững

> **Nguồn sách gốc:**
> - [AI Engineering.pdf](../Data-Science-and-AI/AI/AI%20Engineering.pdf) — Chapter 9 (*Inference Optimization*, tr. 429–472) & Chapter 10 (*AI Engineering Architecture & User Feedback*, tr. 473–518)
> - [Mastering-API-Architecture-Design-Operate-and-Evolve-API-Based-Systems.pdf](../Data-Science-and-AI/System-Architecture/Mastering-API-Architecture-Design-Operate-and-Evolve-API-Based-Systems.pdf) — Parts I–III (*API Design, Gateways & Security*)
> - [Practical-MLOps-Operationalizing-Machine-Learning-Models.pdf](../Data-Science-and-AI/MLOps/Practical-MLOps-Operationalizing-Machine-Learning-Models.pdf) — Chapter 6 (*Monitoring & Logging*, tr. 181–206) & Chapter 11 (*CLI Tools & Microservices*, tr. 337–366)

---

## 1. Lộ trình 5 bước nâng cấp AI trong Team Marketing / Media

Áp dụng mô hình kiến trúc 5 bước từ *AI Engineering* (tr. 473–489) vào môi trường agency hoặc in-house marketing team:

| Giai đoạn | Team Marketing làm gì cụ thể? | Giá trị mang lại |
|---|---|---|
| **Bước 1: Nạp Ngữ cảnh chung** | Xây dựng Kho tài liệu Thương hiệu dùng chung (Claude Project / Custom GPT / NotebookLM) | Nhân sự mới vào làm vẫn viết đúng Brand Voice và thông số ngay ngày đầu |
| **Bước 2: Đặt Hàng rào An toàn (Guardrails)** | Đặt luật che thông tin mật (PII/khách hàng) trước khi gửi AI + bộ prompt kiểm tra chính sách Ads/Brand Safety trước khi đăng | Tránh lộ dữ liệu mật, giảm rủi ro khóa tài khoản quảng cáo & khủng hoảng PR |
| **Bước 3: Phân luồng đúng Model (Router)** | Chia rõ: việc nặng/sáng tạo dùng model cao cấp; việc lọc/tóm tắt hàng loạt dùng model nhanh/rẻ | Giảm 50–70% chi phí và thời gian chờ mà không giảm chất lượng đầu ra |
| **Bước 4: Tái sử dụng & Lưu mẫu (Caching)** | Lưu lại các câu trả lời FAQ chuẩn, thư viện Prompt đã kiểm chứng và Template bảng biểu dùng chung | Không mất công nhắc lại quy tắc cũ; tốc độ ra sản phẩm tăng gấp nhiều lần |
| **Bước 5: Tự động hóa có Kiểm duyệt** | Nối Make/Zapier/n8n để AI tự thu thập dữ liệu, tạo bản nháp hàng loạt đẩy vào Notion/Sheets chờ Leader duyệt | Giải phóng 60–80% thao tác tay lặp lại nhưng vẫn giữ 100% quyền kiểm soát |

---

## 2. Đo lường hiệu quả thật & Tránh "AI tụt phong độ ngầm"

*AI Engineering* (tr. 489–498) nhắc nhở hai điểm cực quan trọng khi vận hành lâu dài:

### 4 chỉ số đo hiệu quả thực tế cho Team (không cần kỹ thuật phức tạp)
1. **Thời gian tiết kiệm được / tuần:** Trước đây viết 1 kế hoạch/bộ post mất 4 giờ, nay còn 1 giờ.
2. **Tỷ lệ phải sửa lại nặng tay (Rewrite Rate):** Nếu AI viết ra mà team phải sửa quá 50% chữ thì tức là Prompt hoặc Tài liệu nguồn đang có vấn đề (xem lại Module 02 & 03).
3. **Chi phí AI hằng tháng / đầu ra:** So sánh tiền thuê tool/API với giá trị tiết kiệm được.
4. **Hiệu quả kênh thật (Real Channel Metrics):** Cuối cùng bài AI hỗ trợ viết có tăng CTR, tỷ lệ xem hết 3 giây (hook rate), hay tỷ lệ mở email không?

### Cảnh giác "Provider Update" (Model đổi ngầm)
Đôi khi các hãng AI cập nhật phiên bản model mới phía sau cùng một tên gọi (*AI Engineering*, tr. 496), khiến prompt hôm qua chạy rất hay nhưng hôm nay bỗng viết dài dòng hoặc lệch giọng.
- **Cách phòng:** Lưu giữ 5–10 mẫu test chuẩn trong Notion; mỗi tháng hoặc khi thấy AI "lạ lạ", chạy test lại để chỉnh kịp System Prompt.

---

## 3. Vòng lặp Feedback & Bẫy "AI Nịnh Hót" (*Sycophancy*)

Trong *AI Engineering* (tr. 498–516), cách hệ thống AI thông minh lên theo thời gian phụ thuộc vào **User Feedback**:
- **Cách biến sửa lỗi hằng ngày thành tài sản team:** Mỗi khi Leader/Client sửa một bản nháp của AI (ví dụ: *"Đừng xưng 'quý khách', hãy xưng 'bạn'"* hoặc *"Không dùng từ 'cam kết tuyệt đối'"*), đừng chỉ sửa tay cho xong — hãy cập nhật ngay quy tắc đó vào **System Prompt / File Brand Voice**. Sau 1 tháng, trợ lý AI sẽ hiểu gu sếp/khách hàng cực chuẩn.
- **Cẩn thận bẫy "Nịnh hót" (*Sycophancy* — tr. 516):** Vì được huấn luyện để làm hài lòng người dùng, nếu bạn hỏi *"Ý tưởng chiến dịch này của anh có hay không?"*, AI gần như luôn khen *"Tuyệt vời, rất sáng tạo!"* ngay cả khi ý tưởng đó có lỗ hổng truyền thông lớn.
  - **Cách khắc phục:** Khi cần phản biện chiến dịch hoặc xử lý khủng hoảng PR, hãy dùng prompt **"Luật sư của quỷ" (Devil's Advocate)** ép AI tìm ra mọi điểm yếu, rủi ro bị ném đá, và góc nhìn trái chiều của anti-fan.

---

## 4. Khi nào cần nhờ IT/Dev làm Tool riêng & Cách viết "Đề bài 1 trang"

Khi quy trình No-Code của team đã chạy hiệu quả và cần nâng cấp lên công cụ nội bộ (ví dụ: kết nối trực tiếp vào CRM công ty, hệ thống quản lý kho, hoặc xử lý hàng chục nghìn bình luận/ngày có phân quyền nhân viên — các nguyên tắc về *API Gateway, Bảo mật, Logging* trong *Mastering API Architecture* và *Practical MLOps*, Ch. 6 & 11), bạn **không cần tự code**, mà chỉ cần giao cho team kỹ thuật một **Bản đặc tả 1 trang (1-Page Tool Spec)** rõ ràng gồm 5 mục:

1. **Đầu vào (Input):** Dữ liệu lấy từ đâu (Google Sheets, Webhook Facebook, file CSV) và có chứa dữ liệu nhạy cảm cần ẩn trước khi gửi AI không?
2. **Kho tri thức & Prompt (Logic):** Dùng file tài liệu nào, System Prompt phiên bản mấy?
3. **Đầu ra mong muốn (Output Schema):** Trả về những cột nào, định dạng JSON/Bảng gì?
4. **Giới hạn an toàn (Guardrails & Human Approval):** Việc nào tự chạy, việc nào bắt buộc dừng lại chờ người bấm Duyệt? Giới hạn ngân sách API tối đa/tháng là bao nhiêu?
5. **Nhật ký kiểm tra (Logging):** Lưu lại `Input + Bản nháp AI + Người duyệt + Chi phí` để dễ rà soát khi có sự cố.
