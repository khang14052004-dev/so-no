# Done Nha – nguồn quyết định DUY NHẤT

Gộp lại 23/12/2026 từ mọi ghi chú, tài liệu, hội thoại trước đó. **Chỉ file này nói điều đang áp dụng.** File khác nói khác thì lấy file này; code nói khác thì kiểm code rồi sửa file này.
Bản cũ giữ nguyên văn ở `docs/luu-tru/` (tra "vì sao", không dùng làm luật).

**Cách ghi từ nay:** có quyết định mới thì SỬA THẲNG vào đúng mục bên dưới (thay ý cũ, ghi ngày trong ngoặc), không viết thêm mục "Chốt ngày…". Ghi ngay trong phiên và đẩy lên GitHub ngay (9/12 từng mất tài liệu vì để dồn).

## 0. Bản đồ tài liệu
| Cần gì | Ở đâu |
|---|---|
| Quyết định sản phẩm, tiền, giao diện, việc chờ | File này |
| Luật code, SQL, kiểm thử, migration | `CLAUDE.md` của repo riêng tư `done-nha` |
| Luật giao diện chi tiết khi sửa `app/src` | `done-nha/.claude/rules/ui.md` |
| Anh nhắn "Báo cáo" | `docs/bao-cao-tien-do.md` |
| Quy trình lên Production | `docs/phat-hanh-2026-12.md` |
| Chuyển động, trạng thái thành phần | `docs/ke-hoach-interaction.md`, `docs/trang-thai-thanh-phan.md` |
| Nghiên cứu và audit Apple HIG | `docs/design/` |
| Lịch sử nguyên văn | `docs/luu-tru/` (repo này) và `docs/luu-tru/` (repo `done-nha`) |
| Bảng vẽ, token | Artifact "Done Nha – Thiết kế (gộp Sổ nợ)" và Design System "Done Nha" (tìm bằng danh sách artifact, không ghi link vào repo). App là chuẩn, bảng vẽ để khớp bố cục |
| Nghiên cứu, bàn giao, đặc tả từng việc | `So-no/done-nha-workspace` trên máy anh |
| Định hướng và kế hoạch lập 13/10 (đã cũ, chỉ để tham khảo thị trường) | https://claude.ai/code/artifact/be6b0138-86ef-4cd1-bbf6-4a8a10dca24a · https://claude.ai/code/artifact/1b8c88d0-e732-4508-a9e9-9040b27314f2 |

## 1. Hiện trạng (23/12/2026)
- App chạy thật ở `done-nha.pages.dev`; `main` = `so-no-moi` = `386ffcd` lúc gộp file này. Bản thử nối Staging: `so-no-moi.done-nha.pages.dev`.
- Production có đủ 7 migration, kể cả `de_nghi_sua` (đọc lại 23/12). Lần đổi máy chủ kế tiếp tính từ mốc này.
- Tiến độ 98%. Tới **28/12 chỉ sửa lỗi**; kiểm cuối 28/12; sao lưu Production 7/1 (Claude soạn lệnh, anh chạy).
- Chuyến thật: Đà Lạt **9–12/1/2027** (dời 16/12; mốc 2–5/1 ở tài liệu cũ hết dùng), nhóm "Đà lạt bộ 4 nguyên tử", 4/4 người đã vào, thủ quỹ Kiệt đã có Google.
- Anh dùng Android (S24), các bạn dùng iPhone, chủ yếu bằng Chrome.

## 2. Cách làm việc
- Chủ dự án: Nguyên Khang, UI/UX designer. Tiếng Việt, ngắn, hành động trước; nhiều lựa chọn thì bảng so sánh có đánh đổi.
- Chỉ sửa đúng phần được yêu cầu. Ảnh mẫu anh đưa để tham khảo, không làm giống.
- Anh đã nói rõ muốn gì thì làm luôn; còn phải chọn hướng thì trình phương án, chờ anh duyệt (23/12).
- Dựng màn thì đặt bảng vẽ cạnh ảnh chụp app để so trước khi báo xong.
- **Bảo mật:** KHÔNG ghi vào repo, tài liệu hay trí nhớ: token, link cài đặt riêng, mật khẩu, khóa Supabase, số tài khoản, số thẻ. Thấy file mật khẩu thì không mở, báo anh. Repo `so-no` là CÔNG KHAI.
- **Đẩy code:**
  - Chỉ đụng Sổ nợ, không đổi máy chủ: lên `so-no-moi` rồi đẩy thẳng `main` (16/12).
  - Đụng nhóm/chuyến, tiền nhóm, máy chủ: chờ anh nói "đẩy", mỗi lần một lần duyệt.
