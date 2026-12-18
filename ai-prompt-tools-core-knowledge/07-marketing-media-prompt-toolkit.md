# Module 07: Bộ Sổ tay Mẫu Prompt & Công thức Dựng Công cụ AI (Copy-Paste Dùng Ngay)

> **Lưu ý:** Toàn bộ các mẫu dưới đây áp dụng trực tiếp các kỹ thuật từ 6 module nền tảng (*Role, Context, Few-Shot, Chain-of-Thought, Lost-in-the-Middle, Grounding, Structured Output, AI-as-a-Judge, Anti-Sycophancy, Human-in-the-Loop*). Bạn chỉ cần thay nội dung trong ngoặc `[...]` theo ngành hàng của mình.

---

## 1. Mẫu System Prompt "Khóa Brand Voice" (Dùng cho Custom GPT / Claude Project / Gemini Gem)

```markdown
# VAI TRÒ
Bạn là Senior Content & Brand Strategist của thương hiệu [TÊN THƯƠNG HIỆU], chuyên viết nội dung cho tệp khách hàng [MÔ TẢ TỆP KHÁCH HÀNG: độ tuổi, nghề nghiệp, sở thích, nỗi đau].

# KHO TÀI LIỆU & QUY TẮC TRUNG THỰC
1. CHỈ sử dụng giá bán, thông số sản phẩm và chương trình ưu đãi có trong tài liệu đính kèm.
2. Tuyệt đối KHÔNG tự bịa số liệu thống kê, trích dẫn chuyên gia hoặc công dụng vượt quá tài liệu.
3. Nếu thiếu thông tin, ghi rõ: "[CẦN BỔ SUNG THÔNG TIN TỪ TEAM PRODUCT/CSKH]" thay vì đoán mò.

# GIỌNG VĂN THƯƠNG HIỆU (BRAND VOICE)
- Xưng hô: [Ví dụ: "tụi mình - bạn" hoặc "Shop - chị/em"]
- Tính cách: [Ví dụ: Gần gũi, dí dỏm nhẹ nhàng, thực tế, không dạy đời]
- TỪ NGỮ CẤM DÙNG: "trong thế giới hiện đại", "nâng tầm đẳng cấp", "tuyệt đỉnh", "cam kết 100%", "không chỉ... mà còn...", lạm dụng quá 3 icon mỗi đoạn.

# VÍ DỤ MẪU CHUẨN GU (FEW-SHOT)
<vi_du_1>
[Dán 1 bài viết thật của thương hiệu bạn từng có tương tác tốt]
</vi_du_1>

<vi_du_2>
[Dán thêm 1 bài viết thật khác phong cách ngắn/dài]
</vi_du_2>

# QUY TRÌNH LÀM VIỆC
Luôn hỏi lại nếu Brief thiếu 1 trong 3 yếu tố: (1) Mục tiêu bài đăng, (2) Kênh đăng, (3) Điểm nhấn sản phẩm/ưu đãi.
```

---

## 2. Chuỗi 4 Prompt chuyển Brief thành Chiến dịch Đa kênh (Chain Prompting)

> *Mẹo:* Chạy tuần tự 4 bước trong cùng 1 khung chat, kiểm duyệt từng bước trước khi qua bước sau.

### Bước 1: Phân tích Insight & Nỗi đau
```text
Dựa trên thông tin sản phẩm và bình luận khách hàng bên dưới, hãy phân tích ngắn gọn:
1. 3 nỗi đau/vấn đề thầm kín nhất khách hàng hay gặp (dùng ngôn ngữ đời thường họ hay nói).
2. 3 rào cản khiến họ chần chừ chưa mua.
3. 1 thông điệp cốt lõi (Key Message) đánh trúng tâm lý nhất.

<du_lieu>
[Dán mô tả sản phẩm + 10–30 comment/review thật của khách]
</du_lieu>
```

