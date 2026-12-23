> **LƯU TRỮ, không dùng làm luật.** Quyết định đang áp dụng: `CLAUDE.md` ở gốc repo (gộp 23/12/2026). Nội dung dưới giữ nguyên văn.

# Kế hoạch theo tuần tới 28/12/2026

Lập 24/10/2026. **Đề xuất, anh duyệt.** Kế hoạch tổng nằm ở tài liệu claude.ai "Done Nha – kế hoạch đến tháng 1/2027"; file này là việc cụ thể theo tuần.
Xong việc nào thì đánh dấu [x] và ghi ngày. Đổi thứ tự thì ghi lý do một dòng.

Mốc cứng: pha 1 thiết kế xong **25/10** · pha 2 từ **26/10** · ngừng thêm tính năng **20/12** · app sẵn sàng **28/12** · đi Đà Lạt tối **2/1/2027**.

Cột "Model": gợi ý để đỡ tốn token. Opus cho việc khó, dễ sai đắt (tiền, SQL, bảo mật, giao diện kiểu mới); Sonnet cho việc theo khuôn đã có.

## Pha 1 – thiết kế (tới 25/10)

| | Việc | Ai | Model |
|---|---|---|---|
| [ ] | Anh duyệt bàn giao Lịch (`07-handoff/lich-nhom-chuyen.md`) | Anh | – |
| [x] | Anh trả lời 3 câu hỏi Xấp ảnh (`docs/de-xuat-xap-anh.md`) | Anh | – |
| [x] | Vẽ Xấp ảnh cho chuyến trên bảng bấm thử + 4 bảng tĩnh (canvas 211); thêm `PhotoStack` vào Design System (bản 20) | Claude | Opus (kiểu mới) |
| [x] | Bảng thử icon Phosphor (phương án C) trên canvas 212 | Claude | Sonnet |
| [x] | Anh chọn nét Regular (24/10) | Anh | – |
| [x] | Thay icon sang Phosphor Regular ở bảng bấm thử + Design System, chụp lại 104 bảng (canvas 213, DS 21) | Claude | Sonnet |
| [x] | Vẽ riêng Sổ nợ + Chia bill (bo tròn, Chia bill có dấu %), chụp lại 104 bảng (canvas 214, DS 22) | Claude | Sonnet |
| [x] | Xấp hình vẽ riêng, nút đổi kiểu xem chỉ icon, đổi chữ "ảnh" → "hình" (canvas 216, DS 23) | Claude | Sonnet |
| [x] | Sổ nợ + Chia bill chỉnh thành hình chữ nhật đứng như bảng cũ, chụp lại 104 bảng (canvas 217, DS 24) | Claude | Sonnet |
| [x] | Thẻ đầu Lịch chuyến thu gọn còn tổng tiền, nhãn "Cái hậu quả của nhóm"; xếp lại canvas (canvas 218, DS 25) | Claude | Sonnet |
| [x] | Lối tắt chi theo từng nhóm ở Ghi nhanh, công tắc ẩn/hiện trong Cài đặt Ghi nhanh; thêm bảng DN-SoNo-LoiTat (canvas 219, DS 26, 105 bảng) | Claude | Sonnet |
| [x] | Lịch sử giao dịch ở Sổ nợ tổng (5 khoản mới nhất + màn xem tất cả, lọc Khoản nợ / Khoản trả); thêm 2 bảng, xếp lại canvas (canvas 220, DS 27, 107 bảng) | Claude | Sonnet |
| [x] | Anh xác nhận: giữ Lịch sử giao dịch ở Sổ nợ tổng, sau này chỉnh vị trí; ý chính là lịch sử các đợt trước trong chi tiết người | Anh | – |
| [x] | Mục "Các đợt trước" trong chi tiết một người + dữ liệu mẫu đợt cũ; thêm bảng DN-Nguoi-DotTruoc (canvas 221, DS 28, 108 bảng) | Claude | Sonnet |
| [x] | Cờ "có thể thiếu dòng" ở Các đợt trước: để sau chuyến (anh ok 26/10) | Anh | – |
| [x] | Lối tắt Ghi nhanh tối đa 3 dòng, nhóm ghi gần nhất đứng trên (anh ok 26/10; canvas 222) | Anh | – |
| [x] | Thẻ đầu Lịch Cơm trưa giữ 3 số (anh ok 26/10) | Anh | – |
| [x] | Cân đối dùng cán cân `scales` (anh ok 26/10; canvas 222) | Anh | – |
| [x] | Sửa 4 màu lệch DS, vẽ 2 trạng thái Lịch còn thiếu (nhóm mới chưa có khoản, hình đang tải), gửi lại `dn-tools.zip` (canvas 222, 111 bảng, 26/10) | Claude | Sonnet |
| [x] | Bàn giao màn Vào nhóm bằng link (`07-handoff/vao-nhom.md`, nháp 26/10; 4 câu chờ anh chọn) | Claude | Opus |
| [x] | Anh trả lời 4 câu Vào nhóm (đồng ý cả 4, 26/10); bảng vẽ sửa theo (canvas 223), máy chủ có `invite_card`, `rotate_join_code` (commit 821fc77) | Anh | – |
| [x] | 3 chỗ nhỏ Vào nhóm: bỏ dòng tiền dưới tên, Giữ chỗ cho người tạo nhóm, nút "Đã dùng Done Nha? Đăng nhập Google" (anh ok 26/10; canvas 224) | Anh | – |
| [ ] | Anh đọc duyệt cả bản bàn giao Vào nhóm (`07-handoff/vao-nhom.md`) | Anh | – |
| [x] | Anh dán lại `schema.sql` mới (commit 821fc77) vào Supabase (26/10 trưa) | Anh | – |
| [x] | Anh duyệt 3 token mới (`toast-bg`, `pink-*`, `bubble-*`) và cách tô màu avatar (27/10 "ok hết"; Design System bản 31, 54 màu) | Anh | – |
| [x] | 27/10: bật Anonymous sign-ins + Allow manual linking; gửi Project URL + publishable key; tạo Google OAuth, dán vào Supabase (Google đang Testing, Publish sau khi có trang chủ + Chính sách quyền riêng tư) | Anh | – |
| [x] | 27/10: anh chốt Vite + Preact | Anh | – |
| [x] | 27/10: khung app `done-nha/app` (Vite + Preact, PWA, tokens.css, luật giao diện) + màn thẻ mời và bản Zalo (commit 1d20de6) | Claude | Opus |
| [x] | 27/10: anh chọn Cloudflare, nối repo `done-nha`, app chạy ở `done-nha.pages.dev`; thẻ mời thử với Supabase thật trên Android (Chrome + Zalo) đạt | Anh | – |
| [x] | 28/10: thử thẻ mời trên iPhone thật (Zalo → Safari, Chép link) đạt | Anh | – |
| [x] | 28/10: code chọn tên + tự thêm tên + màn nhóm tạm (commit 4656f95) | Claude | Opus |
| [x] | 28/10: anh thử chọn tên với Supabase thật (Chrome + Samsung Internet), đạt | Anh | – |
| [x] | 28/10: Giữ chỗ + Lưu bằng Google + Đăng nhập Google ở thẻ mời và màn đầu (commit 68f20ac) | Claude | Opus |
| [x] | 28/10: anh thử Lưu bằng Google, Đăng nhập Google (tab ẩn danh), lỗi Google đã gắn tài khoản khác: đạt | Anh | – |
| [x] | 28/10: Tạo nhóm (chọn thủ quỹ lúc tạo) + Mời (QR, Sao chép, Gửi, Đổi link) + Mở lại tên + cách 1 cho Google đã gắn máy khác (commit 4d54d3a) | Claude | Opus |
| [x] | 28/10: anh dán lại `schema.sql` (commit 4d54d3a) và thử Tạo nhóm → Mời → Đổi link → Mở lại tên trên Android với Supabase thật: đạt | Anh | – |
| [x] | 28/10: Lịch nhóm, Xấp hình cho chuyến, Thêm/sửa/xóa khoản chi (commit 9497018; sớm hơn kế hoạch tuần 2–8/11) | Claude | Opus |
| [x] | 29/10: anh thử Lịch + khoản chi trên máy thật: chạy đúng; sửa ô chọn ngày (iPhone kéo ngang, mũi tên Android sát viền, commit 8cd84cb) | Anh | – |
| [ ] | Xem lại ô chọn ngày trên iPhone sau khi sửa | Anh | – |
| [ ] | Nhờ một bạn iPhone (Chrome) thử: Zalo › Mở bằng Chrome › chọn tên › Lưu bằng Google › thêm vào màn hình chính › mở app › Đăng nhập Google | Anh | – |

