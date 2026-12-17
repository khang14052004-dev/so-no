# Audit bố cục và tổ chức nội dung Done Nha, đối chiếu Apple HIG – Layout and organization

Ngày: 17/12/2026. Bản code: `done-nha` nhánh `so-no-moi`, commit `f08accb`. Chỉ đề xuất, chưa sửa code.
Nguồn Apple: `apple-hig-layout-research.md`.

## 1. Kết luận nhanh
Done Nha khớp Apple ở phần lớn: khối ít và không lồng, danh sách phẳng, segmented tối đa 3 mục, nhãn danh từ, xổ ra có nhớ trạng thái. Có **2 việc nên sửa** (chữ không chép được, tên bị cắt mất số phân biệt), **3 việc nên thống nhất** (mũi tên vào trang con, bố cục Xấp hình tự đổi, kiểu mũi tên xổ), và **1 câu hỏi** về thanh menu 6 mục.

## 2. Đang làm tốt (giữ nguyên)
| Apple | Done Nha | Chỗ |
|---|---|---|
| Khối nhỏ, không lồng khối, tách nhóm bằng khoảng cách | Luật "không khối nổi" 12/11 + khung `.frame` 26/11; trong bảng đáy ép khối về phẳng | `.claude/rules/ui.md` |
| Tiêu đề khối viết hoa kiểu câu, không dấu cuối | `.frame-label` ("Dữ liệu bị xóa", "Sổ riêng còn nợ") | DeleteAccountPage |
| Hình thì dùng hàng/lưới chuẩn, chữ thì dùng danh sách | Xấp hình = hàng ngang vuốt; Lịch tháng = lưới; khoản chi, người, nhóm = danh sách | GroupScreen, XapView |
| Có hiệu ứng khi thêm / xóa mục | `data-just` nháy dòng vừa ghi, xổ bằng `Collapse` | motion.css |
| Danh sách lựa chọn: dấu tích khi chọn | PersonPicker đóng con dấu sticker | peopleParts.jsx |
| Nhớ trạng thái mở/đóng | Thẻ Số dư `dn.bal.open`, "Đã tất toán" `dn.sono.settled` | BalanceTab, SoNoScreen |
| Điều khiển trong khung chỉ tác động khung đó | Nút ghim "Ghi khoản chi" chỉ ở mục Lịch | GroupScreen.jsx:276 |
| Segmented ≤ 6, nhãn danh từ | Mọi segmented 2–3 mục: "Lịch / Số dư / Quỹ", "Nợ / Nhóm, chuyến", "Chia đều / Theo món" | 11 chỗ `<Segmented` |
| Nút (i) chỉ để xem thông tin | Không dùng (i) trong dòng; "Tính sao ra vậy?" là link mở tờ giải thích | balanceShared.jsx:143 |
| Không chia khung trên điện thoại | Một cột, tối đa 480px | base.css:33 |

## 3. Vấn đề

### L1. Chữ trong app không chọn, không chép được (nên sửa)
- **Hiện trạng:** `base.css:8` đặt `user-select: none` cho cả `html, body`; chỉ ô nhập là chọn được.
- **Apple (Labels):** chữ hữu ích như câu báo lỗi, địa chỉ nên cho chọn và chép.
- **Hệ quả:** người dùng không chép được câu báo lỗi để gửi anh, không chép được ghi chú khoản, nội dung xem trước ở Báo nợ, tên nhóm. STK và tin nhắn có nút Chép riêng nên không sao.
- **Lý do đang khóa:** tránh bôi chữ khi nhấn giữ (nhấn giữ người, kéo sắp chip, vuốt dòng). Lý do này đúng, nên không mở cho cả app.
- **Đề xuất:** chỉ mở `user-select: text` cho vùng chữ **không có nhấn giữ**:
  - câu báo lỗi (`[aria-live]`, Notice);
  - tên, ghi chú, lịch sử sửa ở chi tiết khoản (nhóm và Sổ nợ);
  - xem trước tin ở Báo nợ;
  - trang Chính sách.
- **Ưu tiên:** P1, nhỏ, ít rủi ro.