- **Máy chủ Production:** Claude chỉ ĐỌC. Mọi thay đổi đi bằng tệp migration, anh tự chạy `db push`: Staging trước → kiểm → sao lưu → duyệt riêng → Production. Claude không nhận mật khẩu hay chuỗi kết nối.
- Tài liệu: đẩy thẳng nhánh `claude/v3-ghi-no-nhieu-nguoi` của repo `so-no`.
- Báo anh thử bản mới thì nhắc tải lại trang một lần. Bản giả lập chạy đúng chưa có nghĩa Supabase thật chạy đúng.

## 3. Sản phẩm
- **Done Nha**, nhà phát triển Nguyên Khang. Slogan: "Hùn chung đi chơi, tính tiền khỏi cãi." Tên dưới biểu tượng: "Donenha". Biểu tượng: mặt khỉ + chữ K mờ trên nền vàng.
- Một app, hai không gian, một sổ cái: **Sổ riêng** (Sổ nợ, chỉ mình thấy) và **Nhóm/Chuyến** (có thể có quỹ và thủ quỹ).
- **App KHÔNG giữ tiền.** Quỹ là con số, tiền thật ở thủ quỹ. Không vay, không đầu tư.
- Kiếm tiền là mục đích về sau: lõi miễn phí, không chặn số khoản chi; gói trả phí, hoa hồng giới thiệu, quảng cáo tính sau. Trang Chính sách hiện ghi "không quảng cáo, không phân tích hành vi": chỉ đổi chữ cùng lúc với tính năng thật.
- Phát hành: PWA trước; CH Play (25 USD, thử kín 12 người trong 14 ngày) và App Store sau.
- Giọng Nam bộ: nha, nè, lẹ, khỏi. "Tui, hông, dzô" chỉ ở chỗ vui. Nói "hình", không nói "ảnh". Tránh "kèo", "hụi".

## 4. Luật tiền (không phá)
- Số nguyên đồng. Sổ cái chỉ ghi thêm; sửa = ghi bản mới rồi hủy bản cũ. Mã dòng do máy khách sinh, gửi lại không ghi đôi. Số dư luôn tính từ sổ.
- **Màu tiền:** ĐỎ người ta nợ bạn · XANH DƯƠNG bạn nợ / cần góp · XANH LÁ sạch nợ. Luôn kèm chữ. (Ô Lịch cũng dùng 3 màu cho mức chi, chấp nhận trùng.)
- **Nhóm tính một nồi**, gợi ý chuyển chỉ là tạm tính. Bấm **Khóa cân đối** mới lưu kế hoạch ai chuyển ai; phát sinh sau khóa là đợt mới. Người khóa: thủ quỹ; nhóm không quỹ thì chủ nhóm.
- Trả theo kế hoạch thì TRỪ khỏi kế hoạch, không ghi quá phần còn lại. Lượt chỉ "xong" khi NGƯỜI NHẬN xác nhận. Tiền của nhóm ghi trong sổ nhóm, không vào Sổ riêng.
- Góp quỹ chưa được thủ quỹ xác nhận thì chưa tính. Mức góp không ghi cứng.
- **Đồng lẻ, mỗi nơi một luật:**

| Nơi | Luật |
|---|---|
| Khoản chi nhóm | Đúng từng đồng; phần dư cho người trả trước, rồi theo thứ tự thêm tên |
| Khi chuyển (Cân đối) | Bước 1.000 (mặc định) / 5.000 / 10.000đ, từ nửa bước thì lên |
| Chia bill, Chia đều | Người khác số tròn, người trả chịu lẻ |
| Chia bill, Theo món | Kiểu Grab: người khác phí và món chung làm tròn lên, khuyến mãi xuống; người trả đơn nhận phần còn lại (12/11, thay luật 9/11) |

- Không tự bù trừ nợ giữa các nơi. Số Thống kê phải khớp Sổ nợ và Số dư nhóm, không có công thức riêng.

