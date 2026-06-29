### **Bài 5: Khởi Tạo Workflow SRS Hoàn Chỉnh**

## 1. Thiết kế luồng (Input / Output / ASCII sơ đồ)

Input:

- `userId` (nullable)
- `currentProductId` (required)
- `sessionContext` (view history in session)
- `purchaseHistory` (user past purchases)
- `productCatalog` metadata (categories, tags, price, stock)

Output:

- `recommendations`: ordered list [{productId, score, reason}] (top N)
- `explainability`: short rationale per recommended item

ASCII flow:

User View -> [Collect Context] -> [Retrieve User History + Catalog Candidates] -> [Candidate Generation: Collaborative + Content-based] -> [Ranking Model] -> [Filter (stock, RBAC, business rules)] -> [Return Top N + Explanations]

Steps (brief):

1. Collect viewing context and user identity.
2. Query collaborative candidates from purchase/co-view graphs.
3. Query content-similar candidates by product attributes.
4. Combine candidate set, score with ranking model (features: recency, similarity, popularity, personalization).
5. Filter out-of-stock or restricted items, apply diversity/novelty rules.
6. Return top-N with short reasons.

## 2. Workflow / Mega-Prompt (dán vào Antigravity / LLM)

Role:

- You are a Senior System Analyst and Product ML Architect.

Goal:

- Convert the user requirement "Suggest related products when viewing an item based on their purchase history" into a complete module SRS containing: Use Case Description, Functional Requirements (FRs), and a Data Dictionary (minimal).

Context:

- Guai-api has product catalog, user purchase history, and session APIs. Assume access to product metadata and historical events.

Constraints:

- Provide testable FRs and measurable success metrics (precision@N, CTR uplift, latency).
- Include offline (batch) and online (real-time) components where appropriate.
- Provide brief deployment notes and data privacy considerations (PII handling).

Output format (Markdown):

1. Use Case Description (actor, preconditions, main flow, postconditions)
2. Functional Requirements (numbered `FR-XXX`) with acceptance criteria and simple API signatures
3. Data Dictionary (field, type, description)

Prompt sequence (example):

- Prompt A (System): "You are... [Role/Goal/Context/Constraints/Output format]" (as above).
- Prompt B (User): "Generate Use Case Description and FRs. Prioritize real-time recommendation with <200ms median latency and top-5 personalization metrics. Provide Data Dictionary."
- Prompt C (Follow-up): "For each FR produce an acceptance test and minimal API request/response example."

## 3. Kiểm chứng thực tế — Hướng dẫn chạy và mô phỏng kết quả

Note: I cannot execute Antigravity or external LLMs from here. Below is a clearly labeled SIMULATED RUN transcript (example of expected interaction). When you run the prompts in Antigravity, copy the full conversation log into this file to satisfy the assignment requirement.

SIMULATED RUN (example) — NOT EXECUTED, for demonstration only:

User Prompt (A - system):
"You are a Senior System Analyst and Product ML Architect. Convert 'Suggest related products when viewing an item based on purchase history' into a complete SRS: Use Case, FRs, Data Dictionary. Assume product catalog and user purchase events available. Provide measurable acceptance criteria. Output in Markdown sections."

LLM Response (simulated excerpt):
"Use Case: Product Recommendation — Actor: Shopper; Preconditions: product exists, product metadata available; Main Flow: 1) User views product X; 2) System collects userId and session interactions; 3) System generates candidates via collaborative filters and content similarity; 4) Rank candidates and filter by availability; 5) Return top-5 recommendations with reasons; Postcondition: Recommendations shown; metrics logged."

User Prompt (B - follow-up):
"Now list Functional Requirements with IDs and acceptance criteria. Include API examples for `GET /api/v1/products/{id}/recommendations`."

LLM Response (simulated excerpt):
"FR-REC-01: Real-time recommendation endpoint

- Description: Provide `GET /api/v1/products/{id}/recommendations?userId=...&n=5`
- Acceptance: Given user with purchase history, endpoint returns 200 with top-5 items and explanation; median latency <200ms under normal load. Example response: { recommendations: [{productId:123, score:0.92, reason:'Also bought by similar users'}]}"

User Prompt (C - follow-up):
"Produce Data Dictionary (minimal)."

LLM Response (simulated excerpt):
"Data Dictionary:

- userId: long — unique user identifier
- productId: long — unique product identifier
- purchaseHistory: array of {productId, timestamp}
- recommendation: {productId, score, reason}"

---
