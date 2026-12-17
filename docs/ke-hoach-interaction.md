# Kế hoạch interaction design (chuyển động, phản hồi thao tác) – Done Nha

Lập 17/12/2026 theo lời anh dặn. **Đề xuất, chờ anh duyệt.** Chưa code.

## Hiện trạng (đã rà code 17/12)
- App gần như **không có chuyển động**: bảng đáy (sheet) hiện ra và tắt ngay, toast hiện/tắt ngay, đổi trang và đổi tab không có hiệu ứng, xổ xuống / thu gọn nhảy cục.
- Đã có lẻ tẻ: khối chờ tải nhấp nháy (`dn-pulse`), nút sticker ở Thêm khoản chi co lại khi bấm, nháy viền vàng khi cuộn tới thanh Chờ gửi (`sn-reveal`, `sn-nudge`), rung nhẹ khi nhấn giữ (Android).
- Đã tôn trọng "giảm chuyển động" (`prefers-reduced-motion`) ở vài chỗ; cần làm cho mọi chỗ.

## Nguyên tắc
1. Chuyển động để **giải thích** (cái gì mới xuất hiện, đi đâu, đã xong chưa), không để trang trí.
2. Nhanh: phản hồi chạm ≤ 120ms, hiện/ẩn 200–280ms, không gì quá 400ms. Không bắt người dùng chờ hiệu ứng mới bấm tiếp được.
3. Chỉ động `transform` và `opacity` (mượt trên máy yếu). Không động chiều cao bằng JS từng khung hình.
4. Máy bật "giảm chuyển động" thì chỉ còn mờ dần (fade), không trượt, không nảy.
5. Một bộ thông số chung (token), thêm vào Design System, anh duyệt tên:
   - `motion-fast` 120ms (bấm, đổi màu), `motion-base` 200ms (hiện/ẩn nhỏ), `motion-slow` 280ms (sheet, chuyển trang).
   - `ease-out` (vào), `ease-in` (ra), `ease-spring` (nảy nhẹ cho khoảnh khắc vui).
6. Toast và lớp phủ không chặn chạm (luật cũ giữ nguyên).

## Các phần cần thêm

