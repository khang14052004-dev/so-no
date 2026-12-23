# Phát hành Done Nha lên Production (tháng 12/2026)

**DỰNG LẠI 10/12/2026.** Ba tài liệu gốc (`ke-hoach-phat-hanh-2026-12-04.md`, `tuong-thich-app-may-chu-2026-12-02.md`, `ra-soat-9-loi-ae-2026-12-01.md`) mất ngày 9/12 cùng môi trường làm việc vì chưa đẩy lên GitHub. Tài liệu này dựng lại từ: ghi chú chốt trong `CLAUDE.md`, ghi chú đầu tệp migration `20261201000000_sua_loi_ae.sql`, bộ kiểm `supabase/test/` và kết quả đọc Production ngày 10/12. Không phải bản gốc: chi tiết tái hiện từng lỗi và số liệu từng buổi kiểm thử gốc không còn. Chỗ nào chỉ suy ra từ ghi chú thì ghi rõ.

> Cập nhật 23/12: sổ migration Production giờ 7 dòng (thêm `20261215000000_de_nghi_sua`); app `386ffcd`. Bảng dưới là số ngày 10/12.

## 1. Trạng thái Production (đọc 10/12 15:02, chỉ SELECT)
| Mục | Giá trị |
|---|---|
| App (`done-nha`, nhánh `main`) | `0d011f4` (đăng xuất, xóa tài khoản chỉnh, gia cố 46 hàm; trước đó `0c5dbab`, `2a1d488`) |
| Sổ migration | 6 dòng: `20261118000000`, `…100`, `…200`, `20261126000000`, `20261201000000`, `20261210000000` |
| Hàm SECURITY DEFINER trong `public` | 64/64 đúng `search_path = pg_catalog, pg_temp` |
| `rls_auto_enable` | hết quyền gọi từ `anon`, `authenticated`, `service_role` |
| `server_features()` | `{ae1}` |
| Cổng chặn app cũ | có trên 11/11 bảng `public` (dấu nhận `ae2`) |
| Dữ liệu | 113 dòng sổ, 11 nhóm (đo 10/12) |

## 2. Quy tắc ghi Production (anh chốt, áp dụng từ Cổng 1)
- Mọi thay đổi schema đi qua tệp migration có phiên bản, áp bằng Supabase CLI `db push` (anh tự chạy trên máy anh; Claude không nhận mật khẩu, chuỗi kết nối).
- Claude chỉ ĐỌC Production (SELECT, metadata) để kiểm; không ghi, không `apply_migration`, không dán SQL vào SQL Editor để đổi schema.
- Trước mỗi lần áp: sao lưu, `--dry-run`, Claude đọc dòng `Target:` (đúng dự án, đúng danh sách tệp), rồi anh mới `db push` (CLI tự hỏi xác nhận, không dùng `--yes`). Sau khi áp: Claude đọc lại để kiểm.
- Mỗi việc một nhánh, lên Staging trước, anh duyệt rồi mới gộp `main`. Đẩy `main`, `db push`, `migration repair` đều cần anh duyệt riêng. Không suy "đã làm xong lần trước" thành cho phép lần sau.
- Sau khi `link` Production phải `link` lại Staging (CLI nhớ đích; lỡ `db push` sẽ đi nhầm).
- CLI đã pin `supabase@3.2.0`, luôn có `--remote`. Chữ `· production` sau tên dự án là tên nhánh mặc định của Supabase, không phải dự án Production (Production kết thúc `…ydmn`, Staging `…uwvo`).

## 3. Thứ tự phát hành (kế hoạch anh duyệt 4/12, đã thực hiện 9/12)
Nguyên tắc: app mới phải chạy trước, migration chặn app cũ chạy sau. Không đẩy `sua_loi_ae` lên Production trước khi app mới đã chạy (nó khiến app cũ ghi không được).

| Cổng | Việc | Kết quả (9/12) |
|---|---|---|
| Cổng 1 | Sao lưu Production, thử phục hồi vào Postgres thường, `migration repair` 3 migration nền (Production dựng bằng SQL Editor nên chưa có lịch sử migration), áp CHỈ `20261126000000_xoa_tai_khoan` (làm trên commit có đúng 4 tệp migration) | Đạt |
| C2 | Gộp `main` + deploy app (113 commit, fast-forward, `main` lên `6903cc9`) | Đạt |
| C3 | Áp `20261201000000_sua_loi_ae` ngay sau C2 | Đạt; Production = Staging khớp 13/13 nhóm dấu vân tay cấu trúc |
| Lỗi A | Link Cân đối khi chưa vào nhóm: app nhớ địa chỉ 30 phút, vào đúng nhóm xong quay lại (`lib/joinNext.js`) | Gộp `main` (`2a1d488`) |

