# Phần 5: Quiz — Ôn tập Claude Code 101

**Chứng chỉ:** Claude Code 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-101)

---

## Mục đích phần Quiz

Phần cuối khóa **Claude Code 101** trên Skilljar kiểm tra bạn đã nắm các khái niệm cốt lõi trước khi cấp completion. Dưới đây là **bộ câu hỏi ôn tập** (self-check) bao phủ toàn bộ lesson — dùng chuẩn bị quiz chính thức và củng cố thực hành.

---

## Câu hỏi trắc nghiệm — Agentic loop & kiến trúc

**1. Agentic loop của Claude Code gồm những bước nào?**

- A) Chỉ generate text một lần  
- B) Plan → gọi tool → quan sát kết quả → lặp  
- C) Chỉ đọc file, không chạy lệnh  
- D) Tự động push lên remote  

<details><summary>Đáp án</summary>B — Vòng lặp plan/tool/observe/repeat là định nghĩa agentic.</details>

**2. Context window là gì?**

- A) Kích thước màn hình terminal  
- B) Lượng thông tin model giữ trong session (chat, file đọc, output lệnh)  
- C) Số file tối đa trong repo  
- D) Thời gian session timeout  

<details><summary>Đáp án</summary>B</details>

**3. Tool nào phù hợp tìm file theo pattern tên?**

- A) Read  
- B) Glob  
- C) Write  
- D) WebFetch  

<details><summary>Đáp án</summary>B — Glob cho path pattern; Grep cho nội dung.</details>

---

## Câu hỏi — Permissions & an toàn

**4. Khi Claude muốn chạy lệnh Bash destructive, bạn nên?**

- A) Luôn Allow always  
- B) Đọc lệnh, Deny nếu không rõ hoặc không liên quan task  
- C) Tắt permissions  
- D) Ignore và tiếp tục chat  

<details><summary>Đáp án</summary>B — Human-in-the-loop mặc định.</details>

**5. "Allow always" cho Bash rộng có rủi ro gì?**

- A) Không có rủi ro  
- B) Agent có thể chạy lệnh không mong muốn sau này không hỏi lại  
- C) Chỉ ảnh hưởng Read tool  
- D) Làm mất CLAUDE.md  

<details><summary>Đáp án</summary>B</details>

---

## Câu hỏi — Workflow hàng ngày

**6. Thứ tự workflow được khuyến nghị cho task không trivial?**

- A) Code → commit → explore  
- B) Explore → plan → code → commit  
- C) Commit → plan → explore  
- D) Chỉ code một lần  

<details><summary>Đáp án</summary>B</details>

**7. `/clear` khác `/compact` như thế nào?**

- A) Giống hệt nhau  
- B) `/clear` reset conversation; `/compact` nén history giữ summary  
- C) `/compact` xóa CLAUDE.md  
- D) `/clear` chỉ xóa file đã đọc  

<details><summary>Đáp án</summary>B</details>

**8. Khi nào dùng `/context`?**

- A) Khi cần xem usage context và chẩn đoán session đầy  
- B) Khi muốn xóa git history  
- C) Khi cài MCP  
- D) Khi tạo subagent  

<details><summary>Đáp án</summary>A</details>

**9. Code review trong Claude Code nên được xem như?**

- A) Thay thế hoàn toàn human PR review  
- B) Bước bổ sung trước commit/PR — vẫn cần review người trên thay đổi quan trọng  
- C) Chỉ dùng cho markdown  
- D) Không hỗ trợ diff  

<details><summary>Đáp án</summary>B</details>

---

## Câu hỏi — Tùy chỉnh

**10. CLAUDE.md nên chứa loại nội dung nào?**

- A) API keys production  
- B) Lệnh test/lint, conventions, architecture tóm tắt  
- C) Toàn bộ quy trình deploy 20 bước chi tiết  
- D) Lịch sử chat cũ  

<details><summary>Đáp án</summary>B — Quy trình dài → Skill.</details>

**11. Skills khác CLAUDE.md ở điểm nào?**

- A) Skills luôn load full body mọi session  
- B) Skills dùng progressive disclosure — load khi trigger  
- C) CLAUDE.md chỉ dùng cho MCP  
- D) Không khác  

<details><summary>Đáp án</summary>B</details>

**12. Subagent giúp gì?**

- A) Tăng context chung không giới hạn  
- B) Cô lập task phụ, trả summary về main conversation  
- C) Thay thế git  
- D) Tự động merge PR  

<details><summary>Đáp án</summary>B</details>

**13. MCP dùng để?**

- A) Chỉ format code  
- B) Kết nối tools/datasource bên ngoài (GitHub, DB, v.v.)  
- C) Xóa hooks  
- D) Thay CLAUDE.md  

<details><summary>Đáp án</summary>B</details>

**14. Hooks phù hợp cho use case nào?**

- A) Lưu trữ password  
- B) Chạy script audit/format/block trước hoặc sau tool call  
- C) Thay thế unit test  
- D) Chỉ dùng trên web Claude  

<details><summary>Đáp án</summary>B</details>

---

## Bài tập thực hành (hands-on)

Hoàn thành trước khi làm quiz Skilljar:

1. Cài Claude Code và chạy prompt explore read-only trên repo thật
2. Làm một task nhỏ theo explore → plan → code → commit
3. Dùng `/context` một lần và `/clear` hoặc `/compact` một lần
4. Thêm `CLAUDE.md` tối thiểu 10 dòng
5. (Tùy chọn) Tạo một skill hoặc subagent đơn giản

---

## Giá trị cốt lõi — tóm tắt

> **Quiz khóa 101 xác nhận bạn vận hành được agent an toàn:** loop, context, permissions, workflow có gate, và biết cơ chế tùy chỉnh nào dùng khi nào — sẵn sàng sang khóa in Action và Skills chuyên sâu.

**Pass mental model (tự đánh giá):** ≥12/14 câu trắc nghiệm đúng + hoàn thành ≥4/5 bài tập hands-on.
