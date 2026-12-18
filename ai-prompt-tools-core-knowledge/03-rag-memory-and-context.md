# Module 03: Nạp "Não Thương Hiệu" (Brand Knowledge Base / RAG) & Quản lý Bộ nhớ

> **Nguồn sách gốc:**
> - [AI Engineering.pdf](../Data-Science-and-AI/AI/AI%20Engineering.pdf) — Chapter 6 (*RAG*, tr. 277–298; *Memory*, tr. 324–329)
> - [Hands-On-Large-Language-Models.pdf](../Data-Science-and-AI/LLMs/Hands-On-Large-Language-Models.pdf) — Chapter 7 (*Memory*, tr. 293–306) & Chapter 8 (*Semantic Search & RAG*, tr. 316–359)

---

## 1. RAG là gì? Hiểu qua hình ảnh "Tủ hồ sơ thương hiệu"

Khi bạn hỏi một AI thông thường: *"Chính sách bảo hành gói VIP bên mình là gì?"*, AI sẽ đoán mò hoặc bịa ra vì nó **không biết dữ liệu nội bộ công ty bạn**.

**RAG (Retrieval-Augmented Generation)** hiểu đơn giản là gắn cho AI một **"tủ hồ sơ thương hiệu"** và bắt AI thực hiện 2 bước (*AI Engineering*, tr. 280; *Hands-On LLMs*, tr. 349):
1. **Bước 1 — Tra cứu (Retrieve):** Khi nhận yêu cầu viết bài/trả lời khách, AI lục đúng trang tài liệu liên quan trong tủ hồ sơ (Brand Guidelines, Bảng giá, Spec sản phẩm, FAQ).
2. **Bước 2 — Viết dựa trên bằng chứng (Grounded Generation):** AI chỉ dùng thông tin vừa tìm thấy để viết câu trả lời.

### Công cụ thực tế nào cho phép người không biết code dùng RAG ngay?
Bạn **không cần tự lập trình** Vector Database. Các công cụ phổ biến đã làm sẵn phần này cho bạn:
- **Google NotebookLM:** Cực mạnh để nạp cả chục file PDF/Docs/YouTube/Web (báo cáo thị trường, hồ sơ dự án) và hỏi-đáp có trích dẫn từng trang nguồn.
- **Claude Projects / ChatGPT Custom GPTs / Gemini Gems:** Tải sẵn bộ *Brand Bible + Product Catalog + Tone of Voice* làm "bộ não dùng chung" cho cả team Marketing.

---

## 2. Khi nào dán thẳng vào khung chat, khi nào dùng Kho kiến thức (RAG)?

Dựa trên nguyên tắc từ *AI Engineering* (tr. 280):

| Tình huống | Cách làm nên chọn | Lý do |
|---|---|---|
| Dữ liệu ngắn–vừa (1 bản brief 2–10 trang, 1 kịch bản mẫu, 1 bài viết cần sửa) | **Dán thẳng vào khung chat** | Nhanh nhất, AI đọc trọn vẹn toàn bộ văn bản không sợ tìm thiếu đoạn |
| Kho tài liệu lớn, nhiều file (Brand Guidelines + 50 SKU sản phẩm + FAQ + Lịch sử chiến dịch) | **Nạp vào Kho kiến thức (RAG)** (Custom GPT / Claude Project / NotebookLM) | Không phải copy-paste lại mỗi ngày; AI tự nhặt đúng thông tin sản phẩm đang cần |
| Số liệu thay đổi hằng tuần (giá, tồn kho, chương trình flash sale) | **RAG kết hợp cập nhật file định kỳ** (hoặc nối Google Sheets qua công cụ tự động) | Chỉ cần cập nhật file nguồn, AI tự động lấy thông tin mới nhất |

---

## 3. Bí quyết "dọn tủ hồ sơ" để AI tìm đúng và không trích sai

*AI Engineering* (tr. 291–299) nhấn mạnh: **khi AI trả lời sai trên tài liệu của bạn, 80% lỗi là do tài liệu đầu vào lộn xộn**, chứ không phải do AI dốt. Người làm Marketing/Media chỉ cần chuẩn hóa tài liệu theo 5 mẹo không cần code sau:

1. **Tách nhỏ file theo chủ đề (Chunking thông minh):**
   - Thay vì gộp chung *Giới thiệu công ty + Bảng giá + Chính sách đổi trả + Quy định hình ảnh* vào 1 file PDF 120 trang, hãy tách thành các file gọn: `01_Brand_Voice.md`, `02_Danh_Muc_San_Pham.md`, `03_Chinh_Sach_Khuyen_Mai_Q4.md`.
