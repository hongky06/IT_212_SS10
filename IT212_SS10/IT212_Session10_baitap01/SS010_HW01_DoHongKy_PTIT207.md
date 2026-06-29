### **Bài 1 — Phiên bản rút gọn**

**Mục tiêu:** Chọn công cụ AI tối ưu để viết SRS cho Checkout Flow trải nhiều file.

**Tình huống:** Nghiệp vụ thanh toán phân tán qua Controller, Service, Repository, và JWT Filter trong `Guai-api`.

**Các phương án:**

- A: VSCode + Copilot Chat (gửi từng đoạn).
- B: Antigravity (index toàn bộ repo, version ≥1.23).
- C: Dán 5 file vào ChatGPT/Gemini.

**Chọn:** **Phương án B — Antigravity.**

**Lý do (gạch đầu dòng):**

- Giữ ngữ cảnh toàn diện và hỗ trợ truy vấn cross-file (call graph).
- Tự động index, giảm rủi ro bỏ sót file phụ trợ.
- Phù hợp để yêu cầu tổng hợp Use Case (Pre-conditions, Main flow, Exceptions) một cách nhất quán.

**Rủi ro của A:**

- Mất ngữ cảnh khi gửi từng snippet; phải tổng hợp thủ công, dễ sót bước.
- Tốn thời gian, không đảm bảo traceability.

**Rủi ro của C:**

- Token limit có thể khiến phải cắt bớt thông tin.
- Người dùng có thể bỏ sót file quan trọng; thiếu chỉ mục tự động.

**Ngắn gọn cách chạy (B):**

1. Index `Guai-api` trong Antigravity ≥1.23.
2. Tìm entry `/api/v1/checkout`, trace controller→service→repository→filter.
3. Prompt: "Act as a System Analyst... synthesize Use Case SRS: Pre-conditions, Main flow, Exceptions."
4. Review và verify với kỹ sư domain.

**Kết luận:** Antigravity là lựa chọn tối ưu cho nhiệm vụ này.

