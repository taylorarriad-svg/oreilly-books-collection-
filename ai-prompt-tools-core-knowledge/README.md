# Core Knowledge: Học Prompt & Dựng Công cụ AI cho Người mới (Marketing, Media & Truyền thông)

Bộ tài liệu này chuyển hóa kiến thức nền tảng từ các cuốn sách O'Reilly trong [oreilly-books-collection](../README.md) thành ngôn ngữ **dễ hiểu, không cần biết lập trình**, áp dụng thẳng vào công việc hằng ngày của dân **Content, Social, Performance Ads, PR, Media Production và Branding**.

---

## 1. Bộ 7 Module thực chiến (Học từ gốc đến dựng công cụ)

| Module | Bạn sẽ học được gì? | Mở tài liệu |
|---|---|---|
| **01** | **Hiểu đúng bản chất AI:** Vì sao AI hay "chém gió" (*Hallucination*), chỉnh độ sáng tạo (*Temperature*), ép AI xuất bảng chuẩn cho Google Sheets/quay dựng | [01-llm-foundations-and-sampling.md](./01-llm-foundations-and-sampling.md) |
| **02** | **Nghệ thuật viết Prompt Marketing/Media:** Công thức 6 phần, trị bệnh giọng văn sặc mùi AI bằng *Few-Shot*, chia nhỏ quy trình (*Chain*), bảo mật dữ liệu khách hàng | [02-prompt-engineering-mastery.md](./02-prompt-engineering-mastery.md) |
| **03** | **Nạp "Não Thương Hiệu" (RAG):** Cách dọn tài liệu Brand Guidelines/Bảng giá vào NotebookLM, Claude Projects, Custom GPTs để AI viết đúng sự thật và trích nguồn | [03-rag-memory-and-context.md](./03-rag-memory-and-context.md) |
| **04** | **Xây Công cụ AI No-Code:** 3 cấp độ từ Trợ lý tùy biến → Dây chuyền Make/Zapier/n8n → AI Agent; quy tắc an toàn giữa "Chỉ đọc" và "Được đăng/gửi" | [04-agents-tools-and-workflows.md](./04-agents-tools-and-workflows.md) |
| **05** | **Kiểm định chất lượng & Chọn Model:** Dùng "Senior Editor AI" chấm bài, tránh thiên lệch khi chấm, cách chọn đúng ChatGPT/Claude/Gemini theo việc | [05-evaluation-and-model-selection.md](./05-evaluation-and-model-selection.md) |
| **06** | **Vận hành cho Team & Scale lên hệ thống:** Đo ROI thật, bẫy "AI nịnh hót" (*Sycophancy*) khi duyệt chiến dịch, cách viết đề bài 1 trang giao cho team IT/Dev | [06-production-architecture-api-and-ops.md](./06-production-architecture-api-and-ops.md) |
| **07** | **Sổ tay Prompt & Công thức Copy-Paste:** 5 bộ Prompt chuẩn + 3 bản thiết kế Công cụ AI No-Code dùng ngay cho team Marketing/Media | [07-marketing-media-prompt-toolkit.md](./07-marketing-media-prompt-toolkit.md) |

---

## 2. Quy trình chuẩn dùng AI làm Marketing & Media (từ Brief đến Xuất bản)

```mermaid
flowchart LR
    B["1. Brief & Mục tiêu (Campaign / Kênh)"] --> KB["2. Nạp Não Thương Hiệu (RAG: Brand Bible, Giá, SP)"]
    KB --> P["3. Prompt 6 phần + Few-Shot + Chain"]
    P --> T["4. Công cụ / Workflow (Sheets, Notion, Make)"]
    T --> QA["5. Senior Editor AI (Chấm điểm & Rà Brand Safety)"]
    QA --> H{"6. Người duyệt (Human-in-the-Loop)"}
    H -->|"Chưa đạt"| P
    H -->|"Đã duyệt"| PUB["7. Đăng bài / Quay dựng / Chạy Ads"]
    PUB -.->|"Cập nhật rule hay vào Brand Bible"| KB
```

---

## 3. Lộ trình tự học 4 tuần cho người mới bắt đầu

