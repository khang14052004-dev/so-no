# Đặc tả Interaction & Motion – Done Nha (bản chốt, KHÓA 17/12/2026)

Anh chốt 17/12 (11:10, 11:13), khóa 11:19 sau khi làm rõ hai điểm kỹ thuật (ngoại lệ xổ xuống, kiểm View Transitions theo khả năng). Đây là căn cứ triển khai **sau chuyến Đà Lạt** (sau 12/1/2027).
**Chưa code. Chưa chép token vào `tokens.css` của app. Chưa sửa giao diện thật.** Token đã ghi vào artifact Design System "Done Nha" (bản `1797481203-d97f`, mục README "Chuyển động", hai nhóm token `duration`, `easing`; mục "Biểu đồ" đã sửa cho khớp app: đã thu `yellow`, chưa thu `fill-quiet`).

## 1. Phong cách
Nhẹ nhàng, gọn, phản hồi rõ ràng nhưng không phô diễn. Ưu tiên rõ ràng và dễ dùng hơn đẹp mắt. App không phải lúc nào cũng chuyển động.

- Phản hồi chạm mục tiêu trong 120ms; hiện/ẩn 200–280ms; không gì quá 400ms.
- Mặc định chỉ động `transform` và `opacity`.
- **Ngoại lệ duy nhất: vùng xổ xuống / thu gọn** được động chiều cao hoặc vùng hiển thị (ví dụ `grid-template-rows` 0fr → 1fr, hay `height` đo sẵn) để nội dung bên dưới dời mượt. Không áp dụng chuyển động layout cho thành phần nào khác. Máy yếu hoặc có lỗi hiệu năng thì ưu tiên mở / đóng ngay, không cố giữ hiệu ứng.
- Không bounce mạnh, không phóng to quá mức, không chuyển động trang trí, không chuyển động chạy liên tục.
- Không chuyển động nào được làm chậm thao tác thật: đang chạy hiệu ứng vẫn bấm tiếp được; không chặn chạm (toast, lớp phủ giữ `pointer-events: none` như luật cũ).
- Bắt buộc hỗ trợ `prefers-reduced-motion`: bật thì chỉ mờ dần nhẹ hoặc không chuyển động (bảng ở mục 3).

## 2. Token (đã ghi vào Design System, chưa vào app)

