# Audit hệ thống icon Done Nha, đối chiếu Apple HIG – Icons

Ngày 17/12/2026. Rà trên mã nhánh `so-no-moi` (`done-nha` `f08accb`) và bản giả lập (`?mock=1`, khung 412px). Chỉ đề xuất: không sửa code, không đổi icon.

Phần tóm tắt trang Apple ở `apple-hig-icons-research.md`. Ký hiệu nguồn:
- **[Apple]** là ý của trang Apple.
- **[Nhận xét]** là cách em hiểu.
- **[Done Nha]** là đề xuất riêng cho app.

## 1. Tóm tắt Apple HIG (rất ngắn)
Trang Apple chia ý thành bốn phần:
- **Định nghĩa.** Icon giao diện nói **một ý**, hình gọn, màu do ngữ cảnh tô.
- **Hình và nét.**
  - Tối giản, dùng ẩn dụ quen.
  - Nhất quán cỡ, mức chi tiết, độ dày nét, góc nhìn.
  - Độ đậm icon khớp chữ bên cạnh.
  - Canh giữa thị giác bằng khoảng đệm.
- **Cách dùng.**
  - Chỉ vẽ bản "đang chọn" khi cần.
  - Hình bao quát mọi người.
  - Chỉ đưa chữ vào icon khi bắt buộc.
  - Dùng vector.
  - Có nhãn thay thế cho trình đọc màn hình.
  - Không vẽ lại phần cứng Apple.
- **Bảng tham chiếu.** Có bảng "Standard icons" ghép hành động phổ biến với symbol (Done = dấu tích, Close = X, Delete = thùng rác, Undo = mũi tên chữ U, Share = hộp mũi tên lên, Search = kính lúp…). Mục Document icons của macOS dạy giảm chi tiết ở cỡ nhỏ và chừa lề khoảng 10%.

## 2. Nguyên tắc áp dụng được
Bảng nguyên tắc → ý nghĩa → khả năng áp dụng: `apple-hig-icons-research.md` mục 3.

Năm nguyên tắc dùng làm thước đo cho audit này:
1. **Nghĩa.** Một hình, một nghĩa.
2. **Nhất quán.** Cỡ, nét, họ hình.
3. **Nhận biết.** Hình gọn ở cỡ nhỏ.
4. **Canh chỉnh.** Canh giữa thị giác.
5. **Trợ năng.** Nhãn thay thế và ẩn icon trang trí.

## 3. Hiện trạng hệ thống icon

### 3.1 Kỹ thuật

| Mục | Hiện trạng | File |
|---|---|---|
| Thư viện | Phosphor 2.1.1 (MIT), chỉ chép icon đang dùng: 69 tên; 14 tên chỉ có Regular | `app/src/icons/phosphor.js` |
| Component | `Icon` (viewBox 256, `fill=currentColor`, `aria-hidden` khi không có `label`) | `app/src/components/Icon.jsx` |
| Họ thứ hai | `StrokeIcon`: icon nét chép từ Figma (11 tên: time, lock, lock-done, lock-add, send, paid, receive, check, hourglass, exchange, question). Nét tính theo px trên màn (1,2 / 1,25) | `components/StrokeIcon.jsx`, `icons/stroke.js` |
| Họ thứ ba | Icon vẽ riêng ở thanh menu: `DnNotebook` (Sổ nợ), `DnReceipt` (Chia bill, có dấu %). Vẽ thẳng trong component, không nằm trong `phosphor.js` | `components/TabBar.jsx` |
| Sticker | SVG vẽ tay (rough.js) cho loại khoản, minh họa, nút ở thẻ Thêm khoản chi. Tách vai rõ với icon | `assets/stickers/`, `lib/stickers.js` |
| Màu | Luôn `currentColor`; màu lấy từ chữ của thành phần cha (token) | n/a |
| Quy tắc đang có | Regular mặc định; Bold cho dấu ≤18px; Fill cho mục đang chọn ở thanh menu (chốt 24/10) | `.claude/rules/ui.md`, Design System › Biểu tượng |

**Cỡ đang dùng** (đếm `size={…}` của `<Icon>`):

| Cỡ (px) | 18 | 20 | 16 | 14 | 22 | 24 | 26 | 28 | 12 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|
| Số chỗ | 69 | 29 | 27 | 19 | 13 | 4 | 3 | 2 | 2 | 1 |