2. **Viết tiêu đề rõ ràng & có ngữ cảnh:**
   - Dùng Heading (`#`, `##`, hoặc Heading 1/2 trong Word/Google Docs) rõ ràng. Trong bảng biểu, lặp lại tên sản phẩm ở đầu đoạn để khi AI trích 1 đoạn nhỏ vẫn hiểu đang nói về sản phẩm nào (*Contextual Retrieval*, *AI Engineering*, tr. 295).
3. **Tránh PDF dạng ảnh scan / slide nặng đồ họa không chọn được chữ:**
   - Nếu xuất từ Canva/Illustrator thành PDF dạng ảnh phẳng, nhiều hệ thống AI đọc rất kém hoặc bỏ sót chữ. Hãy xuất bản text sạch (Google Docs, Word, Markdown, hoặc PDF có lớp text chuẩn).
4. **Đánh dấu ngày hiệu lực & Xóa bản cũ:**
   - Luôn ghi rõ ở đầu file: `Cập nhật lần cuối: 12/2026 — Áp dụng cho Chiến dịch Tết 2027`. Xóa hoặc chuyển các file khuyến mãi hết hạn ra khỏi thư mục AI dùng để tránh AI bốc nhầm giá cũ đăng lên fanpage!
5. **Dữ liệu dạng bảng giá phức tạp → Dùng bảng sạch hoặc Google Sheets:**
   - File Excel nhiều ô gộp (merged cells) làm AI đọc lệch cột. Hãy làm bảng phẳng (mỗi cột 1 tiêu đề rõ ràng, mỗi dòng 1 sản phẩm).

---

## 4. Ép AI "nói có sách, mách có chứng" (Chống bịa đặt khi dùng RAG)

Để AI không lấy kiến thức ngoài lề trộn vào thông tin thương hiệu của bạn, hãy thêm 2 câu khóa này vào System Prompt của Custom GPT / Gem / Project (*AI Engineering*, tr. 248; *Hands-On LLMs*, tr. 358):

> - *"CHỈ được sử dụng thông tin có trong các tài liệu đính kèm. Tuyệt đối KHÔNG tự suy đoán giá cả, thành phần, chính sách bảo hành hoặc số liệu nếu tài liệu không ghi."*
> - *"Với mỗi thông tin quan trọng, hãy ghi rõ tên file hoặc mục tham chiếu. Nếu không tìm thấy trong tài liệu, hãy trả lời đúng câu: 'Chưa có thông tin này trong kho tài liệu thương hiệu — cần kiểm tra lại với team Product/CSKH.'"*

---

## 5. Quản lý Bộ nhớ hội thoại (Memory) khi làm chiến dịch dài

Mặc định AI chỉ nhớ trong **1 khung chat hiện tại** (*Hands-On LLMs*, tr. 293–306). Để làm việc hiệu quả qua nhiều ngày mà không tốn công giải thích lại từ đầu:

| Kiểu quản lý nhớ | Cách áp dụng cho Marketing / Media | Khi nào dùng? |
|---|---|---|
| **Giữ nguyên đoạn chat ngắn** (Buffer) | Chat liên tục trong 1 phiên làm việc ngắn (5–15 lượt) | Viết nhanh 1 bài post hoặc chỉnh 1 kịch bản |
| **Chốt bản tóm tắt chuyển phiên** (Conversation Summary) | Khi khung chat bắt đầu dài/chậm/lạc đề, bảo AI: *"Hãy tóm tắt lại toàn bộ Brief, Insight và Quy tắc đã chốt thành 10 gạch đầu dòng để tôi mở chat mới làm tiếp"* → Copy bản tóm tắt đó sang chat mới | Triển khai chiến dịch kéo dài nhiều tuần qua nhiều kênh |
| **Lưu bộ nhớ cố định vào file** (Long-Term Memory) | Không trông chờ AI "tự nhớ" giữa các khách hàng khác nhau. Mỗi Brand/Client lưu riêng 1 file `Brand_Memory.txt` (chứa Brand Voice, các điều sếp đã duyệt/chê) và đính kèm khi bắt đầu việc | Agency làm nhiều Brand cùng lúc (tránh râu ông nọ cắm cằm bà kia) |