## 5. Nhóm, quyền, thành viên
- **Ghi khoản chi:** thành viên ghi khoản mình trả; chi từ quỹ chỉ thủ quỹ hoặc người được ủy quyền; thủ quỹ ghi hộ được. Nhóm không quỹ: ai trả người đó tự ghi, không ghi hộ.
- **Sửa/xóa:** người ghi hoặc thủ quỹ. Đợt đã khóa, hoặc khoản có người đã rời: khóa cả Sửa lẫn Xóa. Xóa có Hoàn tác; khoản chi mình xóa lấy lại được trong 7 ngày (Cài đặt nhóm › Khoản đã xóa).
- **Đề nghị sửa:** người không sửa được thì gửi đề nghị trong app; chỉ người gửi và người được đề nghị thấy; sửa xong tự đóng, hoặc Bỏ qua kèm câu trả lời.
- **Lịch sử thay đổi** của khoản: ai, lúc nào, đổi gì. Chưa có lý do sửa.
- **Chủ nhóm:** chuyển quyền có hiệu lực ngay; đổi link mời; xóa nhóm khi chưa có khoản, hoặc chỉ mình mình, hoặc đã khóa và chuyển xong.
- **Chủ nhóm hoặc thủ quỹ:** đổi tên, ngày đi, hình đại diện, biểu tượng; mở lại tên; xóa thành viên.
- **Bàn giao thủ quỹ:** quỹ ở người cũ tới khi người mới bấm đã nhận đúng số. Chặn khi còn góp chờ hoặc quỹ âm. Không nhận vai thủ quỹ qua link. Thủ quỹ là khách phải Lưu bằng Google mới xác nhận tiền quỹ.
- **Xóa thành viên còn nợ:** "Cả nhóm chịu" hoặc "X tự trả chủ nợ". **Tự rời còn tiền:** người nhận bấm "Đã nhận" hoặc "Khỏi trả" từng lượt, xong mới ra. Tên cũ giữ trong sổ dạng "(đã rời)". Chủ nhóm, thủ quỹ phải chuyển vai trước.

## 6. Vào app và tài khoản
- Khách + Google. Không SMS; Apple để sau. Google đã Publish 12/12, người ngoài đăng nhập được (màn đồng ý vẫn hiện tên miền Supabase, cần tên miền riêng mới đổi được).
- Link mời: thẻ mời trước (không tên, không tiền) → chọn hoặc tự thêm tên = đồng ý dữ liệu → Giữ chỗ. Link không hết hạn, không có link khôi phục. Trùng tên thì hỏi, gợi "Lan 2".
- iPhone tách bộ nhớ giữa trình duyệt và app ở màn hình chính: phải Lưu bằng Google TRƯỚC khi thêm. Zalo: chỉ xem, có nút mở Chrome/Safari.
- Google chỉ nhận khi có ý định hợp lệ trên máy; dữ liệu chờ gửi luôn gắn chủ, không gửi nhầm tài khoản.
- Đăng xuất: chỉ tài khoản Google, chặn khi còn khoản chưa gửi. Xóa tài khoản: tự làm trong app, xóa ngay, phải sạch nợ mọi nhóm và gõ XÓA.
- Số tài khoản nằm trên máy, chỉ lên máy chủ khi bật "Cho nhóm thấy". Cài đặt người dùng lưu theo tài khoản.
- Mất mạng: ghi khoản chi, Sổ nợ, góp quỹ, đã chuyển, đã nhận đều lưu trên máy rồi tự gửi; Khóa cân đối và xóa khoản nhóm đã lên sổ vẫn cần mạng.

## 7. Từng màn
- **Thanh menu 6 mục:** Sổ nợ, Chia bill, Nhóm, Báo nợ, Thống kê, Tôi. Mở app vào Nhóm. Một chuông chung góc phải.
- **Màn nhóm:** Lịch | Số dư | Quỹ. Mặc định Xấp hình, đổi sang Lịch tháng. Đầu màn có Chia sẻ link mời + bánh răng (22/12). Lịch tháng: ô dọc, hình phủ kín ô, ngày trống không nền.
  - Chuyến xếp theo ngày; nhóm thường xếp theo tháng, từ 3 buổi/tuần thì theo tuần; viên độ thân tới "Dính như sam".
  - Thẻ đầu chuyến chỉ còn tổng tiền "Cái hậu quả của nhóm"; nhóm thường giữ 3 số.
