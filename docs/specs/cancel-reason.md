# Spec: Ghi lý do khi hủy lịch

## Vấn đề
Lễ tân không biết vì sao một lịch bị hủy.

## Phạm vi
- Làm: nhập lý do khi hủy lịch ở màn "Lịch của tôi"; lưu cùng lịch đã hủy.
- Không làm: sửa lý do sau khi hủy; màn xem lịch đã hủy; gửi thông báo.

## Hành vi
Bấm "Hủy lịch", nhập lý do, bấm "Chắc chắn hủy".

## Quy tắc đã chốt
Nguồn: `docs/team-messages.md` (tin nhắn chị Linh).

| Mã | Quy tắc | Câu trích |
|---|---|---|
| R1 | Hủy lịch bắt buộc có lý do | "Hủy thì bắt buộc ghi lý do." |
| R2 | Lý do chỉ có dấu cách thì không tính | "Gõ cho có kiểu mấy dấu cách là không tính." |
| R3 | Lý do ít nhất 5 ký tự thật | "Ít nhất 5 ký tự thật, …" |
| R4 | Lý do dài nhất 200 ký tự | "… dài nhất 200 ký tự thôi, …" |
| R5 | Nhập sai thì lịch giữ nguyên, báo rõ sai gì | "Nhập sai thì lịch giữ nguyên, báo rõ sai gì." |
| R6 | Bấm "Giữ lại" thì không có gì thay đổi | "Bấm Giữ lại thì không có gì thay đổi." |

Cách hiểu đã chốt với người duyệt (xem `ai-log.md`, mục 2):
- Đếm ký tự sau khi bỏ khoảng trắng ở đầu và cuối; khoảng trắng giữa chữ vẫn tính. Lưu lý do đã bỏ khoảng trắng đầu/cuối.
- Câu báo lỗi: trống, toàn dấu cách hoặc dưới 5 ký tự → "Lý do hủy cần ít nhất 5 ký tự"; quá 200 ký tự → "Lý do hủy tối đa 200 ký tự".
- Sau "Giữ lại", mở lại "Hủy lịch" thì ô lý do trống.

## Ghi chú về cột "Kết quả thử"
Do **AI thử thay** người làm bài (người làm bài chọn để AI làm thay): script điều khiển trình duyệt Edge headless bấm trên giao diện thật, đọc `npm run show:bookings` sau mỗi tiêu chí. Lần 1 trên mã gốc, lần 2 sau khi sửa `server/index.js`, mỗi lần bắt đầu từ `data.db.bak`. Chi tiết: `evidence/ex03-lan1-ket-qua.md`, `evidence/ex03-lan2-ket-qua.md`.

## Cách thử
- Chạy app theo README, mở http://localhost:5190, bấm "Lịch của tôi" (lịch của Nam).
- Dữ liệu mẫu (`server/data.db` mới tạo): "Họp nhóm tuần" (Phòng Sen, Thứ Hai, 14/12, 09:00–10:00) và "Demo cho khách" (Phòng Mai, Thứ Ba, 15/12, 14:00–15:30).
- "Lỗi" nghĩa là dòng chữ đỏ phía trên danh sách thẻ.
- Xem dữ liệu: `npm run show:bookings`, nhìn hai cột `cancelled_at` và `cancel_reason` ở dòng có `title` tương ứng.
- Chuỗi 200 ký tự: `1234567890` lặp 20 lần. Chuỗi 201 ký tự: chuỗi 200 ký tự thêm `1` ở cuối.
- Thử theo đúng thứ tự STT, vì các tiêu chí hủy thành công làm lịch biến mất.

## Tiêu chí nghiệm thu

| STT | Quy tắc | Cho trước | Khi | Thì | Kết quả thử |
|---|---|---|---|---|---|
| TC01 | R1 (sai), R5 | Thẻ "Họp nhóm tuần" đang hiện | Bấm "Hủy lịch", để trống ô "Lý do hủy", bấm "Chắc chắn hủy" | Hiện lỗi "Lý do hủy cần ít nhất 5 ký tự"; thẻ "Họp nhóm tuần" vẫn hiện. `show:bookings`: dòng "Họp nhóm tuần" có `cancelled_at` và `cancel_reason` là null | Lần 1: Đạt. **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc01-de-trong`) |
| TC02 | R2 (sai), R5 | Thẻ "Họp nhóm tuần" đang hiện | Bấm "Hủy lịch", gõ 6 dấu cách, bấm "Chắc chắn hủy" | Hiện lỗi "Lý do hủy cần ít nhất 5 ký tự"; thẻ vẫn hiện. `show:bookings`: dòng "Họp nhóm tuần" có `cancelled_at`, `cancel_reason` là null | Lần 1: Không đạt (thẻ biến mất, DB lưu 6 dấu cách). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc02-toan-dau-cach`) |
| TC03 | R6 (đúng) | Thẻ "Họp nhóm tuần" đang hiện | Bấm "Hủy lịch", gõ "Đổi kế hoạch", bấm "Giữ lại" | Ô "Lý do hủy" đóng lại, thẻ hiện lại hai nút "Đổi giờ" và "Hủy lịch"; không có lỗi; thẻ vẫn hiện. `show:bookings`: dòng "Họp nhóm tuần" không đổi (null, null) | Lần 1: Không thử được (lịch đã bị hủy ở TC02). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc03-giu-lai`) |
| TC04 | R6 (với lý do sai) | Thẻ "Họp nhóm tuần" đang hiện | Bấm "Hủy lịch", gõ "ab", bấm "Giữ lại", rồi bấm "Hủy lịch" lần nữa | Sau "Giữ lại": không hiện lỗi, thẻ vẫn hiện. Khi mở lại: ô "Lý do hủy" trống. `show:bookings`: dòng "Họp nhóm tuần" không đổi (null, null) | Lần 1: Không thử được (như TC03). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc04a/tc04b`) |
| TC05 | R1, R3 (đúng) | Thẻ "Họp nhóm tuần" đang hiện | Bấm "Hủy lịch", gõ "Đổi kế hoạch", bấm "Chắc chắn hủy" | Thẻ "Họp nhóm tuần" biến mất, không có lỗi, thẻ "Demo cho khách" vẫn hiện. `show:bookings`: dòng "Họp nhóm tuần" có `cancelled_at` là thời điểm vừa hủy, `cancel_reason` = "Đổi kế hoạch" | Lần 1: Không thử được (như TC03). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc05-huy-thanh-cong`) |
| TC06 | R5 (sai rồi sửa đúng) | Thẻ "Demo cho khách" đang hiện | Bấm "Hủy lịch", gõ "abc", bấm "Chắc chắn hủy"; sau đó sửa ô thành "Khách dời lịch", bấm "Chắc chắn hủy" | Lần 1: hiện lỗi "Lý do hủy cần ít nhất 5 ký tự", thẻ vẫn hiện. Lần 2: lỗi mất, thẻ "Demo cho khách" biến mất. `show:bookings`: dòng "Demo cho khách" có `cancel_reason` = "Khách dời lịch" | Lần 1: Đạt. **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc06a/tc06b`) |