Công cụ Cổng 1 (trong `done-nha/supabase/test/`): `fingerprint.sql` (dấu vân tay cấu trúc, quyền đã sắp; chỉ SELECT), `restore-check.sql` (số dòng + băm từng bảng, chạy được trên Production và bản phục hồi), `restore-prelude.sql` + `restore-fill-users.sql` (phục hồi bản `pg_dump -n public` vào Postgres 17 thường), `restore-rehearse.sh` (diễn tập, cần `PG17_CLIENT`). Thêm bảng `public` mới có khóa ngoại tới `auth.users` thì sửa `restore-fill-users.sql`; thêm bảng mới thì thêm vào `restore-check.sql`.

## 4. Tương thích app × máy chủ
Bộ kiểm: `bash supabase/test/compat/compat.sh` (Postgres 17.11 pin + PostgREST 12.2.3 tải từ GitHub, kiểm SHA-256; chạy CHÍNH `app/src/lib/api.js` của app cũ `OLD_REF` và app mới; không chạm Supabase thật). Bốn trường hợp: app cũ + máy chủ cũ, app mới + máy chủ cũ, app cũ + máy chủ mới, app mới + máy chủ mới.

- **Lớp tương thích** (app mới chạy trên máy chủ cũ): `serverFeatures()` ở `lib/api.js` (PGRST202 = máy chủ cũ), `getMyGroup().features.ae1`. Máy chủ cũ: lượt chuyển coi như đã xác nhận, `accept_handover` không gửi số quỹ, ẩn "Chỉ định thủ quỹ". Giả lập: `?mock=1&server=old`. Production đã có migration (C3 xong 9/12), nên lớp này không còn cần cho Production; chỉ gỡ khi chắc không còn máy chủ cũ nào (Staging cũng đã đủ migration). Chưa gỡ, không gấp.
- **Chặn app cũ** (3/12): app gửi `done-nha=<CLIENT_CONTRACT>` trong `X-Client-Info` (`lib/supabase.js`); máy chủ có `contract_gate()` và trigger `dn_contract_gate` trên MỌI bảng `public`, danh sách dấu nhận `array['ae2']` trong migration (`contract.test.js` giữ app và migration khớp). Đổi dấu thì máy chủ nhận cả cũ lẫn mới trong lúc chuyển. **Bảng mới PHẢI tạo trigger này trong cùng migration** (bài kiểm SQL đỏ nếu thiếu). `delete_group`, `delete_my_account`, `delete_my_login` gọi `contract_check()` ở dòng đầu.
- **Kho hình:** tệp đang được dòng nào trỏ tới thì không xóa được (`receipts_delete_unused`, RESTRICTIVE). Gỡ hình là gỡ dòng trước rồi xóa tệp; `photo_trash` ghi đường dẫn để người chụp xóa tệp vừa gỡ. Xóa nhóm / tài khoản: máy chủ xóa nhóm trước (ghi `dropped_files`), app xóa tệp sau (`cleanDroppedFiles()`, mở app gọi `startDroppedCleanup()` dọn nốt trong 7 ngày). Đừng trả lại thứ tự "xóa tệp trước".
- Kiểm ngược (phải đỏ): `DN_NO_GATE=1`, `DN_REVERT_STORAGE=1`; trình duyệt thật: `DN_BROWSER=1` (Chromium). Kho hình trong bài kiểm là giả lập `compat/storageEmu.mjs`.

## 5. Chín lỗi A–E đã sửa (`sua_loi_ae`, anh duyệt 1/12 9:17, áp Production 9/12)
Dựng lại từ ghi chú đầu tệp migration. Nhãn (a)–(i) theo rà soát gốc; (h) không có trong ghi chú migration (phần Sửa/Xóa khoản chi của thành viên đã rời xử lý ở app cùng (i)).

| Lỗi | Nội dung sau khi sửa |
|---|---|
| (a)(b) | Dòng "Khỏi trả" (`method 'forgive'`, do máy chủ ghi khi xóa thành viên / người xin rời) không hủy được |
| (e)(f) | Trả theo lượt đã khóa: khóa dòng lượt (`for update`), không ghi quá phần còn lại (lỗi `DN409`: tải lại). Hai máy ghi chồng nhau không còn ghi đôi |
| (d) | Lượt đã khóa chỉ "xong" khi NGƯỜI NHẬN xác nhận (người nhận ghi thì tự xác nhận; người chuyển hay thủ quỹ ghi thì chờ `confirm_transfer`, hoặc người nhận bấm "Chưa nhận được"). Còn lượt chờ thì `member_money.unconfirmed = true` (chặn rời nhóm, xóa thành viên, xóa tài khoản) |
| (i) | Không hủy khoản chi có người trả / người được chia đã rời nhóm (app khóa cả Sửa lẫn Xóa) |
| (c) | Bàn giao thủ quỹ: chặn khi còn góp chưa xác nhận hay quỹ âm; người nhận gửi đúng số quỹ đang tính (`accept_handover` nhận thêm số tiền, lệch thì `DN409`) |
| (g) | Không ai tự nhận vai thủ quỹ qua link: không "Mở lại tên" thủ quỹ hay người đang được bàn giao; `join_group` không cho nhận tên đó; `create_group` không gán thủ quỹ cho tên chưa vào nhóm. Chủ nhóm chỉ định thủ quỹ (`assign_treasurer`) cho người ĐÃ vào nhóm khi quỹ 0đ và không còn góp chờ; quỹ khác 0 thì phải bàn giao |
| 2/12 | Thủ quỹ xác nhận góp = nhận tiền: thủ quỹ là khách phải Lưu bằng Google (`user_saved` đọc `auth.users.is_anonymous`, lỗi `DN428` → `NeedGoogleError`) |
| Rà soát 1/12 | `void_entry` khóa dòng bị hủy `for update` như `confirm_transfer`, để "xác nhận" và "hủy" một khoản chuyển không chạy chồng (bắt được bằng `concurrent.sh` ca 5b) |