- **Thêm khoản chi:** thẻ polaroid; chia đều; 21 loại khoản, loại mới dùng lên đầu; hình bill canh khung trước khi lưu, cả nhóm xem, chỉ người chụp xóa.
- **Số dư:** thẻ thu gọn chỉ một dòng trạng thái, mở ra là tiến trình của đợt.
- **Tổng kết chuyến:** mở từ ngày về, ai cũng bấm được; tối đa 8 hình do người bấm chọn; không ghi ai nợ ai.
- **Sổ nợ:** thẻ Đang cho nợ → Ghi nhanh → Theo người. Nút Lịch sử trên đầu màn (22/12, bỏ mục 5 khoản cuối màn).
  - Ghi nhiều người thì mỗi người cùng số tiền. Mỗi lần một chip nhóm. Hiểu "35k", "2tr5", "30+5".
  - "Đợt" = từ lúc nợ lại tới khi về đúng 0. Quá 7 ngày lên đầu danh sách.
  - Sửa được số tiền, cách ghi, ghi chú, ngày; đợt đã trả xong hoặc đã có lần trả thì không sửa, hủy khoản nợ.
  - Chưa đọc được sổ thì khóa mọi đường ghi; đọc rồi mới mất mạng thì lưu chờ gửi.
  - Nhận cùng người chỉ bằng mã, không tự gộp theo tên. Vuốt dòng chỉ còn "Trả hết" (19/12).
- **Chia bill:** chỉ ghi vào Sổ riêng, không ghi vào nhóm. UI đã chốt, chỉ sửa khi anh góp ý. Bill đã ghi thì không ghi lại được.
- **Báo nợ:** chia sẻ tin chữ và hình QR riêng, app nào cũng được; không nói "Đã gửi", chỉ "Đã chia sẻ". QR để trả ĐỦ số; trả một phần thì chuyển tay rồi Ghi trả. Xưng Mình / Anh / Em.
- **Thống kê:** tab Nợ và Nhóm, chuyến; có "Cho nợ & thu về" theo Ngày/Tuần/Tháng (16/12, thay chốt 23/11 "không chọn kỳ").
- **Tôi:** tài khoản, nhận tiền, xuất CSV (dấu phẩy, UTF-8), nhập từ Sổ nợ cũ (chép một lần, nhập lại không ghi đôi), quyền riêng tư, rung, xóa tài khoản.
- **Thông báo:** "Cần bạn" + "Mới cập nhật". Chưa có thông báo đẩy.

## 8. Giao diện
- Mỗi màn MỘT nút vàng, nút nói đúng việc sẽ xảy ra. Dòng cuối của mọi danh sách không có đường kẻ dưới. Không nhãn nhỏ phía trên tiêu đề màn.
- Trên màn chỉ có nhãn, số, trạng thái, nút. Không câu giải thích; cách tính gom vào "Tính sao ra vậy?".
- Bớt khối nổi: màn chính giữ khối cần nhấn, trang con phẳng hoặc dùng khung viền. Nhịp 16px (tiêu đề → khối đầu), 28px (giữa khối), 8px (tiêu đề → nội dung).
- Màu, chữ, khoảng cách chỉ lấy từ token. Icon Phosphor Regular; ngoại lệ: icon nét ở thẻ Số dư, icon vẽ riêng Sổ nợ / Chia bill / Xấp hình.
- Sticker: Hand-drawn Flat Color, bảng màu nhạt B, viền trắng, KHÔNG bóng.
- Ô nhập đang chọn viền xanh 1px toàn app (đã xong). Người hay ghi lên đầu danh sách chọn.
- Câu lỗi nói rõ thao tác nào chưa được ghi; chỉ báo thành công khi máy chủ đã nhận.
- Chuyển động: chỉ phục vụ phản hồi, không nảy, không trang trí. Thanh menu giữ nguyên khi đổi mục. KHÔNG mở phóng to hai ngón (19/12).

## 9. Đang chờ
**Anh quyết**
| Việc | Ghi chú |
|---|---|
| Phân tích hành vi, cách A (đề xuất 21/12) | Bật tự nguyện, 24 loại sự kiện, không số tiền/tên/ghi chú, giữ 180 ngày, có nút xóa; 1,5–2 ngày. Claude khuyên làm sau chuyến. Chưa code |
| Chốt UI/flow A–E | Hạn cũ 29/11 |
| Quét bill tự điền: A tổng tiền bill giấy / B đơn Grab / C cả hai | Anh nói mới làm; đọc trên máy, không AI trả phí |
| Màu chủ đạo, tên gói trả phí, tên 6 màu nền nhóm `group-*` | Không gấp |