**Độ đậm:**
- `weight="bold"` ở 70 chỗ.
- `weight="fill"` ở 1 chỗ (TabBar, động).
- Còn lại là Regular.

**Icon dùng nhiều nhất:** `x` 22, `caret-right` 14, `check` 13, `plus` 12, `caret-down` 11, `qr-code` 8, `pencil-simple` 8.

**Trợ năng:**
- 16/16 nút chỉ có icon có `aria-label` (quét mọi `<button>` chứa `Icon`/`StrokeIcon` mà không có chữ).
- Icon không nhãn tự có `aria-hidden`.
- Thanh menu: mục chưa chọn chỉ hiện icon và có `aria-label`; mục đang chọn hiện chữ và có `aria-current`.

**Trạng thái (theo Quy ước tương tác bản 3):**
- Nhấn: co 0,96 hay tối 0,92 khi giảm ảnh động.
- Chưa bấm được: `aria-disabled`, mờ.
- Chờ: `aria-busy`, vòng quay sau 300ms.
- Đã chọn: viên trượt, `data-on`, Fill ở thanh menu.
- Thành công: dấu tích trên nút.
- Lỗi: viền đỏ cộng câu báo.
- Chờ gửi: nhãn chữ "Chờ gửi" (`WaitTag`, không icon).

### 3.2 Thiết kế: nhận xét theo 6 trục

| Trục | Nhận xét (bằng chứng) |
|---|---|
| Ý nghĩa | Phần lớn đúng quy ước: `x` đóng, `trash` xóa, `pencil-simple` sửa, `magnifying-glass` tìm, `calendar-blank` ngày, `copy` chép, `caret-left` quay lại. Có 3 chỗ lệch nghĩa (mục 4: A1, A2, A3). |
| Nhất quán | Ba họ hình. 10 cỡ. Dấu `x` có 5 cỡ (12, 14, 16, 18, 22), dấu `check` 6 cỡ (12–28). Cùng ý "chờ" có đồng hồ cát Figma và đồng hồ cát Phosphor. |
| Nhận biết | Glyph Phosphor rõ ở 16–24px. `hand-coins` (Vai trò › thủ quỹ, 22px) nhiều chi tiết. Mặt cảm xúc của Xấp hình là sticker nên được phép chi tiết. |
| Canh chỉnh | Glyph canh giữa hình học trong ô tròn, ví dụ máy bay giấy ở thanh menu, `download-simple`. Chưa thấy chỉnh đệm thị giác (Apple khuyên làm với icon lệch). Khoảng icon–chữ trong nút 6–8px, ổn. |
| Tương tác | Nút có icon theo quy ước bản 3 (co/tối khi nhấn, `aria-busy`, dấu tích khi xong). Icon trang trí (ô icon ở Tôi, Vai trò) nằm trong dòng bấm được nên không bị hiểu nhầm là nút riêng. |
| Trợ năng | Tốt về nhãn. Ô bấm: nút Xấp hình \| Lịch tháng 44×36px, nút đóng bảng 40×40px, dưới mức 44px thường dùng. *(Mức 44px là chuẩn chung Apple/WCAG mà em biết, không nằm trong trang Icons.)* Màu không đứng một mình: trạng thái chờ luôn có chữ. |

Hình chụp minh họa (bản giả lập, 412px): `img/so-no.jpg`, `img/so-no-nguoi.jpg`, `img/nhom-lich.jpg`, `img/nhom-so-du.jpg`, `img/toi.jpg`, `img/tabbar.jpg`.

## 4. Danh sách vấn đề

Ký hiệu đánh giá: ✅ Đã tốt · ⚠️ Cần cải thiện · ❌ Cần thay thế · ⏳ Chưa có.

