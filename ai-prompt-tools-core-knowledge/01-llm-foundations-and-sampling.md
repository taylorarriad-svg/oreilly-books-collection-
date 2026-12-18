# Module 01: Hiểu đúng bản chất AI (không cần biết code) để điều khiển AI không "ngáo"

> **Nguồn sách gốc (dành cho người muốn đào sâu thêm):**
> - [Hands-On-Large-Language-Models.pdf](../Data-Science-and-AI/LLMs/Hands-On-Large-Language-Models.pdf) — Chapter 1–2 (tr. 23–115)
> - [AI Engineering.pdf](../Data-Science-and-AI/AI/AI%20Engineering.pdf) — Chapter 1–2 (tr. 25–136)

---

## 1. AI thực chất đang làm gì khi viết bài cho bạn?

Nhiều người mới dùng ChatGPT, Claude hay Gemini thường nghĩ AI giống như "Google biết nói" hoặc một nhân sự đang tra cứu dữ liệu thật. Thực tế không phải vậy:

- **AI (LLM — Mô hình ngôn ngữ lớn)** được huấn luyện để **đoán từ (token) tiếp theo có xác suất hợp lý nhất** dựa trên hàng tỷ văn bản đã đọc (*Hands-On LLMs*, tr. 45–53; *AI Engineering*, tr. 112–115).
- Vì mục tiêu gốc của nó là **"viết sao cho xuôi tai, hợp văn phong"**, chứ không phải **"kiểm tra sự thật tuyệt đối"**, nên xảy ra 2 hiện tượng quen thuộc với dân Marketing & Media:
  1. **Ảo giác (Hallucination):** AI viết cực kỳ trôi chảy và tự tin, nhưng lại **tự bịa ra số liệu nghiên cứu thị trường, tên trích dẫn chuyên gia, hoặc tính năng sản phẩm không có thật** (*AI Engineering*, tr. 129–135).
  2. **Không nhất quán (Inconsistency):** Cùng một brief, hỏi buổi sáng ra kịch bản kiểu A, hỏi lại buổi chiều ra kiểu B.

> **Tư duy đúng khi làm việc với AI:** Hãy coi AI như **một cộng tác viên viết cực nhanh, kiến thức rộng nhưng hay "chém gió" nếu không được đưa tài liệu thật**. Bạn giữ vai trò **Creative Director / Biên tập viên** kiểm soát hướng đi và sự thật.

---

## 2. Token & Context Window: "Trí nhớ ngắn hạn" của AI

Khi bạn chat với AI, AI không đếm theo "số chữ", mà cắt văn bản thành từng mảnh nhỏ gọi là **Token** (*Hands-On LLMs*, tr. 68–91):
- 1 từ tiếng Anh ngắn $\approx 1$ token, nhưng **tiếng Việt có dấu thường tốn nhiều token hơn** (khoảng 1.5–2.5 token cho 1 từ).
- **Context Window (Cửa sổ ngữ cảnh):** Là "số trang giấy tối đa" AI có thể nhớ cùng lúc trong **một cuộc hội thoại** (bao gồm cả System Prompt + tài liệu bạn tải lên + lịch sử bạn đã chat + câu trả lời AI vừa viết).

### Vì sao điều này quan trọng với dân Marketing / Media?
1. **Chat càng dài, AI càng "lú":** Khi bạn sửa qua sửa lại 30 lượt trong một khung chat (từ viết bài Facebook sang đổi ý làm kịch bản TikTok, rồi lại quay sang sửa email), khung nhớ đầy rác cũ khiến AI quên mất Brand Guidelines bạn gửi lúc đầu.
   - *Cách xử lý:* **Mỗi chiến dịch / mỗi dạng nội dung nên mở một đoạn chat mới sạch sẽ.**
2. **Vì sao AI hay đếm sai số chữ / ký tự hoặc tính nhẩm ngân sách sai?**
   - Vì AI nhìn văn bản dưới dạng mảnh token chứ không đếm từng chữ cái (*Hands-On LLMs*, tr. 75–91). Do đó nếu cần đếm chính xác 150 ký tự cho Google Ads headline hay cộng trừ bảng ngân sách Media, đừng tin hoàn toàn vào khả năng nhẩm của AI — hãy kiểm tra lại hoặc nối AI với Google Sheets / công cụ tính toán.

---

## 3. Temperature (Mức độ sáng tạo): Chỉnh "độ bay" theo từng việc