Nếu Xấp ảnh chưa xong 25/10 thì dời sang tuần 26/10, không chặn pha 2 (Xấp chỉ đổi cách hiện, dữ liệu đã đủ).

## Pha 2 – nền tảng và các màn

| Tuần | Việc | Model |
|---|---|---|
| 26/10–1/11 | **Xong 28/10.** ~~Anh dán `schema.sql`; bật Anonymous sign-ins + Allow manual linking; kiểm schema trên Supabase thật (anh thử trên máy); chọn chỗ chạy (Cloudflare Pages); khung app PWA, `tokens.css`, luật `.claude/rules/ui.md`; đăng nhập khách + Google, "Giữ chỗ của bạn", link mời (Zalo, iPhone).~~ | Opus |
| 2–8/11 | ~~Nhóm/chuyến: tạo, mời, vào nhóm. Lịch + Xấp ảnh. Thêm khoản chi (chia đều)~~ (xong sớm 28/10). ~~Hình: chụp trong thẻ, nén ~200 KB + ảnh nhỏ, tải lên, `add_photo`, hiện trên Xấp~~ (xong 31/10, anh thử máy thật đạt 2/11). ~~Xem hình lớn, Thêm/Xóa hình ở chi tiết khoản~~ (xong 2/11). Làm thêm 2–3/11: đổi tên/ngày, biểu tượng nhóm, xóa nhóm, sửa lỗi lọt quyền nhóm không quỹ, biểu tượng app, Xấp cho nhóm dài hạn theo tháng + viên độ thân. ~~Ghi trên máy trước, đồng bộ sau~~ (xong 3/11: ghi khoản chi khi mất mạng, xem bản lưu, mở app không cần mạng; anh thử S24 với Supabase thật đạt 3/11). Xóa thành viên khỏi nhóm + tự rời nhóm (xong 3/11, chờ anh dán `schema.sql` và thử). | Opus |
| 9–15/11 | ~~Góp quỹ + thủ quỹ xác nhận; Số dư; Cân đối + Khóa~~ (code xong sớm 29/10, chờ anh thử máy thật). ~~Tài khoản nhận tiền + VietQR (Góp quỹ, Cân đối)~~ (code xong sớm 4/11, `done-nha` 7cd3260; chờ anh dán `schema.sql` và quét thử bằng app ngân hàng thật). ~~Ảnh hóa đơn~~ (xong 2/11). | Opus |
| 9/11–29/11 | **UX Research về nhóm (A–E)** là việc chính của anh tới 29/11 (kế hoạch: `done-nha-workspace/02-research/2026-11-09-ke-hoach-ux-research.md`). Song song, Claude code màn ngoài phạm vi (mục 6b của kế hoạch): O1 phân tích kiến trúc/phụ thuộc trước (Opus), rồi Chia bill, trang Chính sách, Sổ nợ tổng, Báo nợ, Thống kê, Tôi (Sonnet; phần máy chủ mới chờ anh duyệt, Opus review). Giữ nguyên thành phần dùng chung A–E tới 29/11. Anh không thử màn mới tới 29/11. **Q1–Q7 chốt 9/11:** code trên nhánh `so-no-moi` (`done-nha`), không sửa `main` 16–28/11, gộp 30/11 sau khi anh kiểm bản xem trước + Opus review A–E; thứ tự S1 Chia bill → S2 Chính sách → S3 Sổ riêng → S3b → S4 Báo nợ → S5 Thống kê → S6 Tôi. **Cập nhật 11/11:** S1 Chia bill dựng lại theo bảng vẽ (commit 56abe6a, 74 bài kiểm qua); nút Ghi nợ chờ S3b. Thứ tự kế: S3 Sổ riêng → nối Chia bill với danh sách người → S3b → S2 Chính sách (hạn 7/12) → S4–S6. Anh dặn làm bằng Opus medium. **Cập nhật 13/11:** ~~S3 Sổ riêng~~ (xong 11–12/11), ~~S3b nối Ghi nợ của Chia bill~~ (xong 13/11, chờ thử với Supabase thật). Kế: S2 Chính sách (hạn 7/12) → S4 Báo nợ → S5 Thống kê → S6 Tôi. **Cập nhật 15/11:** ~~Lịch sử giao dịch Sổ nợ + hủy, hàng chờ bền ghi Sổ riêng, F2/F3 (một kho, khóa giữa tab)~~ (xong 13–15/11, `done-nha` 06ff834; chờ thử Supabase thật). Thứ tự kế giữ nguyên. **Cập nhật 18/11:** ~~S4 Báo nợ~~ xong: máy thật R2, R7, R9 đạt, đã chuyển sang `so-no-moi` (`done-nha` 3c27d1a, chưa push; chưa thử Supabase thật). Quyết định QR: mục "Chốt 18/11" của CLAUDE.md. Kế: S5 Thống kê → S6 Tôi. | Theo từng đầu việc |
| ~~16–22/11~~ (gộp vào dòng trên) | Sổ nợ tổng, Ghi nhanh, Ghi trả, Sổ riêng, kiểu D, Cấn trừ. | Sonnet (theo bàn giao), Opus khi đụng tính tiền |
| ~~23–29/11~~ (gộp vào dòng 9/11–29/11) | Báo nợ (tin nhắn, mã QR), trang xem sổ qua link, Chia bill (chia đều, theo món). | Sonnet |
| 30/11–6/12 | **(Đổi 9/11)** Code thay đổi A–E đã chốt; anh thử Sổ nợ tổng, Báo nợ, Chia bill trước, rồi Thống kê, Tôi, Chính sách nếu kịp; quá tải thì ưu tiên chức năng cần cho chuyến. Cũ: Thống kê, Tôi, Quyền riêng tư và dữ liệu, xuất CSV, mất mạng / gửi lỗi / sửa trùng. Trang chủ + trang Chính sách quyền riêng tư để anh Publish màn đồng ý Google (phải xong trước thử kín 7/12; thêm 30/10). | Sonnet |
| 7–13/12 | Thử kín với cả nhóm trên iPhone thật (thêm vào màn hình chính, Zalo); sửa lỗi. | Opus cho lỗi khó |
| 14–20/12 | Tổng kết chuyến (ảnh chia sẻ) nếu kịp; hàm xóa chuyến dọn ảnh (Edge Function). **20/12 ngừng thêm tính năng.** | Opus |
| 21–28/12 | Chỉ sửa lỗi. Hướng dẫn nhóm cài app, tạo chuyến Đà Lạt thật, đặt ngày đi/về. **28/12 sẵn sàng.** | Sonnet |

