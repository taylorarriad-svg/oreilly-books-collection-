# Module 05: Kiểm định Chất lượng, Chống Ảo giác & Chọn đúng Công cụ AI

> **Nguồn sách gốc:**
> - [AI Engineering.pdf](../Data-Science-and-AI/AI/AI%20Engineering.pdf) — Chapter 3 (*Evaluation*, tr. 137–181) & Chapter 4 (*Evaluate AI Systems & Model Selection*, tr. 183–233)
> - [Building-Machine-Learning-Powered-Applications-Going-from-Idea-to-Product.pdf](../Data-Science-and-AI/Machine-Learning/Building-Machine-Learning-Powered-Applications-Going-from-Idea-to-Product.pdf) — Chapter 1–3 (*Start Simple & Framing*, tr. 18–78)

---

## 1. Bắt đầu đơn giản (*Start Simple*) trước khi nghĩ chuyện "tự động hóa toàn phần"

Sai lầm lớn nhất của người mới là cố dựng một "hệ thống AI vạn năng" ngay từ tuần đầu tiên. Hai cuốn sách (*Building ML Powered Applications*, tr. 59–78; *AI Engineering*, tr. 52–59) khuyên hoàn toàn ngược lại:

1. **Chọn đúng 1 nút thắt cổ chai lặp đi lặp lại mỗi tuần:**
   - Ví dụ: *Chuyển 1 video podcast dài 30 phút thành 5 bài post Facebook + 3 kịch bản Short*, hoặc *Tổng hợp báo cáo 200 comment khách hàng hằng tuần*.
2. **Làm bản nháp đầu tiên thật nhanh (Prototype trong 1 ngày):**
   - Dùng ngay chat web + Google Sheets làm thủ công luồng dữ liệu để xem AI hay vấp ở chỗ nào (*"AI hỏng càng sớm, bạn sửa và tiến bộ càng nhanh"*).
3. **Nhìn kỹ 20–50 mẫu dữ liệu thật:**
   - Trong Marketing/CSKH, 80% tình huống lặp lại thường nằm gọn trong 50–100 mẫu thực tế đầu tiên (*Building ML Powered Applications*, tr. 40).

---

## 2. 4 Tiêu chí chấm điểm chất lượng cho Công cụ AI Marketing & Media

Dựa trên khung đánh giá hệ thống trong *AI Engineering* (tr. 184–203), mỗi bài viết/kịch bản/báo cáo do AI tạo ra cần được soi qua **4 bộ lọc**:

| Tiêu chí | Câu hỏi kiểm tra thực tế |
|---|---|
| **1. Đúng sự thật (Factuality)** | Giá bán, ngày khuyến mãi, thành phần, thông số có khớp 100% tài liệu không? Có bịa số liệu hay link không? |
| **2. Đúng giọng thương hiệu & Insight** | Đọc lên có giống người thật trong ngành không? Có đúng nỗi đau của tệp khách hàng mục tiêu không, hay văn phong chung chung "sách giáo khoa"? |
| **3. Đúng định dạng kênh (Format Compliance)** | Hook 3 giây đầu có đủ mạnh? Độ dài tiêu đề Ads có lố ký tự? Có đủ cột Visual / Voiceover / CTA không? |
| **4. An toàn thương hiệu & Chính sách (Brand Safety)** | Có từ ngữ vi phạm chính sách quảng cáo Facebook/TikTok/Google (ví dụ cam kết chữa bệnh 100%, body-shaming, so sánh trực tiếp đối thủ)? Có nhạy cảm văn hóa không? |

---

## 3. Dùng "AI làm Giám khảo" (*AI-as-a-Judge*) như một Senior Editor

Khi khối lượng nội dung nhiều (ví dụ tạo 30 biến thể quảng cáo mỗi tuần), bạn có thể tạo một prompt đóng vai **Senior Editor / QA Brand** để **chấm điểm và lọc rác trước khi gửi sếp/đồng nghiệp đọc** (*AI Engineering*, tr. 160–171).

