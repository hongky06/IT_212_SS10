### **Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống (Mức độ: Giỏi)**

Prompt (dán vào Antigravity):

Role: You are an expert System Analyst specialized in converting code findings into SRS-style Business Rules.

Goal: Analyze `CartService.addToCart(Long userId, Long productId, int quantity)` and simultaneously:

- (1) Identify all logic issues/validation gaps in the method.
- (2) Produce a concise list of SRS-formatted Business Rules that fix those issues (ready for Dev to implement).

Context: The repository is indexed. Focus on `CartService.java` where the method is:

```
public void addToCart(Long userId, Long productId, int quantity) {
	Product product = productRepository.findById(productId)
		.orElseThrow(() -> new ResourceNotFoundException("Product not found"));
	CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
	if (item != null) {
		item.setQuantity(item.getQuantity() + quantity);
	} else {
		item = new CartItem(userId, productId, quantity);
	}
	cartRepository.save(item);
}
```

Constraints / Output format:

- Output exactly two sections named `Issues:` and `Business Rules:` (no extra text).
- `Issues:`: list each issue with 5 fields: Title; Location; Cause; Impact; Example input.
- `Business Rules:`: produce numbered rules `BR-XXX: Title` with fields: Description; Preconditions; System behavior; Acceptance criteria; Example API response if applicable.
- Must include rules covering at minimum: validate `quantity > 0`; prevent adding quantity > available inventory; handle negative/zero quantity; atomic update/concurrency to avoid overselling; merge quantities without creating duplicates.
- Avoid code-level patches; high-level techniques (transactions, optimistic/pessimistic locking, inventory check) allowed.

---

Issues:

1. Title: Missing quantity validation
   Location: `CartService.addToCart`
   Cause: No check for `quantity <= 0` before updating/creating CartItem.
   Impact: Allows negative or zero quantities leading to incorrect cart state or fraudulent deductions.
   Example input: `quantity = -2` or `quantity = 0`.

2. Title: No inventory availability check
   Location: `CartService.addToCart`
   Cause: Method never verifies `product.getStock()` before incrementing cart quantity.
   Impact: Users can add more items than available; risk of overselling at checkout.
   Example input: `product.stock = 3`, existing cart quantity = 2, `quantity = 5` → resulting cart quantity = 7 > stock.

3. Title: Non-atomic updates / race condition
   Location: `CartService.addToCart`
   Cause: Separate read and write operations without transactional or locking guarantees.
   Impact: Concurrent requests can both read same cart/inventory and create inconsistent totals or oversell.
   Example input: Two concurrent requests each adding quantity 3 to a product with stock 4.

4. Title: Duplicate CartItem creation risk
   Location: `CartService.addToCart`
   Cause: Logic merges quantities but doesn't enforce uniqueness/upsert semantics at DB level.
   Impact: Race conditions might create duplicate rows or lost updates depending on repository implementation.
   Example input: Concurrent threads both see `item == null` and attempt insert.

Business Rules:

BR-001: Validate quantity is positive

- Description: Reject add-to-cart requests where `quantity < 1`.
- Preconditions: Request contains `userId`, `productId`, `quantity`.
- System behavior: If `quantity <= 0`, return HTTP 400 `{"error":"invalid_quantity","message":"Quantity must be at least 1."}`; do not modify cart or inventory; log `cart.invalid_quantity`.
- Acceptance criteria: Given `quantity = 0` or `-1`, API returns HTTP 400 and cart unchanged.

BR-002: Enforce inventory availability on add

- Description: Cart quantity for a product must never exceed available stock.
- Preconditions: Product exists with `stock` field.
- System behavior: Compute `newQuantity = existingCartQuantity + requestedQuantity`; if `newQuantity > product.stock`, return HTTP 409 `{"error":"insufficient_stock","available":<stock>}`; do not change cart.
- Acceptance criteria: Attempts to exceed stock return 409 and leave cart unchanged.

BR-003: Atomic upsert with concurrency control

- Description: Perform add-to-cart as an atomic upsert with concurrency safeguards.
- Preconditions: DB supports transactions and unique constraint on `(userId, productId)`.
- System behavior: Execute read-modify-write within a transaction; use optimistic locking (version) or pessimistic lock on inventory row; validate inventory inside transaction before commit; on lock/version conflict, retry up to N times then return HTTP 409 with an informative message.
- Acceptance criteria: Concurrent adds do not produce final cart quantity > product.stock; conflicts handled gracefully.

BR-004: Merge quantities safely and ensure uniqueness

- Description: Ensure single CartItem per `(userId, productId)`; merge quantities atomically.
- Preconditions: Unique constraint exists or application enforces upsert.
- System behavior: If CartItem exists, atomically update quantity; if not, insert after inventory validation; handle DB unique constraint violations by retrying read/update within transaction.
- Acceptance criteria: No duplicate CartItem rows for same user/product after concurrent operations.

BR-005: Rate limiting for cart modifications

- Description: Throttle excessive add-to-cart attempts per user/IP to prevent abuse.
- Preconditions: Rate limit policy configured (e.g., 20 adds per minute).
- System behavior: Exceeding threshold returns HTTP 429 `{"error":"rate_limited"}` and logs `cart.rate_limit`.
- Acceptance criteria: Excess requests receive 429 until window resets.

BR-006: Audit logging for cart changes affecting inventory

- Description: Log all modifications that change cart quantities or trigger inventory checks.
- Preconditions: Logging/audit system available.
- System behavior: Write audit with fields: eventType, userId, productId, prevQuantity, newQuantity, productStock, ip, timestamp.
- Acceptance criteria: For every successful add, an audit record exists.

BR-007: Standardized error for product not found

- Description: Return consistent 404 for missing products.
- Preconditions: `productRepository.findById` may fail.
- System behavior: Return HTTP 404 `{"error":"product_not_found"}`; do not modify cart.
- Acceptance criteria: Missing product yields 404 and no cart changes.

1. Issues — Liệt kê tất cả lỗ hổng logic/kiểm tra thiếu trong hàm `addToCart`.

- Với mỗi mục, đưa ra: (a) Tên vấn đề ngắn; (b) Vị trí file/class/method; (c) Nguyên nhân kỹ thuật; (d) Rủi ro (impact) nếu không sửa; (e) Ví dụ input gây lỗi (ví dụ giá trị `quantity` hoặc điều kiện tồn kho).

2. Business Rules — Xuất danh sách "Quy tắc nghiệp vụ" theo chuẩn SRS để Dev vá lỗi.

- Format cho mỗi quy tắc: `BR-XXX: Tiêu đề` và các phần: Mô tả ngắn; Preconditions; System behavior (mô tả chi tiết hành vi mong muốn); Acceptance criteria (rõ ràng, đo lường được); Ví dụ API/response nếu liên quan.

Yêu cầu bổ sung:

- Phải bao gồm tối thiểu các quy tắc liên quan đến: (a) validate `quantity > 0`; (b) prevent adding quantity > available inventory; (c) handle negative or zero quantity inputs; (d) ensure atomic update and concurrency (transaction/locking) to avoid overselling; (e) do not create duplicate CartItem entries—merge quantities safely.
- Không thêm giải thích dài dòng; chỉ xuất hai phần rõ ràng: `Issues:` và `Business Rules:` theo định dạng yêu cầu.
- Tránh các đề xuất triển khai quá chi tiết (không cần code), nhưng có thể nêu kỹ thuật ở mức cao (transactional, optimistic lock, inventory check).