### L2. Tên dài bị cắt mất số phân biệt (nên sửa)
- **Hiện trạng:** tên người cắt ở cuối bằng "…" ở nhiều chỗ: `.sn-row-name`, `.qp-name`, `.mb-tile-name`, `.bn-chip-name`, `.who-name`, `.sn-two-name`.
- Luật trùng tên chốt 28/10 thêm **số ở cuối** ("Lan 2"). Tên dài như "Nguyễn Thị Ngọc Lan 2" cắt thành "Nguyễn Thị Ngọc…", mất đúng chữ số để phân biệt với "Nguyễn Thị Ngọc Lan".
- **Apple (Lists, Outline views):** cắt ở giữa để giữ cả đầu và cuối khi cần phân biệt.
- **Đề xuất:** hàm cắt chung cho tên. Tên kết thúc bằng khoảng trắng + số thì giữ phần số: "Nguyễn Thị… Lan 2". Tên thường vẫn cắt cuối. Làm bằng JS (CSS không cắt giữa được), áp ở các chỗ trên.
- **Ưu tiên:** P1 (dễ chọn nhầm người khi ghi nợ).

### L3. Mũi tên vào trang con không thống nhất (thống nhất)
- **Hiện trạng:**
  - Mũi tên `caret-right` có 4 kiểu: Regular 18 (màn đầu, Tài khoản nhận tiền, Cài đặt nhóm, khung đề nghị sửa); Bold 14 (Tôi, `rows.jsx`, Sổ nợ, Thống kê); Bold 16 (thẻ Số dư); Bold 18 (Lịch tháng, đây là nút đổi tháng).
  - Dòng đi vào trang con lúc có, lúc không có mũi tên:
    - có: dòng hành động ở Tôi, Cài đặt nhóm, Tài khoản nhận tiền;
    - không: dòng nhóm ở màn đầu, dòng khoản chi ở Lịch (anh bỏ 4/11), dòng người ở Sổ nợ, Thông báo.
- **Apple:** đi sâu vào trang con dùng mũi tên › (chỉ báo mở).
- **Đề xuất (không đổi bố cục anh đã chốt):** chia hai loại rõ ràng.
  - **Dòng menu / cài đặt** (chữ + mũi tên, bấm là sang trang khác): luôn có mũi tên, **một kiểu Bold 14 màu `ink-3`**, khớp thang cỡ ở audit icon (B3).
  - **Dòng nội dung** (nhóm, khoản, người, thông báo: có hình hay số tiền bên phải): không mũi tên, như hiện tại. Cả dòng là nội dung bấm được.
  - Ghi luật này vào `ui.md`.
- **Ưu tiên:** P2, làm cùng thang cỡ icon.

### L4. Bố cục Xấp hình nhóm tự đổi tháng ↔ tuần (cân nhắc)
- **Hiện trạng:** nhóm gặp từ 3 buổi/tuần (tính 8 tuần gần nhất) thì Xấp xếp theo **tuần**, ít hơn thì theo **tháng** (`xapPace`, anh chốt 4/11). Nhóm đang ở ngưỡng có thể đổi qua lại giữa các lần mở mà người dùng không bấm gì.
- **Apple (Collections, iOS):** tránh đổi bố cục khi người dùng không yêu cầu.
- **Đề xuất:** giữ cách tự chọn, thêm "độ trễ". Đã sang tuần thì chỉ về tháng khi tần suất xuống dưới **2** buổi/tuần (và ngược lại lên tuần ở 3), để nhóm ở ngưỡng không đổi qua lại.
- **Ưu tiên:** P3. Chờ anh xem có gặp thật không (Cơm trưa).

### L5. Hai nghĩa của mũi tên xổ (ghi nhận, chưa cần đổi)
- **Hiện trạng:** mọi chỗ xổ ra dùng `caret-down`, mở thì xoay 180° thành mũi tên lên. Áp cho: thẻ Số dư, Đã tất toán, Các đợt trước, ghi trả nhanh, từng người ở Báo nợ, Ai trả / Chia ở Thêm khoản chi.
- **Apple:** kiểu xuống → lên là "nút xổ" (mỗi màn một nút). Danh sách nhiều mục xổ thì dùng tam giác › → xuống.
- **Đánh giá:** trên web không ai bắt buộc kiểu Apple. Done Nha dùng **một kiểu cho mọi chỗ**, nhãn rõ, có `aria-expanded`. Đổi sang › ở dòng danh sách sẽ đụng với mũi tên › "vào trang con" ở L3, dễ hiểu nhầm hơn.
- **Đề xuất:** giữ nguyên, ghi vào `ui.md`: "mũi tên xuống = xổ tại chỗ; mũi tên › = sang trang khác".