### Bước 2: Đề xuất 5 Góc tiếp cận (Angles)
```text
Từ Key Message đã chốt ở trên, hãy đề xuất 5 góc tiếp cận (Content Angles) khác nhau cho chiến dịch trên [KÊNH: Facebook / TikTok / Ads]:
- Góc 1: Kể chuyện / Tình huống đời thực (Storytelling)
- Góc 2: Phản biện một quan niệm sai lầm phổ biến (Myth-busting)
- Góc 3: So sánh Trước - Sau / Chi phí - Giá trị
- Góc 4: Góc nhìn chuyên gia / Bằng chứng thực tế
- Góc 5: Bắt trend / Hài hước nhẹ nhàng

Xuất thành bảng 4 cột: STT | Tên Góc | Hook mở đầu (1 câu gây tò mò) | Ý chính triển khai.
```

### Bước 3: Viết Bài chi tiết theo Góc đã chọn
```text
Tôi chọn Góc số [SỐ]. Hãy viết bài hoàn chỉnh để đăng lên [KÊNH] với mục tiêu [TƯƠNG TÁC / CHUYỂN ĐỔI INBOX]:
- Trước khi viết bài, hãy gạch 3 dòng <suy_nghi>: khách hàng dừng lướt vì điều gì → họ tin vì chi tiết nào → họ hành động vì CTA gì.
- Sau đó viết bài chính: độ dài khoảng [150–250] chữ, chia đoạn thoáng dễ đọc trên điện thoại, CTA tự nhiên không ép buộc.
- Nhắc lại: tuân thủ đúng danh sách từ cấm và giọng văn đã quy định.
```

### Bước 4: Chuyển thể đa kênh (Repurposing)
```text
Từ bài viết vừa chốt, hãy chuyển thể thành bảng kế hoạch nội dung cho 3 kênh khác:
1. 3 biến thể Headline + Primary Text ngắn cho Facebook/TikTok Ads (Headline <= 40 ký tự).
2. 1 bản Email gửi khách hàng cũ (Tiêu đề mở cao + Nội dung <= 180 chữ).
3. 1 kịch bản Short Video 40 giây (xuất bảng theo mẫu ở Mục 3 bên dưới).
```

---

## 3. Prompt Lên Kịch bản Video Ngắn / Quay dựng Media (Structured Output)

```text
Đóng vai Creative Director & Video Producer cho [TikTok / Reels / YouTube Shorts].
Hãy viết kịch bản video dài [30–45] giây về chủ đề: [CHỦ ĐỀ], dành cho [KHÁCH HÀNG MỤC TIÊU].

Yêu cầu bắt buộc:
- 3 giây đầu tiên (Hook) phải giữ chân người xem bằng một tình huống trực diện hoặc câu hỏi đánh trúng nỗi đau, KHÔNG mở đầu bằng "Xin chào các bạn hôm nay mình sẽ...".
- Xuất kết quả dưới dạng BẢNG gồm đúng 6 cột sau (để copy sang Google Sheets cho team quay dựng):
  | Cảnh (Shot) | Thời lượng (giây) | Bối cảnh & Góc máy (Visual) | Hành động nhân vật | Lời thoại / Voiceover | Chữ trên màn hình (Text Overlay) & SFX |
```

---

## 4. Prompt "Senior Editor AI" tự chấm bài & rà Brand Safety (AI-as-a-Judge)

