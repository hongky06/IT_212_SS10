### **Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)**

## **1. Mục tiêu:**

Ứng dụng Antigravity để thiết kế prompt sinh ra tài liệu Functional Requirements chi tiết, xử lý triệt để các edge cases cho Module Authentication (JWT + RBAC).

## **2. Tình huống:**

Module Authentication của Shop AI dùng JWT và RBAC. Một prompt thô sơ đã được dùng và không xử lý đủ các trường hợp ngoại lệ.

## **3. Prompt hoàn chỉnh (5 thành phần)**

Role (Vai trò):

- You are an expert System Analyst and Security-focused Technical Writer familiar with JWT and RBAC.

Goal (Mục tiêu):

- Produce a precise, testable Functional Requirements spec for Login, including normal flows, error handling, logging, and exact behaviors for three explicit edge cases.

Context (Ngữ cảnh):

- System uses JWT access+refresh tokens, RBAC, account states (Active/Inactive), failed-login counters, and token rotation endpoints. Output is for backend engineers and QA.

Constraints (Ràng buộc):

- Do not include secrets. Use secure-by-default error messages (avoid leaking existence of usernames).
- Each FR must be atomic, numbered, with acceptance criteria and example API responses.
- Specify logging/audit events and throttling rules.

Output format (Định dạng):

1. Feature summary
2. Preconditions
3. Main Flow (numbered)
4. Failure Flows / Edge Cases (for each: Trigger, System behavior, API response example, Audit entry, Acceptance criteria)
5. Security & Monitoring
6. Acceptance tests (scenarios)

---

## **4. Yêu cầu xử lý 3 bẫy dữ liệu (bắt buộc nhúng trong prompt)**

1. Sai mật khẩu > 5 lần

- Trigger: 5 failed password attempts within 15 minutes.
- Behavior: increment persistent failed counter; on 5 → set temporary lock (15 min) or require admin/CAPTCHA; throttle per-IP and per-account; return generic HTTP 423/429 {"error":"Too many failed attempts"}; audit `auth.failure.lockout`.

2. JWT expired giữa phiên

- Trigger: expired access token on request.
- Behavior: return HTTP 401 {"error":"access_token_expired"}; allow refresh flow if valid, non-revoked refresh token bound to device; rotate refresh token; if refresh invalid → require re-login; audit token expiry and suspicious refresh patterns.

3. Tài khoản Inactive cố login

- Trigger: credentials match but account status = Inactive.
- Behavior: do NOT issue tokens; return HTTP 403 {"error":"account_unavailable","message":"Account not available. Contact support."}; audit `auth.attempt.inactive_account`; optionally notify owner per policy.

---

## **5. Cách sử dụng prompt**

Paste the 5-part prompt into Antigravity and append: "Handle the three edge cases specified above. Produce atomic FR items with acceptance criteria and API response examples."

---