| # | Vị trí | Icon hiện tại | Đánh giá | Vấn đề | Đề xuất | Bằng chứng |
|---|---|---|---|---|---|---|
| A1 | Tôi › dòng đồng bộ khi còn khoản chờ gửi, có mạng | `arrow-counter-clockwise` | ❌ | Mũi tên tròn ngược đọc là "hoàn tác / quay lại", không phải "đang gửi lên". Cùng hình là "Bước trước" ở Tổng kết. | `cloud-arrow-up` (đang gửi), giữ `cloud-slash` khi mất mạng | `screens/moi/ToiScreen.jsx:112`; `TripRecapScreen.jsx:450,456` |
| A2 | Tổng kết chuyến › Bước trước / Bước sau | `arrow-counter-clockwise` (bản sau lật ngang) | ⚠️ | Đúng nghĩa nhưng trùng hình với A1; Apple dùng mũi tên chữ U cho Undo/Redo | `arrow-u-up-left` / `arrow-u-up-right` | `TripRecapScreen.jsx:450–456` |
| A3 | `Notice` mặc định | `warning` | ❌ | 20 chỗ dùng mặc định, có cả thông báo trung tính ("Chưa có Sổ riêng.", "Trong Zalo chỉ xem được thẻ mời…") và lúc **đang tải** ("Đang mở Sổ nợ…" trong khung đỏ). Cảnh báo bị "nhờn". | Bỏ mặc định; bắt buộc chọn `info` / `warning` / `danger` / `offline`. Đang tải dùng chữ thường, không dùng khung đỏ. | `components/ui.jsx:95`; `SoNoHistory.jsx:970`; `SoNoScreen.jsx:1547,1562`; `InviteScreen.jsx:372` |
| A4 | Nhắc "chưa lưu bằng Google" | Sổ nợ: `warning`; Nhóm: `info` | ⚠️ | Cùng một rủi ro (mất dữ liệu khi đổi máy) mà hai hình khác nhau | Dùng một hình ở mọi nơi (đề xuất `warning`) | `SoNoScreen.jsx:653`; `GroupScreen.jsx:263`; hình `img/so-no.jpg`, `img/nhom-so-du.jpg` |
| B1 | Thẻ Số dư, Cân đối, Thống kê, Chi tiết khoản › "chờ xác nhận" | `StrokeIcon hourglass` | ⚠️ | Chỗ khác dùng `hourglass` Phosphor; hai hình đồng hồ cát | Một hình cho "chờ người khác" | `BalanceTab.jsx:225,232`; `SettleScreen.jsx:235`; `ThongKeScreen.jsx:408`; `ExpenseDetail.jsx:447` |
| B2 | Thẻ Số dư | `StrokeIcon` (nét 1,25) cạnh `caret-down` Phosphor Bold | ⚠️ | Hai họ hình, hai độ dày trong một khối | Giữ icon Figma theo chốt 15/12, nhưng mũi tên xổ cũng lấy nét cùng họ (hoặc Regular) | `BalanceTab.jsx:202–206`; `img/nhom-so-du.jpg` |
| B3 | Dấu đóng `x` | 12/14/16/18/22px | ⚠️ | 5 cỡ cho một nghĩa | 18 trong nút đóng bảng; 14 trong chip; 16 trong ô nhập | `grep 'name="x"'` |
| B4 | Dấu tích `check` | 12–28px, Bold | ⚠️ | 6 cỡ; dấu 12px ở Cân đối nhỏ so với chữ | 14 trong dòng; 18 trong ô chọn; 28 chỉ ở minh họa lớn | `SettleScreen.jsx:282`; `groupShared.jsx:123` |
| B5 | Chọn người | Phosphor `check` (Thêm khoản chi), sticker con dấu (Sổ nợ, Chia bill), nền xanh (cũ) | ⚠️ | "Đã chọn" có 2–3 cách thể hiện | Chấp nhận có chủ ý (sticker ở màn mới, chốt 12/11). Ghi rõ vào quy ước, áp dần cho A–E | `ExpenseSheet.jsx:534,578`; `PersonPicker.jsx` |
| B6 | `caret-right` cuối dòng | 14/16/18px, nửa Bold nửa Regular | ⚠️ | Mũi tên dòng không đều | 16px Regular cho mọi dòng | `grep 'name="caret-right"'` |
| C1 | Vai trò › thủ quỹ | `hand-coins` 22px | ⚠️ | Nhiều chi tiết ở cỡ nhỏ | Giữ hình, đẩy lên 22 có đệm, hoặc đổi `coins` | `roleShared.jsx`, `rows.jsx:11` |
| C2 | Nút Xấp hình \| Lịch tháng | `dn-stack`, `calendar-blank` 20px, ô 44×36 | ⚠️ | Vùng bấm thấp hơn 44px | Giữ hình (chốt 24/10), nới vùng bấm vô hình bằng `::after` như nút Mã QR | `styles/base.css:313`; `GroupScreen.jsx:325` |
| C3 | Nút đóng bảng | `x` Bold 18 trong ô 40×40 | ⚠️ | Vùng bấm 40px | Nới vùng bấm vô hình lên 44px, không đổi hình | `styles/base.css:554` |
| C4 | Thanh menu › Báo nợ (máy bay giấy), Chia bill (hóa đơn %) | 24px | ⚠️ | Hình lệch (nặng một phía) canh giữa hình học | Đo, chỉnh đệm thị giác vài px (Apple: canh giữa thị giác) | `TabBar.jsx` |
| D1 | Thanh menu, 6 mục | Tự vẽ ×2 + Phosphor ×4; Fill khi chọn | ✅ | Đúng "chỉ làm bản chọn khi cần"; có nhãn | Giữ | `TabBar.jsx:100–110` |
| D2 | Quay lại / Đóng / Sửa / Xóa / Tìm / Chép / Ngày | `caret-left`, `x`, `pencil-simple`, `trash`, `magnifying-glass`, `copy`, `calendar-blank` | ✅ | Khớp quy ước phổ biến (bảng Standard của Apple) | Giữ | `ui.jsx:21`, … |
| D3 | Hoàn tác | Chữ + vạch đếm lùi, không icon | ✅ | Đúng quy ước bản 3; chữ rõ hơn icon | Giữ | `UndoCountdown.jsx` |
| D4 | Chờ gửi | Nhãn chữ "Chờ gửi" / "Chưa gửi được" | ✅ | Trạng thái nói bằng chữ, không chỉ màu | Giữ; không thêm icon | `WaitTag.jsx` |
| D5 | Màn trống | Sticker vẽ tay (vd `het-no` ở Báo nợ) | ✅ | Đúng vai minh họa | Giữ | `BaoNoScreen.jsx` |
| D6 | Chia sẻ | `share-network` (3 chấm nối) | ⚠️ | Người dùng iPhone quen hộp có mũi tên lên; Android quen 3 chấm | Cần anh chọn: giữ một hình cho mọi máy, hay đổi theo máy | `SettleScreen.jsx:420`, `QrTicket.jsx` |
| D7 | Thêm khoản chi › Ai trả, Chia, loại khoản | Avatar, sticker nhóm bạn, sticker loại | ✅ | Nội dung dùng sticker, thao tác dùng chữ; đúng vai | Giữ | `ExpenseSheet.jsx` |
| D8 | Sổ nợ › vuốt dòng (Trả hết, Nhắc nợ) | Chỉ chữ | ✅ | Chữ rõ nghĩa; thêm icon không giúp gì | Giữ | `SwipeRow.jsx` |
| E1 | Trạng thái "Đang chờ" của nút | Vòng quay sau 300ms | ✅ | Theo bản 3 | Giữ | `motion.css` |
| E2 | Bảng nghĩa icon (một hành động ↔ một hình) | Chưa có văn bản | ⏳ | Dễ tái phạm A1–A4 khi thêm màn | Thêm vào Design System › Biểu tượng | n/a |