## 6. Nhật ký sau Cổng 3
- **7/12:** B1 (lượt đã khóa còn = kế hoạch − phần ĐÃ xác nhận, trường `waiting`), U2 (nhắc thủ quỹ khách ở dòng góp đầu tiên đang chờ), U5 (Tôi gặp `identity_already_exists` thì báo trong thẻ + `switchToGoogle`), U1. Số "đang chờ … xác nhận" chỉ qua `waitingNotes` (`balanceShared.jsx`); không sửa thân `useBalance`.
- **9/12:** Cổng 1–3 xong (mục 3). Khi thử phục hồi trên Windows: Postgres Windows in thêm dấu nháy quanh chữ có "à" khi cast dòng ra chuỗi, nên mã tổng của `restore-check.sql` lệch dù mọi cột khớp; so sánh trên Windows thì băm TỪNG CỘT, đừng băm cả dòng. Bản sao lưu vẫn đúng.
- **10/12:** Đăng xuất (nhánh `dang-xuat`, `main` `0c5dbab`). Gia cố 46 hàm: kiểm kê, bộ hồi quy tiền trước/sau (`supabase/test/regress/`, kiểm ngược đột biến phải đỏ), áp Staging 14:24, sao lưu Production, áp Production 15:02, đọc lại đạt, gộp `main` `0d011f4`. Kiểm kê cho thấy cả 46 hàm đã ghi tên schema cho mọi đối tượng, nên đây là chuẩn hóa chứ không phải sửa lỗ hổng.
  - Bài học Windows: `pg_dump` cần đường dẫn đầy đủ (`C:\Program Files\PostgreSQL\17\bin\pg_dump.exe`, bản 17); chuỗi kết nối pooler có tên người dùng `postgres.<mã dự án>`, cổng 5432 (session), để trong biến PowerShell bằng nháy đơn; mật khẩu gõ vào lệnh nằm trong lịch sử PowerShell.

## 7. Việc hoãn sau chuyến Đà Lạt (anh chốt 9/12, nhắc lại 10/12)
| Việc | Là gì | Vì sao hoãn |
|---|---|---|
| B2 | Thủ quỹ khách mất phiên: chủ nhóm mở lại tên bằng mã dùng một lần; không cho thay thủ quỹ khi quỹ còn tiền | Đụng quyền và tiền quỹ, cần phương án + rà riêng. Nhóm thật không vướng (chủ nhóm ≠ thủ quỹ, thủ quỹ đã có Google) |
| B3 | `photo_trash` chưa tự dọn (tệp thừa khi app xóa tệp lỗi) | Chỉ tốn chỗ chứa, không mất dữ liệu |
| Chia theo món (nhóm/chuyến) | Cột `ledger_entries.detail`, máy chủ tự tính lại phần từng người | Đụng chỗ ghi khoản chi và tiền; đặc tả ở `07-handoff/2026-11-16-chia-theo-mon-nhom.md` (máy anh) |
| U3 | Toast che dòng Vai trò | Kiểm 23/12: đã nằm trong `main` theo đợt gộp sau, không còn việc |

## 8. Rủi ro còn mở (10/12)
- Bản sao lưu Production (`D:\done-nha-backup\prod-2026-12-10.sql`) chỉ một bản ở ổ D, chưa có khóa: chép sang ổ thứ hai, xóa sau chuyến.
- Mật khẩu database Production nằm trong lịch sử PowerShell: đặt lại mật khẩu hoặc xóa tệp lịch sử.
- Google Publish + email liên hệ thật: chưa Publish thì chỉ email trong Test users đăng nhập được.
- Pháp lý chưa hỏi luật sư (Luật BVDLCN, số tài khoản): trước khi mở cho người ngoài nhóm bạn.
- Supabase Free (tự ngủ, tối đa 2 dự án): giữ hoạt động hoặc lên Pro trước 28/12.
- Máy anh đang `link` Production: `link` lại Staging trước lần `db push` kế.