## Trường hợp biên

Chuẩn bị (sau TC06): ở màn "Đặt phòng" tạo 3 lịch cho Nam, cùng Phòng Sen, ngày 16/12:
"Thử biên 5" (09:00–10:00), "Thử biên 200" (10:00–11:00), "Thử cắt dấu cách" (11:00–12:00).
Ba lịch này hiện trong "Lịch của tôi".

| STT | Quy tắc | Cho trước | Khi | Thì | Kết quả thử |
|---|---|---|---|---|---|
| TC07 | R3 (sai, 4 ký tự) | Thẻ "Thử biên 5" đang hiện | Bấm "Hủy lịch", gõ "Hoãn", bấm "Chắc chắn hủy" | Hiện lỗi "Lý do hủy cần ít nhất 5 ký tự"; thẻ vẫn hiện. `show:bookings`: dòng "Thử biên 5" có `cancelled_at`, `cancel_reason` là null | Lần 1: Đạt. **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc07-4-ky-tu`) |
| TC08 | R2, R3 (sai, 4 ký tự thật kèm dấu cách) | Thẻ "Thử biên 5" đang hiện | Bấm "Hủy lịch", gõ "  abcd  " (2 dấu cách, abcd, 2 dấu cách), bấm "Chắc chắn hủy" | Hiện lỗi "Lý do hủy cần ít nhất 5 ký tự"; thẻ vẫn hiện. `show:bookings`: dòng "Thử biên 5" vẫn null, null | Lần 1: Không đạt (lịch bị hủy). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc08-4-ky-tu-kem-dau-cach`) |
| TC09 | R3 (đúng, đúng 5 ký tự) | Thẻ "Thử biên 5" đang hiện | Bấm "Hủy lịch", gõ "Hoãn!", bấm "Chắc chắn hủy" | Thẻ "Thử biên 5" biến mất, không có lỗi. `show:bookings`: dòng "Thử biên 5" có `cancel_reason` = "Hoãn!" | Lần 1: Không thử được (lịch đã bị hủy ở TC08). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc09-dung-5-ky-tu`) |
| TC10 | R4 (sai, 201 ký tự), R5 | Thẻ "Thử biên 200" đang hiện | Bấm "Hủy lịch", dán chuỗi 201 ký tự, bấm "Chắc chắn hủy" | Hiện lỗi "Lý do hủy tối đa 200 ký tự"; thẻ vẫn hiện. `show:bookings`: dòng "Thử biên 200" có `cancelled_at`, `cancel_reason` là null | Lần 1: Không đạt (lịch bị hủy, không có lỗi). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc10-201-ky-tu`) |
| TC11 | R4 (đúng, đúng 200 ký tự) | Thẻ "Thử biên 200" đang hiện | Bấm "Hủy lịch", dán chuỗi 200 ký tự, bấm "Chắc chắn hủy" | Thẻ "Thử biên 200" biến mất, không có lỗi. `show:bookings`: dòng "Thử biên 200" có `cancel_reason` là chuỗi 200 ký tự (`1234567890` × 20) | Lần 1: Không thử được (lịch đã bị hủy ở TC10). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc11-dung-200-ky-tu`) |
| TC12 | R2 (đúng, có dấu cách đầu/cuối) | Thẻ "Thử cắt dấu cách" đang hiện | Bấm "Hủy lịch", gõ "   Khách hoãn   " (3 dấu cách mỗi bên), bấm "Chắc chắn hủy" | Thẻ "Thử cắt dấu cách" biến mất, không có lỗi. `show:bookings`: `cancel_reason` = 'Khách hoãn' (không có dấu cách ở đầu/cuối) | Lần 1: Không đạt (DB lưu kèm dấu cách). **Lần 2: Đạt** (ảnh `evidence/ex03-lan2-tc12-cat-dau-cach`) |
