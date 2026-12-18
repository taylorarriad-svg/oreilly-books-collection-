# Module 04: Xây dựng Công cụ AI & Tự động hóa Không cần Code

> **Nguồn sách gốc:**
> - [AI Engineering.pdf](../Data-Science-and-AI/AI/AI%20Engineering.pdf) — Chapter 6 (*Agents & Tools*, tr. 299–324)
> - [Hands-On-Large-Language-Models.pdf](../Data-Science-and-AI/LLMs/Hands-On-Large-Language-Models.pdf) — Chapter 7 (*Chains & Agents*, tr. 280–315)

---

## 1. "Xây dựng công cụ với AI" nghĩa là gì với người không viết code?

Trong *Hands-On LLMs* (Ch. 7) và *AI Engineering* (Ch. 6), xây công cụ AI không chỉ là chat qua lại thủ công từng câu, mà là **đóng gói quy trình lặp đi lặp lại thành một trợ lý hoặc dây chuyền tự động**. Người làm Marketing & Media có thể tiếp cận theo **3 cấp độ** từ dễ đến nâng cao:

### Cấp độ 1: Trợ lý chuyên biệt (Custom Assistant — Làm trong 15 phút)
- Dùng **ChatGPT Custom GPTs**, **Claude Projects**, hoặc **Gemini Gems**.
- Bạn nạp sẵn: **System Prompt chuẩn + File Brand Guidelines + 3 bài viết mẫu**.
- *Thành phẩm:* Một "nhân sự ảo" chuyên biệt (ví dụ: *Trợ lý viết kịch bản TikTok đúng gu Brand A*, *Trợ lý kiểm tra chính tả & Brand Safety*). Cả team chỉ cần vào dùng, không cần nhớ prompt dài.

### Cấp độ 2: Dây chuyền tự động cố định (Chains / Workflows — No-Code)
- Dùng **Make.com**, **Zapier**, hoặc **n8n** kết nối với **Google Sheets / Notion / Slack / Email**.
- Bạn quy định sẵn từng bước cố định:
  `Nhận bài viết dài trong Notion → AI Bước 1 tóm tắt ý chính → AI Bước 2 tạo 3 caption Facebook + 1 kịch bản ngắn → Lưu lại vào Google Sheets chờ người duyệt`.
- *Ưu điểm:* Ổn định, dễ kiểm soát chi phí, ít lỗi vặt.

### Cấp độ 3: AI Agent (Trợ lý biết tự dùng công cụ)
- Khác với Chain (đi theo đường ray cố định), **Agent** là hệ thống để AI **tự suy nghĩ và chọn công cụ nào cần dùng** qua vòng lặp **ReAct (Suy nghĩ → Hành động → Quan sát kết quả)** (*Hands-On LLMs*, tr. 306–314; *AI Engineering*, tr. 300–322).
- *Ví dụ:* Bạn giao mục tiêu *"Nghiên cứu 3 đối thủ vừa chạy chiến dịch gì tuần qua và lập bảng so sánh thông điệp"* → Agent tự biết gọi công cụ Tìm kiếm Web → Đọc nội dung trang → Tóm tắt → Xuất bảng vào Notion.

---

## 2. Quy tắc Vàng khi cấp quyền cho Công cụ AI: "Chỉ Đọc" vs. "Được Ghi / Đăng"

*AI Engineering* (tr. 302–305) phân loại công cụ AI dùng thành 2 nhóm hoàn toàn khác nhau về mức độ rủi ro:

| Loại quyền công cụ | Ví dụ trong Marketing & Media | Mức độ an toàn & Quy tắc áp dụng |
|---|---|---|
| **Read-Only (Chỉ đọc & Tổng hợp)** | Tìm kiếm tin tức/trend, đọc file PDF, kéo comment về phân loại, tra số liệu từ Google Analytics/Sheets | **An toàn cao.** AI không làm hỏng dữ liệu thật. Chỉ cần kiểm tra tính xác thực trước khi ra quyết định. |
| **Write Actions (Tác động ra bên ngoài)** | Bấm đăng bài lên Fanpage/TikTok, gửi email hàng loạt cho 10.000 khách, sửa giá bán, tăng/tắt ngân sách Ads | **Rủi ro CỰC CAO.** Nếu AI hiểu nhầm hoặc bị lỗi giữa chừng, hậu quả là khủng hoảng truyền thông hoặc cháy tiền quảng cáo. |

> **Nguyên tắc bắt buộc (Human-in-the-Loop):** Với mọi công cụ có hành động **Write (Đăng / Gửi / Chi tiền)**, **CHỈ cho AI làm đến bước tạo Bản nháp (Draft) hoặc gửi thông báo vào Slack/Google Sheets chờ người thật bấm Duyệt (Approve)**.

---

## 3. Vì sao dây chuyền càng dài càng dễ hỏng? (*Compound Mistakes*)

Một sự thật rất quan trọng trong *AI Engineering* (tr. 302): **sai sót của AI bị nhân lên theo số bước**.
- Giả sử mỗi bước AI làm đúng **95%** (rất cao):
  - Quy trình **3 bước**: xác suất đúng cả dây chuyền là $0.95^3 \approx \mathbf{86\%}$.
  - Quy trình **10 bước** tự động hoàn toàn không có người kiểm: xác suất đúng tụt xuống chỉ còn $0.95^{10} \approx \mathbf{60\%}$ (gần một nửa số lần chạy sẽ bị lỗi ở đâu đó!).

**Bài học thiết kế công cụ cho người mới:**
- Bắt đầu bằng **Chain ngắn 2–4 bước**, mỗi bước làm 1 việc thật gọn.
- Khi nào Chain ngắn chạy ổn mới cân nhắc nâng lên Agent tự chủ.

---

## 4. Ba lỗi thường gặp nhất khi dựng Công cụ AI Marketing & Cách xử lý

Dựa trên phân loại *Agent Failure Modes* (*AI Engineering*, tr. 322–324):

1. **Lỗi đi lệch mục tiêu / sai Brief (Planning & Goal Failure):**
   - *Biểu hiện:* Công cụ viết bài rất hay nhưng quên chèn link CTA, sai đối tượng mục tiêu, hoặc vượt quá giới hạn ký tự của nền tảng.
   - *Cách sửa:* Siết lại System Prompt, đưa định dạng đầu ra dạng bảng/JSON có kiểm tra độ dài, và thêm 1 bước AI tự rà lại checklist trước khi xuất kết quả.
2. **Lỗi kết nối & thiếu dữ liệu công cụ (Tool Failure):**
   - *Biểu hiện:* Workflow trên Make/Zapier bị đứt kết nối Google Sheets, AI không truy cập được link web bị chặn, hoặc thiếu công cụ xem ảnh/video nên đoán mò nội dung ảnh.
   - *Cách sửa:* Kiểm tra riêng từng bước kết nối; lưu log kết quả thô ở từng bước để biết hỏng ở khâu lấy dữ liệu hay khâu AI viết.
3. **Lỗi tốn chi phí & chạy lặp vô tận (Efficiency Failure):**
   - *Biểu hiện:* Bật tự động quét 5.000 comment bằng model đắt nhất, hoặc Agent tự sửa đi sửa lại 20 vòng làm hết sạch credit API trong 1 đêm.
   - *Cách sửa:* Dùng **model rẻ/nhanh** cho việc phân loại/tóm tắt hàng loạt; luôn đặt **giới hạn số bước tối đa (Max Steps)** và **giới hạn ngân sách API hằng tháng (Hard Spend Limit)** ngay trên tài khoản nhà cung cấp.