| # | Phần | Làm gì | Chỗ áp dụng | Đợt |
|---|---|---|---|---|
| 1 | **Nút, chạm** | Bấm: co 0,97 + tối nhẹ; thả: về lại. Nút đang xử lý: vòng quay nhỏ trong nút, chữ giữ nguyên chỗ. Bấm nút đang khóa: lắc nhẹ + chỉ tới câu lý do (như `sn-nudge`, làm chung) | Mọi `btn-*`, chip, dòng danh sách bấm được, ô nhóm màn đầu, cột biểu đồ | 1 |
| 2 | **Bảng đáy (sheet)** | Trượt từ dưới lên + nền mờ dần (280ms); đóng thì trượt xuống. Đợt 2: kéo tay cầm xuống để đóng | Mọi `.sheet` (chọn người, Ghi trả, chọn ngân hàng, loại khoản, hỏi lại xóa…) | 1 (kéo đóng: 2) |
| 3 | **Toast, thông báo** | Toast trượt lên + mờ vào, mờ ra. Toast có Hoàn tác: thanh đếm lùi mảnh cho biết còn bao lâu. Thanh báo (mất mạng, chờ gửi, khoản cần xử lý, đề nghị sửa) mở ra mượt thay vì đẩy cả trang nhảy | `useToast`, OfflineBar, QueueBar, HeldSheet, FixInbox, Notice | 1 |
| 4 | **Báo lỗi ô nhập** | Ô sai số tiền / thiếu tên: viền đỏ + lắc 1 lần, câu lỗi mờ vào | Ghi nhanh, Thêm khoản chi, Góp quỹ, Tài khoản | 1 |
| 5 | **Chuyển trang** | Vào trang con: trượt từ phải (280ms), quay lại: trượt ngược. Đổi tab thanh menu: mờ chéo, không trượt. Dùng View Transitions của trình duyệt (Chrome Android, Safari iOS 18+); máy không hỗ trợ thì đổi ngay như bây giờ | `navigate` trong `app.jsx`, `goBack`, `goTab` | 1 |
| 6 | **Thanh menu** | Viên vàng trượt sang mục mới; ẩn/hiện khi gõ thì trượt xuống/lên | TabBar | 1 |
| 7 | **Xổ xuống, thu gọn** | Mở/đóng mượt (chiều cao + mờ), mũi tên xoay | Dòng Theo người, Các đợt trước, Còn ai chưa thu, thẻ Số dư, Đã tất toán | 1 |
| 8 | **Ô chọn (segmented)** | Nền trắng/navy trượt sang lựa chọn mới | Nợ / Nhóm, Ngày/Tuần/Tháng, Lịch / Số dư / Quỹ, Ghi nợ / Ghi trả, Gửi chung / từng người | 1 |
| 9 | **Danh sách thay đổi** | Khoản vừa ghi: trượt vào + nền vàng nhạt 1 giây. Xóa: dòng thu lại rồi mất. Hoàn tác: dòng quay về chỗ cũ | Xấp hình, Lịch, Sổ nợ Theo người, chi tiết người, Thông báo | 2 |
| 10 | **Số và biểu đồ** | Cột biểu đồ mọc lên khi mở, vòng tỷ lệ thu vẽ dần; đổi kỳ thì cột và số đổi mượt. Số lớn (Đang cho nợ, Số dư) đếm lên nhẹ khi đổi giá trị | Thống kê, thẻ Đang cho nợ, thẻ Số dư nhóm | 2 |
| 11 | **Chuyển cảnh có liên kết** | Bấm thẻ polaroid → hình phóng ra thành chi tiết khoản; bấm ô nhóm → ô bay lên đầu màn nhóm; xem hình lớn phóng từ hình nhỏ | Xấp hình → Chi tiết, Màn đầu → Nhóm, Xem hình bill | 2 |
| 12 | **Khoảnh khắc vui** (nhẹ, theo phong cách sticker vẽ tay) | Done nha: con dấu sticker đóng "cộp" lên thẻ. Thu đủ / Sòng phẳng: sticker nảy nhẹ. Khóa cân đối: ổ khóa bấm lại. Chuyển xong: dấu tích vẽ nét | Thêm khoản chi, Ghi trả hết, Cân đối, Thống kê | 2 |
| 13 | **Rung phản hồi (Android)** | Rung rất ngắn khi lưu thành công, khi lỗi, khi nhấn giữ (đã có). iPhone trình duyệt không cho rung nên bỏ qua | Một hàm dùng chung | 1 |
| 14 | **Kéo để tải lại** | Kéo xuống ở đầu Sổ nợ / màn nhóm để tải lại sổ | Sổ nợ, Nhóm, Thông báo | 2 |

## Chia đợt
- **Đợt 1 (nền tảng + phản hồi thao tác, ít rủi ro):** token chuyển động, mục 1–8 và 13. Chủ yếu là CSS và một lớp bọc quanh `navigate`, không đổi logic tiền, không đổi máy chủ. Ước khoảng 1–1,5 ngày làm + anh thử.
- **Đợt 2 (cảm xúc, liên kết):** mục 9–12 và 14. Đụng nhiều màn, cần thử kỹ trên iPhone và máy Android yếu. Đề xuất **sau chuyến Đà Lạt** (sau 12/1).

## Rủi ro
- Mốc **ngừng thêm tính năng 20/12** và chuyến đi 9/1: đợt 1 vẫn là thay đổi giao diện toàn app, dù không đụng tiền. Đề xuất làm trên bản thử (`so-no-moi`), anh thử 2–3 ngày rồi mới lên `main`, không đẩy thẳng như việc Sổ nợ.
- View Transitions: Safari iPhone dưới iOS 18 không có, khi đó đổi trang như cũ (không lỗi).
- Chuyển động có thể làm máy yếu giật: kiểm trên S24 và một máy cũ, đo bằng công cụ của Chrome.

## Cần anh chọn
1. Duyệt danh sách và cách chia đợt (bỏ / thêm mục nào).
2. Tính cách chuyển động: **nhẹ nhàng, gọn** (gợi ý) hay **vui, nảy nhiều** hơn.
3. Đợt 1 làm ngay trước 20/12 hay để sau chuyến.