- **Tuần 1 — Nắm bản chất & Viết Prompt hết "giọng AI":** Đọc [Module 01](./01-llm-foundations-and-sampling.md) + [Module 02](./02-prompt-engineering-mastery.md). Thực hành ngay Mẫu #1 và #2 trong [Module 07](./07-marketing-media-prompt-toolkit.md) bằng cách nạp 3 bài viết thật của thương hiệu bạn.
- **Tuần 2 — Dựng "Não Thương Hiệu" dùng riêng:** Đọc [Module 03](./03-rag-memory-and-context.md). Chuẩn hóa 3–5 file sạch (*Brand Voice, Bảng sản phẩm, FAQ*) rồi đưa vào **Claude Project / Custom GPT / Gemini Gem / NotebookLM**.
- **Tuần 3 — Lắp Công cụ & Kiểm định chất lượng:** Đọc [Module 04](./04-agents-tools-and-workflows.md) + [Module 05](./05-evaluation-and-model-selection.md). Chọn **1 việc lặp đi lặp lại mỗi tuần** (như phân loại comment hoặc chuyển 1 video thành 5 bài post) để dựng quy trình đầu tiên có bước duyệt của người thật.
- **Tuần 4 — Chuẩn hóa cho cả Team:** Đọc [Module 06](./06-production-architecture-api-and-ops.md). Lập Thư viện Prompt dùng chung trên Notion, thêm bước kiểm tra Brand Safety & Devil's Advocate trước các chiến dịch lớn.

---

## 4. Tra cứu nhanh theo tình huống hằng ngày

| Vấn đề bạn hay gặp | Đọc ngay |
|---|---|
| AI viết bài nghe sáo rỗng, giả tạo, đầy chữ "nâng tầm / kiến tạo" | [Module 02 (Mục 1–2)](./02-prompt-engineering-mastery.md) & [Module 07 (Mẫu #1)](./07-marketing-media-prompt-toolkit.md) |
| AI tự bịa giá bán, bịa tính năng sản phẩm hoặc trích dẫn sai | [Module 01 (Mục 1)](./01-llm-foundations-and-sampling.md) & [Module 03 (Mục 3–4)](./03-rag-memory-and-context.md) |
| Cần AI viết kịch bản TikTok/Reels chia cột rõ cảnh quay, lời thoại, text overlay | [Module 01 (Mục 4)](./01-llm-foundations-and-sampling.md) & [Module 07 (Mẫu #3)](./07-marketing-media-prompt-toolkit.md) |
| Chat qua lại nhiều lượt thấy AI quên mất yêu cầu ban đầu | [Module 01 (Mục 2)](./01-llm-foundations-and-sampling.md), [Module 02 (Mục 3)](./02-prompt-engineering-mastery.md) & [Module 03 (Mục 5)](./03-rag-memory-and-context.md) |
| Muốn biến 1 bài dài / video thành bộ nội dung đa kênh tự động | [Module 04](./04-agents-tools-and-workflows.md) & [Module 07 (Mẫu #2 & Mục 6)](./07-marketing-media-prompt-toolkit.md) |
| Sợ ý tưởng chiến dịch dễ gây tranh cãi hoặc AI chỉ biết khen cho vui | [Module 05 (Mục 2–3)](./05-evaluation-and-model-selection.md), [Module 06 (Mục 3)](./06-production-architecture-api-and-ops.md) & [Module 07 (Mẫu #4–5)](./07-marketing-media-prompt-toolkit.md) |

---

## 5. Nguồn sách gốc đã dùng để biên soạn
- [AI Engineering.pdf](../Data-Science-and-AI/AI/AI%20Engineering.pdf) *(Chip Huyen)* — Ch. 1–6, Ch. 9–10
- [Hands-On-Large-Language-Models.pdf](../Data-Science-and-AI/LLMs/Hands-On-Large-Language-Models.pdf) *(Jay Alammar & Maarten Grootendorst)* — Ch. 1–2, Ch. 6–8
- [Building-Machine-Learning-Powered-Applications-Going-from-Idea-to-Product.pdf](../Data-Science-and-AI/Machine-Learning/Building-Machine-Learning-Powered-Applications-Going-from-Idea-to-Product.pdf) — Ch. 1–3
- [Mastering-API-Architecture-Design-Operate-and-Evolve-API-Based-Systems.pdf](../Data-Science-and-AI/System-Architecture/Mastering-API-Architecture-Design-Operate-and-Evolve-API-Based-Systems.pdf) — Parts I–III
- [Practical-MLOps-Operationalizing-Machine-Learning-Models.pdf](../Data-Science-and-AI/MLOps/Practical-MLOps-Operationalizing-Machine-Learning-Models.pdf) — Ch. 6, Ch. 11