## Việc chờ (chưa xếp tuần)

| | Việc | Model |
|---|---|---|
| [ ] | **Thanh nhắc cài app** (anh duyệt 16/11 15:27; làm sau 29/11, toàn app): thanh mỏng ghim đầu, Cài đặt/Hướng dẫn + Để sau; Android `beforeinstallprompt`, iPhone khách nhắc Lưu Google trước, Zalo mở Chrome/Safari. Chờ F1 an toàn. Chi tiết: CLAUDE.md Chốt 16/11 | Sonnet |
| [ ] | **Sửa P0 đăng nhập/giữ dữ liệu A1–A3 (một gói)**: anh duyệt T1–T12 (sửa T5, T6, T10, T12), Q12 và chủ trương triển khai 16:56; còn chờ anh rà danh sách file (phụ lục 2 mục 5); code sau 29/11, A1–A3 một đợt; iPhone chỉ phát hành sau khi thử ngữ cảnh khác; phụ lục 1–2 ở `07-handoff/`. Mức 2 chưa tạo Gmail. (dòng cũ:) **Sửa P0 đăng nhập/giữ dữ liệu F1, F2** (báo cáo `02-research/2026-11-16-auth-data-review.md`), rồi F3–F9; mức 2 cần anh duyệt 2 Gmail thử. Chưa duyệt sửa | Opus |
| [ ] | **Chia theo món** ở Thêm khoản chi của nhóm/chuyến (ĐẶC TẢ XONG 16/11: `07-handoff/2026-11-16-chia-theo-mon-nhom.md`, cột `detail` phương án A, KHÔNG làm tròn kiểu Grab cho nhóm, ghi chú cũ bên dưới về "như Chia bill" chỉ còn đúng phần món/phí/khuyến mãi) (anh dặn 11/11; như Chia bill: danh sách món, một món nhiều người, phí giao chia đều, phí dịch vụ + khuyến mãi theo tỉ lệ món, người trả chịu lẻ). Làm sau 29/11 (đụng `ExpenseSheet`, A–E), cùng đợt với dòng dưới; dùng lại `lib/bill.js`. Chuyến có quỹ: làm tròn theo PA-2 (sau chuyến) | Opus |
| [ ] | **Viền ô nhập 1px** cho màn A–E (anh chốt 11/11 14:20, toàn app): `.input:focus`, `.amt-input:focus`, `.ec-when:focus-within` ở base.css từ 2px/2.5px về `inset 0 0 0 1px var(--blue)`. Làm sau 29/11 | Sonnet |
| [ ] | **Chia theo số tiền từng người** ở Thêm khoản chi (anh dặn 3/11; hiện chỉ có chia đều): mỗi người gõ phần của mình, dòng dưới thẻ báo còn thiếu / dư bao nhiêu, đủ mới cho Done nha. Máy chủ đã nhận phần chia từng người (`add_entry` kiểm tổng phần chia = số tiền), chỉ cần làm giao diện + hàng chờ mất mạng + Sửa khoản giữ đúng phần cũ | Opus |
| [ ] | **Quét bill để tự điền** (anh dặn 13/11: CHƯA làm, khi nào cần anh sẽ nói; đừng tự bắt đầu). Nền tảng đã chốt 14/10: đọc hình trên máy, miễn phí, không dùng AI trả phí, không đi xin ảnh mẫu từng ngân hàng. Hai phần: **A. Bill giấy, đọc "Tổng tiền"** điền vào ô số tiền (sửa được, sai thì nút mờ; đọc bằng OCR chạy trên máy, nạp riêng chỉ khi bấm "Chụp bill" để mở app không chậm; đề xuất 30/11–6/12, 1–2 phiên). **B. Đơn Grab/ShopeeFood từ hình chụp màn hình**: đọc tên người, món, giá, phí áp dụng, khuyến mãi rồi điền sẵn Chia bill Theo món; mỗi app một bố cục nên cần 10–20 hình mẫu thật (anh gom, che số điện thoại và địa chỉ), đề xuất sau chuyến (tháng 1/2027). Có thể làm A trước B sau, hoặc cả hai sau chuyến: anh chọn lúc bắt đầu | Opus (B), Sonnet (A) |
| [ ] | **Tờ "Ghi vào Sổ nợ" (Chia bill Theo món) báo đủ người đã bị xóa** (ghi 15/11): có 2 người không còn trong Sổ riêng thì lần đầu chỉ báo người đầu, vì Chia bill chưa đọc lại sổ sau khi máy chủ từ chối. Nhỏ, làm khi đụng lại Chia bill hoặc trước gộp `main` 30/11 | Sonnet |
| [ ] | **Dọn hình mồ côi trong kho `receipts`** (anh dặn 4/11): xóa khoản chi chỉ hủy dòng sổ, tệp hình vẫn nằm lại trong kho (để Hoàn tác còn hình), nên kho chỉ phình dần. Làm: (1) quét tệp không còn dòng `entry_photos` nào trỏ tới, hoặc chỉ trỏ tới khoản đã hủy mà không còn khả năng Hoàn tác (vd sau 30 ngày); (2) xóa qua Storage API, không xóa dòng `storage.objects` bằng SQL (để lại tệp mồ côi); (3) chạy tay hoặc theo lịch. Chưa gấp: ngày 4/11 kho mới 14 tệp / 827 kB trên 1 GB Free. Kiểm lại dung lượng bằng `select count(*), pg_size_pretty(sum((metadata->>'size')::bigint)) from storage.objects where bucket_id = 'receipts'` trước thử kín 7–13/12 và trước 28/12; gần 1 GB thì cân nhắc Cloudflare R2 | Opus |