### L6. Avatar chữ cái thay vì hình người (đã hoãn)
- Apple (Lockups › Monograms) ưu tiên hình người hơn chữ cái đầu. Done Nha dùng chữ cái + 6 màu; hình Google cho thành viên đã hoãn sau chuyến (25/11: cần hàm máy chủ, sửa Chính sách, tùy chọn từng người). Giữ nguyên.

### L7. Màn rộng còn bỏ trống (ý cho sau)
- App tối đa 480px giữa màn; trên máy tính, iPad hai bên trống.
- Apple (Split views): màn rộng có thể chia hai khung (danh sách | chi tiết), tô dòng đang chọn.
- Ứng viên nếu nhiều người dùng máy tính: Sổ nợ (Theo người | chi tiết người), Thông báo. **Sau chuyến**, chỉ khi có số liệu dùng máy tính.

### L8. Dòng Theo người có hai vùng bấm (kiểm, ổn)
- Dòng người ở Sổ nợ: bấm dòng → chi tiết người; nút xổ ở mép phải → ghi trả nhanh; vuốt dòng → Trả hết / Nhắc nợ.
- Apple cảnh báo hai điều khiển sát nhau ở mép phải. Đã đo: nút xổ rộng 44 × cao 56px, là nút riêng có nhãn đọc màn hình "Ghi trả nhanh <tên>". **Đạt**, không đổi.

## 4. Câu hỏi về thanh menu 6 mục (cần anh quyết)
- Apple **Tab views:** tối đa 6 mục. Apple **Tab bars:** ít mục dễ dùng hơn, tránh mục "Thêm".
- Ứng dụng iPhone gốc hiện tối đa **5 mục**, mục thứ 6 bị gom vào "Thêm".
- Done Nha có đúng 6 (Sổ nợ, Chia bill, Nhóm, Báo nợ, Thống kê, Tôi). Không vi phạm vì app web không bị gom, nhưng là mức trần. Ở 360px mỗi mục ~60px.
- Hai lựa chọn:

| | Giữ 6 mục (hiện tại) | Gộp còn 5: Báo nợ vào trong Sổ nợ |
|---|---|---|
| Ưu | Không đổi thói quen; Báo nợ là việc chính, một chạm | Đúng chuẩn iPhone; mỗi mục rộng ~72px; Báo nợ vốn mở từ Sổ nợ (nút Nhắc nợ, vuốt dòng) |
| Nhược | Ở mức trần, thêm mục nữa là quá | Thêm một chạm khi muốn báo nợ hàng loạt; phải đổi luồng anh đã duyệt 27/11 |

Em nghiêng về **giữ 6**: Báo nợ đã có lối vào từ Sổ nợ, và người thử chưa than. Chỉ cần ghi luật "không thêm mục thứ 7".

## 5. Thứ tự đề xuất
| Ưu tiên | Việc | Cỡ |
|---|---|---|
| P1 | L1 mở chép chữ cho vùng nội dung | Nhỏ (CSS) |
| P1 | L2 cắt tên giữ số phân biệt | Nhỏ–vừa (hàm chung + 6 chỗ) |
| P2 | L3 thống nhất mũi tên vào trang con | Nhỏ, làm cùng thang cỡ icon |
| P2 | Ghi luật L3, L5, thanh menu ≤ 6 vào `ui.md` | Nhỏ |
| P3 | L4 độ trễ Xấp tuần/tháng | Nhỏ |
| Sau chuyến | L6 hình người, L7 chia khung màn rộng | Lớn |

L1 và L2 đụng màn nhóm (A–E) ở chi tiết khoản và `who-name`, nên làm trên `so-no-moi` rồi anh thử như mọi việc.

## 6. Cần anh xác nhận
1. Làm L1 và L2 (P1)?
2. L3: chia "dòng menu có mũi tên" và "dòng nội dung không mũi tên" như trên?
3. L4: thêm độ trễ, hay giữ nguyên ngưỡng 3 buổi/tuần?
4. Thanh menu: giữ 6 mục hay gộp Báo nợ vào Sổ nợ?

*Giới hạn: đọc chữ đầy đủ cả 11 trang; hình chỉ xem trực tiếp ở 2 trang, còn lại qua mô tả chữ (đa số là hình macOS/tvOS). Kết luận dựa trên đọc code, chưa chụp màn để đo từng chỗ, trừ nút xổ ở L8 (đo theo CSS).*