Trong các công cụ AI (hoặc khi dựng automation như Make/Zapier/n8n/API), bạn sẽ gặp thông số **Temperature** (thường từ `0.0` đến `1.0` hoặc `2.0`). Đây là nút vặn quyết định AI nên **chọn từ an toàn nhất** hay **thử các từ mới mẻ hơn** (*AI Engineering*, tr. 114–120):

| Mức Temperature | Hành vi của AI | Dùng cho việc gì trong Marketing & Media? |
|---|---|---|
| **Thấp (`0.0 – 0.3`)** | Nhất quán, bám sát tài liệu, ít sáng tạo lung tung | - Tóm tắt brief khách hàng, biên bản họp<br>- Phân loại comment tích cực / tiêu cực / khiếu nại<br>- Trích xuất thông tin vào bảng Excel / Google Sheets<br>- Kiểm tra lỗi chính tả, kiểm tra bài có vi phạm chính sách quảng cáo không |
| **Trung bình (`0.4 – 0.6`)** | Cân bằng giữa tự nhiên và bám sườn | - Viết bài PR, thông cáo báo chí, email CSKH<br>- Viết bài blog SEO, bài chia sẻ kiến thức chuyên môn<br>- Chuyển thể nội dung (repurpose) từ video sang bài viết LinkedIn/Facebook |
| **Cao (`0.7 – 0.9`)** | Bay bổng, đa dạng góc nhìn, nhiều ý tưởng bất ngờ | - Brainstorm 20–30 **Hook TikTok/Reels** mở đầu 3 giây<br>- Sáng tạo slogan, tagline, tên chiến dịch<br>- Nghĩ concept TVC, angle quảng cáo mới để chạy A/B test |

> **Mẹo dùng nhanh trên ChatGPT/Claude/Gemini bản web (khi không thấy nút chỉnh Temperature):** Bạn có thể mô phỏng bằng câu chữ trong prompt — ví dụ: *"Chỉ trả lời dựa trên dữ liệu, diễn đạt trực diện, không sáng tạo thêm"* (tương đương Temperature thấp) hoặc *"Hãy đưa ra 10 góc tiếp cận táo bạo, khác biệt hoàn toàn với lối mòn thông thường"* (tương đương Temperature cao).

---

## 4. Structured Outputs: Ép AI trả ra bảng biểu / mẫu chuẩn để dùng ngay

Mặc định AI thích viết văn xuôi dài dòng (*Hands-On LLMs*, tr. 270–278; *AI Engineering*, tr. 123–129). Để tiết kiệm công sức copy-paste sang **Google Sheets, Notion, Canva hay file kịch bản quay dựng**, hãy luôn khóa định dạng đầu ra (**Structured Output**):

- **Ví dụ cho Media / Video Producer:** Yêu cầu xuất đúng bảng 5 cột:
  `Cảnh (Shot) | Thời lượng | Hình ảnh / Góc máy (Visual) | Lời bình (Voiceover) | Chữ trên màn hình (Text Overlay)`
- **Ví dụ cho Social / Ads:** Yêu cầu xuất bảng `Góc tiếp cận | Headline (<40 ký tự) | Primary Text | CTA` để copy thẳng sang Google Sheets.
- **Ví dụ nếu dùng công cụ automation (Make/Zapier/n8n):** Yêu cầu AI trả về **JSON** chuẩn theo mẫu có sẵn để bước sau tự động điền vào Notion hoặc gửi thông báo qua Slack.

---

## 5. Phân công đúng: Việc nào giao AI, việc nào con người phải giữ?

Dựa trên bản chất xác suất của AI (*AI Engineering*, tr. 40–58, 129–135):

| AI làm rất tốt (Nên giao AI) | Con người phải giữ (Không giao phó 100%) |
|---|---|
| Đề xuất 20 ý tưởng / hook / góc nhìn trong 30 giây | Chọn góc nào chạm đúng văn hóa & insight thật của khách hàng Việt Nam |
| Viết bản nháp đầu tiên (First Draft) từ dàn ý có sẵn | Chỉnh lại chất "người", cảm xúc, ẩn ý tinh tế & văn phong thương hiệu |
| Tóm tắt hàng trăm bình luận / đánh giá khách hàng | Quyết định chiến lược định vị thương hiệu & thông điệp nhạy cảm |
| Đổi định dạng (1 bài blog → 5 post Facebook + 1 kịch bản ngắn) | Kiểm chứng 100% giá bán, ngày khuyến mãi, thông số kỹ thuật, dẫn chứng |
| Rà soát câu từ dễ gây hiểu nhầm trước khi đăng | Bấm nút **Đăng bài / Chạy quảng cáo / Gửi email hàng loạt** |