## 5. Bảng icon mapping đề xuất

| Chức năng | Icon hiện tại | Icon đề xuất | Lý do |
|---|---|---|---|
| Đang gửi lên (còn khoản chờ, có mạng) | `arrow-counter-clockwise` | `cloud-arrow-up` | Cùng họ với `cloud`, `cloud-slash` đang dùng ở dòng này; không trùng nghĩa hoàn tác |
| Mất mạng | `cloud-slash` | Giữ | Đã nhất quán |
| Đã gửi hết | `cloud` | `cloud-check` (tùy chọn) | Nói "xong", không chỉ "có mây" |
| Bước trước / Bước sau (Tổng kết) | `arrow-counter-clockwise` (+ lật) | `arrow-u-up-left` / `arrow-u-up-right` | Đúng ẩn dụ Undo/Redo phổ biến |
| Thông báo thông tin | `warning` (mặc định) | `info` | Không báo động sai |
| Cảnh báo rủi ro (mất dữ liệu, chưa lưu) | `warning` / `info` lẫn lộn | `warning` | Một rủi ro, một hình |
| Lỗi | `warning` + khung đỏ | `warning-circle` + khung đỏ | Khác cảnh báo ở hình, không chỉ màu |
| Mất mạng (Notice) | `cloud-slash` | Giữ | Đã đúng |
| Chờ người khác xác nhận | `hourglass` (2 họ) | Một họ: `StrokeIcon hourglass` | Thẻ Số dư đã chốt họ này |
| Chờ gửi (của mình) | Nhãn chữ | Giữ chữ | Bản 3: nhãn tại dòng |
| Thủ quỹ | `hand-coins` | Giữ, hoặc `coins` | Bớt chi tiết ở 22px |
| Chia sẻ | `share-network` | Chờ anh chọn | Thói quen khác nhau theo máy |