## Chuyển quyền chủ nhóm + bàn giao thủ quỹ (chưa xếp tuần; ghi 3/11)
Máy chủ đã có `request_handover` / `accept_handover` (bàn giao thủ quỹ), chưa có màn; chuyển quyền chủ nhóm chưa có hàm.

| | Việc | Model |
|---|---|---|
| [ ] | Chuyển quyền chủ nhóm: chủ nhóm chọn người mới, người đó xác nhận (như bàn giao quỹ). Hàm mới + kiểm tra SQL | Opus |
| [ ] | Bàn giao thủ quỹ trong app: Cài đặt nhóm › Đổi thủ quỹ, người mới bấm nhận; quỹ ở người cũ tới khi nhận | Opus |

Làm xong hai việc trên thì làm tiếp (phần còn thiếu của Xóa thành viên / Rời nhóm, 3/11):

| | Việc | Model |
|---|---|---|
| [ ] | Chủ nhóm tự rời: bắt chuyển quyền trước, rồi rời như thành viên (hiện máy chủ chặn "chủ nhóm chưa rời được") | Opus |
| [ ] | Thủ quỹ tự rời, hoặc bị xóa: bắt bàn giao quỹ trước (hiện chặn "đang giữ quỹ") | Opus |
| [ ] | Cho vào lại tên đã rời: chủ nhóm / thủ quỹ khôi phục tên (giữ khoản cũ, màu avatar cũ); xử lý khi đã có tên mới trùng | Opus |
| [ ] | Báo người xin rời khi đã rời xong (hiện lần mở sau chỉ thấy "Máy này chưa vào nhóm"): báo "Bạn đã rời <nhóm>", bỏ nhóm khỏi màn đầu | Sonnet |

## Mỗi màn làm theo vòng
Bàn giao (`07-handoff/<man>.md`) → code trong repo `done-nha` → `npm test` + `bash supabase/test/run.sh` → chụp 412px so với bảng `DN-*` → ghi `_progress.md`.

## Còn chờ anh chốt (không chặn)
Mức góp quỹ · màu chủ đạo và biểu tượng app · cách đo thành công trong brief · token màu loại khoản (`cat-*`).