| Token | Giá trị | Dùng cho |
|---|---|---|
| `--motion-duration-press` | 120ms | Phản hồi chạm: nút co nhẹ, đổi màu trạng thái |
| `--motion-duration-enter` | 240ms | Hiện ra: bảng đáy, toast, thanh báo, trang mới |
| `--motion-duration-exit` | 200ms | Ẩn đi: bảng đáy, toast, trang cũ (luôn ngắn hơn lúc hiện) |
| `--motion-duration-expand` | 220ms | Xổ xuống / thu gọn |
| `--motion-easing-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Mọi chuyển động hiện ra, trượt theo lựa chọn, xổ xuống |
| `--motion-easing-exit` | `cubic-bezier(0.3, 0, 1, 1)` | Chỉ dùng khi ẩn đi |

Khi triển khai: chép `tokens.json` từ Design System về `app/design/`, chạy `npm run tokens` (đúng quy trình token hiện có).

## 3. Đợt 1 – phạm vi đã duyệt

| # | Phần | Đặc tả | Khi giảm chuyển động |
|---|---|---|---|
| 1 | **Nút bấm, đang xử lý** | Bấm: co 0,97 trong `press`. Đang xử lý: vòng quay nhỏ trong nút, chữ giữ chỗ (nút không đổi kích thước), **chỉ hiện nếu việc kéo dài hơn 300ms**. Áp cho `btn-*`, chip, dòng danh sách bấm được, ô nhóm màn đầu, cột biểu đồ | Chỉ đổi màu, không co; vòng quay đứng thay bằng chữ "Đang…" |
| 2 | **Nút bị khóa** | **Không lắc.** Bấm thì giải thích lý do rõ ràng (câu gần nút, `aria-live`), như cách hiện có | Như nhau |
| 3 | **Bảng đáy** | Hiện: trượt từ dưới lên + nền mờ dần (`enter`, `standard`). Ẩn: trượt xuống (`exit`, `exit`) | Chỉ mờ dần |
| 4 | **Toast, thanh báo** | Toast: trượt lên 8px + mờ vào; ra thì mờ đi. Toast Hoàn tác có thanh đếm lùi mảnh dưới đáy. Thanh báo (mất mạng, chờ gửi, khoản cần xử lý, đề nghị sửa, Notice) mở ra mượt, nội dung bên dưới dời theo không giật | Chỉ mờ; thanh đếm lùi **đứng yên** và toast có chữ thời gian còn lại, ví dụ "Còn 5 giây" |
| 5 | **Lỗi ô nhập** | **Không lắc.** Viền `danger` + câu lỗi rõ ràng ngay dưới ô, đọc được bằng trình đọc màn hình (`aria-live="polite"`, `aria-invalid`, `aria-describedby`) | Như nhau |
| 6 | **Chuyển trang** | Vào trang con: trang mới mờ vào + trượt 12px từ phải; quay lại: trượt 12px ngược. **Không trượt nguyên màn.** Dùng View Transitions khi trình duyệt có: **kiểm khả năng** (`typeof document.startViewTransition === 'function'`), không dựa vào phiên bản hệ điều hành hay tên trình duyệt; không có thì đổi trang ngay như hiện nay | Chỉ mờ chéo |
| 7 | **Đổi tab thanh menu** | Chỉ mờ chéo nội dung, không trượt. Viên vàng trượt sang mục mới | Đổi ngay, không trượt viên |
| 8 | **Ô chọn (segmented)** | Nền mục đang chọn trượt sang lựa chọn mới (Nợ/Nhóm, Ngày/Tuần/Tháng, Lịch/Số dư/Quỹ, Ghi nợ/Ghi trả, Gửi chung/từng người) | Đổi ngay |
| 9 | **Xổ xuống, thu gọn** | Mở/đóng mượt (`expand`), mũi tên xoay; đây là chỗ duy nhất được động kích thước (mục 1, ngoại lệ); **nội dung bên dưới dịch chuyển mượt, không giật hay nhảy đột ngột** (dòng Theo người, Các đợt trước, Còn ai chưa thu, thẻ Số dư, Đã tất toán) | Mở / đóng ngay |

**Hoãn khỏi Đợt 1:** rung phản hồi Android.

## 4. Đợt 2 (giữ danh sách, sau Đợt 1, cũng sau chuyến)
Danh sách thay đổi (khoản mới trượt vào, xóa thu lại, Hoàn tác quay về) · Số và biểu đồ (cột mọc, vòng vẽ dần, số đếm lên) · Chuyển cảnh liên kết (thẻ polaroid → Chi tiết, ô nhóm → màn nhóm, xem hình lớn) · Khoảnh khắc vui nhẹ (con dấu Done nha, Sòng phẳng, Khóa cân đối) · Kéo để tải lại · Rung Android. Mỗi mục làm theo đúng phong cách và token ở trên; cần anh duyệt lại trước khi làm.

## 5. Cách triển khai (sau chuyến)
1. Nhánh riêng (không làm trên `main`, không đẩy thẳng như việc Sổ nợ).
2. Đưa lên Preview (Staging) để anh dùng 2–3 ngày trên máy thật.
3. Kiểm: 360px, 412px, Android (S24 + một máy yếu), iPhone (Safari và Chrome), chế độ giảm chuyển động; đo khung hình bằng công cụ của Chrome.
4. Chỉ gộp `main` khi anh duyệt.

## 6. Giới hạn
- Không thêm chuyển động ngoài danh sách đã duyệt.
- Không đổi logic nghiệp vụ, API, cơ sở dữ liệu, luồng tiền.
- Chỗ dễ lỗi cần thử kỹ: đóng bảng đáy rồi chuyển màn trong lúc hiệu ứng chạy, bấm hai lần khi bảng đang trượt, nút back của máy với lớp back hiện có (`lib/backLayer.js`), bảng đáy khi bàn phím bật (`useKeyboardSafe`).