## 6. Hệ thống icon thống nhất (đề xuất)

### A. Phong cách
- **Outline (Regular)** là mặc định. **Fill** chỉ cho mục đang chọn ở thanh menu. **Bold** chỉ cho dấu nhỏ ≤ 16px nằm trong chữ hay chip. *(Giữ chốt 24/10; chỉ hạ ngưỡng Bold từ 18 xuống 16.)*
- **Nét:**
  - Phosphor Regular ở 24px ra nét khoảng 1,5px; ở 20px khoảng 1,25px; ở 18px khoảng 1,1px.
  - `StrokeIcon` đặt nét theo px trên màn (1,2–1,25), nên đặt cạnh Phosphor 20px là cùng nét.
  - Không đặt `StrokeIcon` cạnh Phosphor Bold.
- **Màu:** luôn `currentColor`, theo token của chữ đi kèm. Icon trạng thái mang màu của trạng thái (đỏ lỗi, xanh lá xong), và luôn có chữ đi kèm.
- **Icon và nhãn:**
  - Hành động chính có chữ, icon chỉ phụ.
  - Nút chỉ có icon dành cho các hành động quen (đóng, quay lại, cài đặt, chuông, Mã QR, đổi kiểu xem) và luôn có `aria-label`.

### B. Thang cỡ (4 bậc)

| Bậc | Cỡ | Dùng cho |
|---|---|---|
| xs | 14 | Dấu trong chữ, chip, nhãn (tích, đóng trong chip, khóa nhỏ) |
| sm | 18 | Dòng danh sách, nút nhỏ, mũi tên xổ |
| md | 20 | Nút, tiêu đề trang, thông báo |
| lg | 24 | Thanh menu |
| Ngoại lệ có tên | 26–28 | Ô minh họa lớn (thẻ mời, dấu tích hoàn tất). Ghi tên chỗ dùng. |

### C. Trạng thái icon (theo Quy ước tương tác bản 3; không thêm cách phản hồi mới)

| Trạng thái | Cách thể hiện | Ghi chú |
|---|---|---|
| Mặc định | Regular, màu chữ | n/a |
| Nhấn | Do nút lo: co 0,96 / tối 0,92 | Icon không tự động riêng |
| Đã chọn | Thanh menu: Fill + viên vàng; Segmented: viên trượt; danh sách chọn người: dấu tích (Phosphor ở A–E, sticker ở màn mới) | Đúng HIG "chỉ làm bản chọn khi cần" |
| Chưa bấm được | Mờ theo nút + câu lý do | Không đổi hình icon |
| Thành công | Dấu tích trên nút ~0,9 giây | Chỉ khi máy chủ đã nhận |
| Lỗi | Khung đỏ + `warning-circle` + câu báo | Không lắc |
| Đang chờ | Vòng quay sau 300ms trên nút | Không dùng icon tĩnh |
| Chờ gửi | Nhãn chữ "Chờ gửi" tại dòng; thanh trên có `cloud-slash` / `cloud-arrow-up` | Không dấu tích, không icon "xong" |
| Chờ người khác | `hourglass` (một họ) + chữ "chờ … xác nhận" | Phân biệt với Chờ gửi |

### D. Quản lý
- **Tên:** giữ tên gốc Phosphor. Icon tự vẽ có tiền tố `dn-` và nằm cùng `phosphor.js`; nên chuyển `DnNotebook`, `DnReceipt` ra khỏi `TabBar.jsx` vào cùng chỗ khi có dịp. Icon nét Figma giữ ở `stroke.js`, chỉ dùng cho nhóm "trạng thái tiền".
- **Cỡ:** về sau có thể thêm hằng `ICON = { xs: 14, sm: 18, md: 20, lg: 24 }` để không ghi số rời.
- **`Notice`:** bỏ icon mặc định, bắt buộc truyền loại.
- **Thêm icon mới:**
  1. Kiểm bảng nghĩa (E2) trước.
  2. Nếu có sẵn hình cho nghĩa đó thì dùng lại.
  3. Nếu cần hình mới, chọn Phosphor Regular cùng bậc cỡ.
  4. Chỉ tự vẽ khi Phosphor không có hình đúng nghĩa.
- **Không đổi thư viện:** chưa có bằng chứng Phosphor thiếu hay sai; các vấn đề trên đều là cách dùng.

## 7. Thứ tự ưu tiên