### Cách thiết lập Giám khảo AI chuẩn xác
- **Dùng thang điểm rõ ràng (1–5) kèm định nghĩa từng mức:** Không hỏi chung chung *"Bài này hay không?"*, mà định nghĩa rõ 1 điểm là lỗi gì, 5 điểm là đạt những gì.
- **Bắt giải thích lý do trước khi chấm điểm:** Yêu cầu AI liệt kê lỗi sai cụ thể rồi mới chốt điểm.
- **3 thiên lệch (Biases) của AI Judge mà bạn phải biết để không bị lừa:**
  1. **Thích bài dài (Verbosity Bias):** AI có xu hướng chấm điểm cao hơn cho bài viết dài dòng hoa mỹ, dù bài ngắn mới bán được hàng! → *Cách trị:* Quy định rõ trong rubric chấm điểm sự **súc tích**.
  2. **Thích văn phong của chính mình (Self-Bias):** Nhờ ChatGPT chấm bài do chính ChatGPT vừa viết thường dễ được điểm cao giả tạo → *Cách trị:* Có thể dùng **model khác** để chấm chéo (ví dụ viết bằng ChatGPT, kiểm tra chéo bằng Claude hoặc ngược lại).
  3. **Thiên vị thứ tự (Position Bias):** Nếu đưa 2 phương án A và B bảo AI chọn bài hay hơn, AI hay thiên vị phương án đứng đầu → *Cách trị:* Đổi vị trí B lên trước hỏi lại 1 lần nữa nếu phân vân.

---

## 4. Quy trình 3 bước kiểm thử mỗi khi bạn sửa Prompt

(*AI Engineering*, tr. 224–232)
Đừng sửa prompt theo cảm tính trên 1 ví dụ duy nhất (sửa cho sản phẩm A chạy ngon nhưng qua sản phẩm B lại hỏng!):
1. **Giữ sẵn "Bộ đề thi mẫu" (10–20 tình huống thật):** Gồm cả ca dễ, ca khó, và ca hay lỗi (ví dụ: sản phẩm giá cao, khách hàng đang bực tức, brief thiếu thông tin).
2. **Chấm từng khâu:** Nếu quy trình có 2 bước *(Tóm tắt video → Viết post)*, hãy kiểm riêng xem bước Tóm tắt có mất ý không trước khi đổ lỗi cho prompt Viết post.
3. **So sánh trước – sau khi sửa:** Mỗi khi chỉnh prompt hoặc đổi AI mới, chạy thử lại đúng 10 tình huống mẫu đó để chắc chắn phiên bản mới thực sự tốt hơn phiên bản cũ.

---

## 5. Cách chọn đúng Công cụ & Model AI (không chạy theo tin đồn)

Bảng xếp hạng công nghệ trên mạng chỉ mang tính tham khảo (*AI Engineering*, tr. 203–223). Khi chọn AI cho team Marketing/Media, hãy đi theo 2 bước:

### Bước 1: Lọc theo "Điều kiện cứng" (Hard Attributes)
- **Bảo mật dữ liệu:** Có gói Team/Enterprise cam kết không dùng dữ liệu công ty để train AI không?
- **Khả năng đa phương tiện (Multimodal):** Bạn chỉ cần chữ, hay cần AI đọc hiểu PDF/ảnh chụp màn hình, nghe file ghi âm họp, phân tích video?
- **Độ mượt tiếng Việt & Ngân sách hằng tháng:** Trải nghiệm thực tế trên tiếng Việt tự nhiên của ngành bạn.

### Bước 2: Thử từ Model mạnh nhất rồi mới tối ưu chi phí
1. **Chứng minh chất lượng trước:** Thử bài toán của bạn trên **model mạnh nhất** (ví dụ flagship ChatGPT/Claude/Gemini) để biết trần chất lượng tốt nhất có thể đạt tới đâu.
2. **Tối ưu chi phí sau:** Khi prompt đã chuẩn, thử chạy các việc đơn giản/số lượng lớn (phân loại comment, gắn tag, tóm tắt nhanh) sang bản model nhẹ/rẻ hơn (*mini / flash / haiku*) để tiết kiệm ngân sách mà vẫn giữ model xịn cho khâu viết bài chủ lực.
