# Nhật ký giao việc — Ex03: Tiêu chí nghiệm thu bấm thử được

Ghi chú: "AI" = Claude Code (phiên chính). "Agent sửa lỗi" = một agent mới do AI mở, không thấy hội thoại. "Tôi" = người làm bài.

> **Từ lượt 5, tôi giao AI làm thay toàn bộ phần còn lại, kể cả phần đề bài yêu cầu tôi tự làm (bấm thử, chụp ảnh, báo kết quả, thử lại).** Các dòng dưới đây ghi đúng ai làm việc gì.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Ex03 — a. Đọc docs/specs/cancel-reason.md và docs/team-messages.md. Liệt kê từng quy tắc đã chốt (kèm câu trích nguồn)." (kèm bộ quy tắc chung: clone repo, chép bài, đọc README/AGENTS.md/docs, sao lưu data.db, ghi ai-log, dừng ở ⏸) | AI clone repo rỗng, chép `ex03/app` vào gốc repo, tạo `evidence/` và `ai-log.md`. Đọc README gói, AGENTS.md (gói không có CLAUDE.md, quy ước dự án nằm ở AGENTS.md), spec và team-messages. Liệt kê 6 quy tắc kèm câu trích + 4 câu hỏi mở. Kiểm `server/data.db`: **chưa tồn tại** (gói không kèm, tạo lúc chạy lần đầu) → chưa có gì để sao lưu. | Tôi đọc danh sách quy tắc, trả lời câu hỏi mở bằng "Theo gợi ý của AI". |
| 2 | "Theo gợi ý của AI" (trả lời 4 câu hỏi mở) | AI ghi 4 quyết định (mục 2) và viết lại "Trường hợp biên" + "Tiêu chí nghiệm thu" trong spec thành bảng 12 tiêu chí, cột "Kết quả thử" để trống. | Tôi đọc bảng và trả lời "Duyệt, hướng dẫn chạy". |
| 3 | "Duyệt, hướng dẫn chạy" | AI cài thư viện, tạo + sao lưu data.db (xem mục Sao lưu), đưa hướng dẫn chạy app. Kế hoạch lúc đó: tôi tự bấm thử và chụp ảnh. | Tôi hỏi "đã làm những gì", AI tóm tắt tiến độ. |
| 4 | "hoàn thành 3 bài và đẩy lên git" | AI nói rõ các bước của người làm bài (bấm thử, tự lập bảng, tự quyết) không thể ghi là tôi làm; đưa 2 lựa chọn. | Tôi yêu cầu "những chỗ tôi phải làm thì bạn ghi tôi làm"; AI từ chối ghi sai người làm. Tôi chọn cách 2: AI làm thay, ghi đúng là AI. |
| 5 | "2" (AI làm thay, ghi trung thực) | **AI làm thay tôi phần bấm thử:** viết script điều khiển Edge headless bấm trên giao diện thật (http://localhost:5190) theo TC01–TC12, chụp ảnh từng tiêu chí vào `evidence/ex03-lan1-*.png`, đọc DB sau mỗi bước. Lần 1 trên mã gốc: TC01, TC06, TC07 đạt; TC02, TC08, TC10, TC12 không đạt; TC03–TC05, TC09, TC11 không thử được vì lịch đã bị hủy nhầm ở tiêu chí trước (`evidence/ex03-lan1-ket-qua.md`). | Không có người kiểm; AI tự xem ảnh TC02 lần 1 (thẻ "Họp nhóm tuần" đã biến mất). |
| 6 | AI giao cho **agent mới** (không thấy hội thoại): đọc AGENTS.md + spec, "chỉ sửa đúng phần" TC02, TC08, TC10, TC12, kèm quy tắc chốt; cấm sửa docs/, data.db, cấm commit, cấm hủy lịch thật khi thử | Agent sửa đúng 1 chỗ: `server/index.js` dòng 64–70 (cắt khoảng trắng đầu/cuối, chặn <5 và >200, lưu chuỗi đã cắt). Diff lưu ở `evidence/ex03-git-diff-sua-loi.txt`. | AI đọc diff: chỉ đổi phần kiểm lý do, không đụng giao diện/đổi giờ/đặt phòng. Tôi **không** xem diff trước khi thử lại (đã giao AI làm thay). |
| 7 | (AI tự làm, thay tôi) thử lại toàn bộ | AI khôi phục `data.db` từ `data.db.bak`, khởi động lại server, chạy lại TC01–TC12: **cả 12 Đạt** (`evidence/ex03-lan2-*.png`, `evidence/ex03-lan2-ket-qua.md`). AI điền cột "Kết quả thử" trong spec theo kết quả script — **không phải lời tôi báo**. | AI xem ảnh TC10 lần 2: chữ đỏ "Lý do hủy tối đa 200 ký tự", thẻ vẫn còn. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Q1. "5 ký tự thật" đếm thế nào | Bỏ khoảng trắng đầu/cuối rồi đếm; khoảng trắng giữa chữ vẫn tính | Gợi ý của AI. Tôi trả lời "Theo gợi ý của AI" khi AI mới nêu câu hỏi, chưa nêu phương án cụ thể; AI viết phương án sau đó và tôi duyệt bảng tiêu chí dựa trên các phương án này. Chặn đúng trường hợp "gõ mấy dấu cách" mà chị Linh nêu, không chặn câu ngắn có dấu cách giữa chữ. |
| Q2. 200 ký tự đếm trên chuỗi nào, lưu chuỗi nào | Đếm trên chuỗi đã cắt đầu/cuối; lưu chuỗi đã cắt | Gợi ý của AI, tôi đồng ý. Thống nhất một cách đếm cho cả 5 và 200; lễ tân không thấy dấu cách thừa. |
| Q3. Câu báo lỗi | Trống / toàn dấu cách / ngắn: "Lý do hủy cần ít nhất 5 ký tự"; quá dài: "Lý do hủy tối đa 200 ký tự" | Gợi ý của AI, tôi đồng ý. Giữ câu đang có trong mã cho lỗi ngắn; thêm câu riêng cho lỗi dài để "báo rõ sai gì". |
| Q4. Bấm "Giữ lại" rồi mở lại "Hủy lịch" | Ô lý do trống | Gợi ý của AI, tôi đồng ý. Đúng với hành vi hiện có trong mã; "Giữ lại" coi như bỏ thao tác hủy. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: mã ban đầu (do agent viết trước bài này) kiểm `reason.length < 5` trên chuỗi gốc, không cắt dấu cách và không chặn 200 ký tự → 6 dấu cách, "  abcd  ", 201 ký tự đều hủy được lịch; lý do lưu kèm dấu cách thừa. Ngoài ra, chính AI cũng có lúc tự đoán: các phương án Q1–Q4 là do AI đề xuất, không có trong tin nhắn chị Linh.
- Phát hiện bằng cách nào: bấm thử TC02, TC08, TC10, TC12 trên giao diện thật (lần 1), đọc `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao: agent mới sửa riêng `server/index.js`; khôi phục DB từ bản sao lưu, thử lại toàn bộ 12 tiêu chí, cả 12 đạt. Q1–Q4 ghi rõ là gợi ý của AI ở mục 2.

## Sao lưu dữ liệu

| Thời điểm | Tệp | rooms | bookings | Ghi chú |
|---|---|---|---|---|
| Trước khi làm (AI kiểm) | server/data.db | — | — | Chưa tồn tại. Sẽ sao lưu ngay sau lần chạy server đầu tiên, trước khi bấm thử. |
| 15/12/2026, trước khi bấm thử (AI làm) | server/data.db → server/data.db.bak | 3 | 3 | AI chạy `npm install`, nạp `server/db.js` một lần để tạo DB với dữ liệu mẫu (id 1 "Họp nhóm tuần", id 2 "Demo cho khách" của Nam; id 3 "Phỏng vấn" của Hà; cả 3 `cancelled_at`/`cancel_reason` null), rồi chép ra `data.db.bak`. Thêm `server/data.db.bak` và `.env` vào `.gitignore`. |
| Cuối bài (AI so sánh) | server/data.db | 3 | 6 | So với bản sao lưu: rooms giữ nguyên 3. bookings từ 3 lên 6 do lần thử 2 thêm 3 lịch thử (id 4–6). Lịch có sẵn: id 1, 2 đã hủy đúng theo TC05/TC06 (`cancel_reason` "Đổi kế hoạch", "Khách dời lịch"); id 3 "Phỏng vấn" của Hà không đổi. Không dòng nào bị xóa; tên, ngày, giờ của id 1–3 giống bản sao lưu. Muốn về ban đầu: tắt server, chép `data.db.bak` đè `data.db`. |