| Mức | Việc | Ảnh hưởng | Đụng code |
|---|---|---|---|
| **P1** | A1 đổi icon dòng đồng bộ | Hiểu sai trạng thái tiền chờ gửi | 1 dòng |
| **P1** | A3 Notice bỏ mặc định `warning`; "Đang mở Sổ nợ…" không dùng khung đỏ | Cảnh báo sai, gây lo | ~20 chỗ truyền `icon` |
| **P1** | A4 một hình cho "chưa lưu bằng Google" | Cùng rủi ro, khác tín hiệu | 1 dòng (màn nhóm là A–E) |
| **P2** | A2 icon Bước trước / sau | Nhất quán nghĩa | 2 dòng |
| **P2** | B1, B2 một họ đồng hồ cát; mũi tên xổ thẻ Số dư cùng nét | Nhất quán | Vài dòng |
| **P2** | B3, B4, B6 thang cỡ cho `x`, `check`, `caret-right` | Chất lượng thị giác | Nhiều chỗ, cơ học |
| **P2** | C2, C3 vùng bấm 44px (không đổi hình) | Bấm trúng | CSS |
| **P2** | E2 bảng nghĩa icon trong Design System | Ngăn tái phạm | Tài liệu |
| **P3** | C1 `hand-coins`; C4 canh giữa thị giác; D6 icon chia sẻ | Tinh chỉnh | Nhỏ |

Màn nhóm (A–E) đang được thử. Đề xuất làm P1 trước chuyến (rất ít rủi ro), P2–P3 sau 12/1/2027.

## 8. Cần anh xác nhận trước khi làm
1. Đồng ý ba việc P1 (A1, A3, A4)? Nếu đồng ý thì làm trên `so-no-moi`.
2. Thang cỡ 4 bậc 14 / 18 / 20 / 24 và hạ ngưỡng Bold xuống ≤ 16px?
3. Nới vùng bấm vô hình (không đổi hình) cho nút Xấp hình \| Lịch tháng và nút đóng bảng?
4. Icon chia sẻ: giữ `share-network` cho mọi máy hay đổi theo máy (iPhone hộp mũi tên lên, Android 3 chấm)?
5. "Đã chọn" trong danh sách người: thống nhất về con dấu sticker cho cả màn nhóm (sau 12/1), hay giữ dấu tích Phosphor ở A–E?
6. Số đỏ trên chuông: chỉ đếm việc **Cần bạn** (theo Apple: huy hiệu đỏ chỉ cho tin quan trọng), hay giữ đếm cả Mới cập nhật như hiện tại?

## 9. Bổ sung sau khi đọc trang gốc trên Chrome (17/12)
Đã xem từng hình của trang Icons và đọc thêm SF Symbols, Tab bars, Accessibility (chi tiết: `apple-hig-icons-research.md` mục 2.6–2.7). Kết luận audit **không đổi**, có thêm căn cứ:
- **B1/B2 (nét không đều):** hình "cùng một độ dày nét" của Apple là đúng lỗi này. Giữ ưu tiên.
- **A1 (Bước trước/sau):** Apple dùng mũi tên chữ U cho Hoàn tác/Làm lại → đổi sang `arrow-u-up-left/right` có căn cứ trực tiếp.
- **Thanh menu:** Apple khuyên thanh tab dùng **bản đặc** và luôn có nhãn chữ → cách Fill + nhãn của Done Nha đúng; không cần đổi.
- **Chuông (huy hiệu đỏ):** Apple chỉ dùng huy hiệu đỏ cho tin quan trọng. Số đỏ trên chuông đang cộng cả "Mới cập nhật"; nên cân nhắc chỉ đếm **Cần bạn** (câu hỏi mới, thêm vào mục 8).
- **C2/C3 (ô bấm):** Apple: mặc định 44×44pt, tối thiểu 28×28pt. 44×36 và 40×40 qua mức tối thiểu nhưng dưới mặc định → hạ xuống P3, vẫn nới vùng bấm cho đúng luật ≥ 44px của Done Nha.
- **Trạng thái không dùng được:** SF Symbols dùng biến thể gạch chéo; Done Nha đã có `push-pin-slash`, có thể dùng cùng kiểu cho các chỗ "tắt" khác khi cần.

*Giới hạn: ảnh chụp app lấy từ bản giả lập, không phải máy thật. Chưa đọc các trang Inclusion, VoiceOver, Right to left (ít liên quan vì app chỉ tiếng Việt).*