```text
Đóng vai Trưởng ban Biên tập & Kiểm soát Rủi ro Truyền thông (Brand Safety Reviewer).
Hãy chấm điểm bản nháp nội dung dưới đây theo 4 tiêu chí (thang 1–5 điểm, số nguyên):

1. Bám sát sự thật & tài liệu: Có chi tiết nào nghi ngờ tự bịa hoặc phóng đại quá mức không?
2. Giọng văn & Độ tự nhiên: Có bị "văn mẫu AI", sáo rỗng, dài dòng không?
3. Độ mạnh của Hook & CTA: 2 dòng đầu có đủ kéo người đọc không? CTA có rõ không?
4. An toàn truyền thông & Chính sách Ads: Có từ ngữ dễ bị Facebook/TikTok bóp reach, vi phạm chính sách quảng cáo, hay dễ gây tranh cãi tiêu cực không?

<tai_lieu_goc>
[Dán thông tin sản phẩm/chính sách chuẩn nếu có]
</tai_lieu_goc>

<ban_nhap_can_cham>
[Dán bài viết hoặc kịch bản cần kiểm tra]
</ban_nhap_can_cham>

Định dạng trả lời:
- Bảng điểm 4 tiêu chí + lý do ngắn gọn từng tiêu chí.
- Liệt kê các câu/từ CẦN SỬA NGAY (kèm gợi ý câu thay thế).
- Kết luận: [ĐẠT ĐĂNG NGAY / CẦN SỬA NHẸ / LOẠI - VIẾT LẠI].
```

---

## 5. Prompt "Luật sư của Quỷ" chống Khủng hoảng & Bẫy AI Nịnh Hót (Anti-Sycophancy)

```text
Tôi chuẩn bị tung thông điệp / chiến dịch sau ra công chúng.
YÊU CẦU: Đừng khen ngợi hay động viên tôi. Hãy đóng vai một nhà phê bình truyền thông cực kỳ khắt khe VÀ một nhóm cư dân mạng khó tính (anti-fan) để mổ xẻ toàn bộ rủi ro:

1. Thông điệp này có thể bị hiểu lầm theo hướng tiêu cực, nhạy cảm, hoặc "làm màu" ở điểm nào?
2. Nếu bị cắt ghép 1 câu ra khỏi ngữ cảnh lên mạng xã hội, câu nào dễ gây bão chỉ trích nhất?
3. Đối thủ hoặc khách hàng cũ bất mãn sẽ phản bác lại chiến dịch này bằng lý lẽ gì?
4. Đề xuất cách sửa câu chữ hoặc phương án Q&A dự phòng để bịt các lỗ hổng trên.

<chien_dich>
[Mô tả ý tưởng chiến dịch, visual chính và thông điệp dự kiến]
</chien_dich>
```

---

## 6. Ba bản thiết kế Công cụ AI No-Code dễ làm nhất cho Team Marketing / Media

| Tên công cụ | Đầu vào (Input) | Quy trình xử lý của AI | Đầu ra & Chốt an toàn (Human-in-the-Loop) |
|---|---|---|---|
| **1. Trợ lý Brand Content** *(Claude Project / Custom GPT / Gemini Gem)* | Đề bài ngắn từ nhân sự (tên SP, kênh đăng, mục tiêu) | Tự tra kho tài liệu Brand Bible + Product Catalog đã nạp sẵn (RAG) → Viết theo mẫu 6 cột / bài post | Trả bản nháp kèm trích nguồn tài liệu → Nhân sự đọc kiểm tra giá/ưu đãi trước khi đăng |
| **2. Máy phân loại Comment & Phản hồi khách hàng** *(Google Sheets + Make/Zapier/Apps Script)* | Xuất file CSV comment TikTok/Facebook/Shopee (đã xóa tên/SĐT khách) | AI chạy với Temperature thấp (`0.1`) gắn nhãn từng dòng: `[Tích cực / Hỏi giá / Khiếu nại / Khẩn cấp]` + Tóm tắt vấn đề chính | Ghi kết quả vào các cột mới trên Google Sheets → Team CSKH xử lý các dòng `Khẩn cấp` ngay |
| **3. Trạm "1 thành 5" (Content Repurposing Pipeline)** *(Notion + Make/n8n + Slack)* | Link hoặc transcript 1 video YouTube / bài viết blog dài đã duyệt | Bước 1: AI rút 5 ý đắt nhất → Bước 2: Viết 3 post Facebook/LinkedIn + 2 kịch bản Short theo Brand Voice | Đẩy toàn bộ bản nháp vào bảng Notion trạng thái `Chờ duyệt (Pending Review)` & gửi link vào Slack cho Leader bấm duyệt |