**Anh thử, chưa nghe kết quả:** bản 22/12 trên S24 và iPhone (nút Chia sẻ, ô lịch có hình) · Production bằng 2 tài khoản · ghi góp quỹ / Done nha lúc mất mạng · 21 loại khoản · đối chiếu số Thống kê.

**Rủi ro:** Supabase Free tự ngủ sau 7 ngày ít dùng (giữ Free, bấm Restore nếu ngủ; xem lại trước 9/1) · mật khẩu database Production cần đặt lại (nằm trong lịch sử PowerShell) · bản sao lưu mới có một chỗ ở ổ D · hỏi luật sư trước khi mở cho người ngoài nhóm bạn · giấy phép hình mảnh giấy, kẹp, logo ngân hàng, icon nét trước khi lên cửa hàng.

## 10. Sau chuyến (đã đồng ý hoãn, đừng tự bắt đầu)
- Tiền, máy chủ: Chia theo món và chia theo số tiền từng người trong nhóm (đặc tả `07-handoff/2026-11-16-chia-theo-mon-nhom.md`, cột `detail`, đúng từng đồng) · quỹ làm tròn góp PA-2, chỉ chuyến có quỹ (`2026-11-10-s1-bo-sung…md` mục 0) · mở lại tên thủ quỹ khách bằng mã một lần (B2) · tự dọn hình thừa trong kho (B3).
- Tính năng: gộp một người qua nhiều nơi (M1), rồi Cấn trừ và danh sách nợ theo người · link xem sổ cho người chưa đăng nhập · thông báo đẩy · cho vào lại tên đã rời, báo người xin rời khi xong · lối tắt chi nhóm ở Ghi nhanh (tối đa 3 dòng) · hình Google cho thành viên · khôi phục tài khoản vài ngày sau khi xóa · lý do sửa · tìm trong bảng loại khoản · cờ "có thể thiếu dòng".
- Giao diện: chữ to theo máy (hướng B, 1,5–2 ngày) · chế độ tối · lối tắt khi giữ biểu tượng app · người hay ghi lên đầu ở Thêm khoản chi · tên miền riêng.
- Ý tưởng xa: nhóm ở ghép (khoản lặp, chia tiền nhà theo phòng, công tơ điện nước), nhiều loại tiền, Zalo Mini App.

## 11. Đã bỏ, đừng làm lại
Đăng ký số điện thoại, SMS · link khôi phục · tab Chi tiêu thẻ · hình tự xóa 30 ngày · hình chỉ trên máy · nút Nhắc nợ khi vuốt dòng · tự gộp người theo tên · Chia bill ghi thẳng vào nhóm · nhiều chip nhóm cùng lúc · CSV dấu chấm phẩy · thử kín 7–13/12 · View Transitions khi chuyển trang · dán `schema.sql` vào SQL Editor · đồng bộ hai chiều với Sổ nợ cũ.

## 12. Bài học
- Đo rồi mới nói: phần biểu tượng Android hiện ra (87%, không phải 66%), tương phản màu, số liệu trên máy thật.
- SQL so sánh với cột có thể NULL dễ lọt quyền: dùng `is distinct from`, chặn `null` trước, viết bài kiểm cho nhóm không quỹ.
- Supabase thật khác giả lập; lỗi tải phải hiện ra, không nuốt.
- Ghi chú trạng thái ("chưa push", "chưa áp") cũ rất nhanh: kiểm git và máy chủ trước khi nhắc lại.
- Ghi tệp về máy anh: dùng thư mục tạm mới, kiểm kích thước sau khi ghi.
- Pháp lý (NĐ 52/2024, Luật 91/2025, NĐ 356/2025) mới là suy luận từ văn bản, chưa có ý kiến luật sư.

## 13. Sổ nợ cũ (app trong repo này)
PWA trên GitHub Pages, backend Apps Script + Google Sheet. `Code.gs` KHÔNG đưa lên repo. Sửa giao diện thì tăng `CACHE` trong `sw.js` (hiện `so-no-v23`). Anh đã quyết chuyển sang ghi nợ trong Done Nha.
