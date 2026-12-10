# Báo cáo tiến độ (anh nhắn "Báo cáo")

Lập 30/10/2026 theo lời anh dặn: anh nhắn **"Báo cáo"** ở bất kỳ phiên nào thì Claude gửi báo cáo tiến độ Done Nha theo mẫu dưới, gồm: việc đã xong, việc tiếp theo, % tiến độ, việc bị trễ.

## Cách làm mỗi lần
1. Đọc nguồn: `docs/ke-hoach-tuan.md` (việc theo tuần, dấu [x]), mục "Chốt" mới nhất và "Còn mở" trong `CLAUDE.md`, `git log` của `so-no` và `done-nha` kể từ ngày của "Bản mới nhất".
2. Sửa cột "Xong" ở bảng trọng số cho đúng hôm nay, tính lại %.
3. Xét trễ và rủi ro theo luật ở dưới.
4. Gửi báo cáo trong chat theo mẫu (tiếng Việt, ngắn, có bảng).
5. Ghi đè mục "Bản mới nhất", thêm một dòng vào "Lịch sử %", commit.

Phiên không có repo (vd chat claude.ai): gửi "Bản mới nhất" trong file này nếu đọc được, nói rõ đó là số của ngày nào.

## Cách tính %
Tính theo khối lượng kế hoạch: mỗi tuần kế hoạch là 1 phần; pha 1 thiết kế (13–25/10) 2 phần, pha 2 (26/10–28/12) 9 phần, tổng 11. **Từ 17/11 thêm 0,5 phần cho gói sửa Auth P0 (việc chen ngang 16–17/11), pha 2 thành 9,5, tổng 11,5**; vì vậy % từ 17/11 thấp hơn cách tính cũ khoảng 1 điểm. Việc "code xong, chờ anh thử máy thật" vẫn tính xong, kèm ghi chú.

| Tuần | Gói việc | Trọng số | Xong 10/12 (chiều) |
|---|---|---|---|
| Pha 1 | Thiết kế: canvas, Design System, bàn giao | 2 | 2 |
| 26/10–1/11 | Khung app, đăng nhập khách + Google, Giữ chỗ, thẻ mời + Zalo | 1 | 1 |
| 2–8/11 | Tạo nhóm, mời, vào nhóm, Lịch, Xấp hình, khoản chi | 0,6 | 0,6 |
| 2–8/11 | Hình hóa đơn (chụp, nén, tải lên, xem, xóa) | 0,25 | 0,25 (xong 2/11, anh thử máy thật đạt) |
| 2–8/11 | Ghi khi mất mạng, đồng bộ sau | 0,15 | 0,15 (xong 3/11, anh thử S24 đạt) |
| 9–15/11 | Góp quỹ, Số dư, Quỹ, Cân đối, Khóa | 0,6 | 0,6 (chờ thử máy thật) |
| 9–15/11 | Tài khoản nhận tiền + VietQR | 0,4 | 0,4 (quét bằng app ngân hàng thật đạt 25/11) |
| 16–22/11 | Sổ nợ tổng, Ghi nhanh, Ghi trả, Sổ riêng, kiểu D, Cấn trừ | 1 | 1 (đã gộp `main` 9/12; Cấn trừ và gộp nơi khỏi phạm vi, để sau chuyến) |
| 23–29/11 | Báo nợ, trang xem sổ, Chia bill | 1 | 1 (Báo nợ, Chia bill đã lên Production 9/12; trang xem sổ bỏ theo Q6) |
| 30/11–6/12 | Thống kê, Tôi, Quyền riêng tư, CSV, mất mạng/gửi lỗi/sửa trùng, trang chủ + Chính sách quyền riêng tư (Google Publish) | 1 | 0,95 (Thống kê, Tôi, CSV, Xóa tài khoản đã lên Production 9/12; còn Google Publish: trang Chính sách chờ anh đối chiếu Data Access) |
| Chen ngang 16–17/11 | Sửa Auth P0 (A1–A3, Q12 khoản cần xử lý): rà soát, phương án, bản vẽ, lõi thuần | 0,5 | 0,5 (Auth P0 lõi + Khoản cần xử lý + STK/cài đặt theo chủ xong, đã lên Production; iPhone 12 màn anh xác nhận ổn 9/12, không kèm ảnh) |
| 7–13/12 | Thử kín cả nhóm, sửa lỗi (4/12 đổi: bỏ thử kín, thay bằng kiểm Staging + iPhone) | 1 | 0,95 (Cổng 1–3 xong 9/12; B1, U2, U5 đạt; Lỗi A gộp `main`; 10/12: Đăng xuất + chỉnh Xóa tài khoản lên Production, gia cố 46 hàm áp Staging và Production; U3 để dành; còn Google Publish, soát lại hướng dẫn Safari theo số iOS) |
| 14–20/12 | Tổng kết chuyến, xóa chuyến dọn hình | 1 | 0 |
| 21–28/12 | Sửa lỗi, hướng dẫn cài, tạo chuyến Đà Lạt thật | 1 | 0 |
| **Tổng** | | **11,5** | **9,4 = 82%** |

- Thiết kế % = phần pha 1 xong ÷ 2. Code % = phần pha 2 xong ÷ 9.
- Thời gian đã qua = (hôm nay − 13/10) ÷ 76 ngày (13/10 → 28/12).
- Sớm/chậm = (% xong − % thời gian) × 76 ngày. Dương là sớm.

## Luật xét trễ
- **Trễ:** việc có hạn (tuần kế hoạch, mốc pha) đã qua mà chưa xong. Ghi ai đang giữ (Anh / Claude) và trễ mấy ngày.
- **Đang chờ:** việc của anh chưa có hạn, ghi từ ngày nào.
- **Rủi ro:** chưa trễ nhưng chặn mốc sau; ghi "cần trước ngày nào".
- Mốc cứng: thử kín 7–13/12 · Google Publish trước 7/12 · ngừng thêm tính năng 20/12 · sẵn sàng 28/12 · Supabase Free (giữ hoạt động hoặc lên Pro) trước 28/12 · đi Đà Lạt 2/1/2027.

## Mẫu báo cáo
1. Một dòng: **X%** (thiết kế Y%, code Z%) · thời gian đã qua T% · sớm/chậm N ngày.
2. Đã xong (từ lần báo cáo trước; lần đầu thì tóm tắt tất cả).
3. Tiếp theo: Claude (thứ tự, model) và Anh.
4. Trễ (ai giữ, mấy ngày) và việc đang chờ anh.
5. Rủi ro sắp tới (bảng: việc, cần trước, vì sao).

## Bản mới nhất (10/12/2026, chiều)
> Tài liệu phát hành đã dựng lại: `docs/phat-hanh-2026-12.md` (10/12).

**82%** (thiết kế 100%, code 78%) · thời gian đã qua 76% · **sớm khoảng 4 ngày**. Tăng 1 điểm so với sáng 10/12.

Đã xong (9/12 → 10/12):
- **Đăng xuất** (anh đề xuất 10/12 sau khi lỡ chọn nhầm Gmail): nút ở màn Tôi cho tài khoản Google (khách không thấy), hộp hỏi giữa màn có hiện Gmail, chặn khi còn khoản chưa gửi, xóa bản lưu nhưng giữ STK và cài đặt theo chủ; Google luôn hiện bảng chọn tài khoản. Chỉnh trang Xóa tài khoản (luôn có "Những gì sẽ mất", Xuất CSV, chấm bước bấm qua lại). Đã lên Production: `main` = `0c5dbab`.
- **Gia cố 46 hàm** (làm sớm hơn hẹn "sau chuyến", anh duyệt 10/12): migration chỉ đổi thuộc tính hàm; kiểm kê, bộ kiểm quyền siết, bộ hồi quy tiền trước/sau ra cùng từng con số (kiểm ngược bằng đột biến thì đỏ). Áp Staging 14:24, sao lưu Production, áp Production 15:02. Đọc lại cả hai nơi: 64/64 hàm DEFINER đúng `pg_catalog, pg_temp`, `rls_auto_enable` hết quyền gọi từ API, sổ migration 6 dòng, dữ liệu Production nguyên (113 dòng sổ, 11 nhóm). Gộp `main` = `0d011f4`.
- Chân trang Production ghi `2a1d488` (anh xác nhận, sau đó lên `0c5dbab`).
- Phản hồi nút tải hình QR trên iPhone XS Max: lưu được vào Thư viện, trạng thái "Đã chia sẻ" đúng; chỉ thiếu thông báo "đã lưu" của hệ thống (không đổi gì, tùy anh có muốn thêm dòng báo).

Việc hoãn sau chuyến Đà Lạt: B2, B3, Chia theo món. U3 để nhánh `u3-toast`, không gộp. (Gia cố 46 hàm đã chuyển sang xong.)

Tiếp theo:
- Claude: tổng kết chuyến + xóa chuyến dọn hình (tuần 14–20/12); nút tải hình QR báo rõ hơn (nếu anh muốn); sau chuyến: B2, B3, Chia theo món.
- Anh: Google Publish + email liên hệ; chép bản sao lưu Production sang ổ thứ hai; `link` lại Staging trên máy (đang trỏ Production); đặt lại mật khẩu database Production hoặc xóa lịch sử PowerShell (mật khẩu nằm trong lệnh đã gõ); dùng thử Production sau khi áp.

Trễ:
- Google Publish (hạn 7/12): trễ 3 ngày, anh giữ.
- Chốt UI/flow A–E (hạn 29/11): trễ 11 ngày, anh giữ (nhiều mục đã hoãn sau chuyến).
- Duyệt bàn giao Lịch và Vào nhóm: trễ ~47 ngày, đề xuất đóng.

Đang chờ anh:
- Google Publish, email liên hệ thật (từ 25/11)
- Đối chiếu số S5 Thống kê (từ 23/11)
- `link` lại Staging, xử lý mật khẩu database sau khi sao lưu (từ 10/12)

Rủi ro:
| Việc | Cần trước | Vì sao |
|---|---|---|
| Google Publish | trước mở cho người ngoài nhóm | chưa Publish thì chỉ email trong Test users đăng nhập được |
| Bản sao lưu Production (`prod-2026-12-10.sql`, ~190 KB) chỉ một bản ở ổ D, chưa có khóa | ngay, rồi xóa sau chuyến | chứa dữ liệu thật của nhóm |
| Mật khẩu database Production nằm trong lịch sử PowerShell | ngay | ai mở máy đọc được; đặt lại mật khẩu hoặc xóa tệp lịch sử |
| Lệnh `db push` sau này lỡ nhầm đích (đang `link` Production) | trước lần `db push` kế | chỉ cần `link` lại Staging |
| Thủ quỹ khách mất phiên (B2) | sau chuyến | nhóm thật đã có thủ quỹ Google; chỉ còn nhóm thử cũ |
| Supabase Free (2 dự án tự ngủ) | 28/12 | giữ hoạt động hoặc lên Pro |
| Pháp lý (chưa hỏi luật sư) | trước mở cho người ngoài nhóm bạn | Luật BVDLCN, STK |

## Lịch sử %
| Ngày | Tổng | Thiết kế | Code | Thời gian | Sớm/chậm |
|---|---|---|---|---|---|
| 30/10 | 38% | 100% | 24% | 22% | sớm ~12 ngày |
| 2/11 | 40% | 100% | 27% | 26% | sớm ~10 ngày |
| 10/11 | 46% | 100% | 34% | 37% | sớm ~7 ngày |
| 11/11 | 46% | 100% | 34% | 38% | sớm ~6 ngày |
| 12/11 | 54% | 100% | 43% | 39% | sớm ~11 ngày |
| 15/11 | 56% | 100% | 46% | 43% | sớm ~9 ngày |
| 17/11 | 56% | 100% | 46% | 46% | sớm ~7 ngày (tổng 11,5) |
| 18/11 | 58% | 100% | 49% | 47% | sớm ~8 ngày |
| 19/11 | 59% | 100% | 50% | 49% | sớm ~8 ngày |
| 20/11 | 59% | 100% | 50% | 50% | sớm ~7 ngày |
| 23/11 | 60% | 100% | 51% | 54% | sớm ~4 ngày |
| 25/11 | 61% | 100% | 53% | 57% | sớm ~4 ngày |
| 27/11 | 66% | 100% | 58% | 59% | sớm ~5 ngày |
| 7/12 | 76% | 100% | 71% | 72% | sớm ~3 ngày |
| 8/12 | 77% | 100% | 73% | 74% | sớm ~3 ngày |
| 9/12 | 81% | 100% | 77% | 75% | sớm ~4 ngày |
| 10/12 sáng | 81% | 100% | 77% | 76% | sớm ~4 ngày |
| 10/12 chiều | 82% | 100% | 78% | 76% | sớm ~4 ngày |

Ghi chú: các mốc 28/11–6/12 không còn trong bản ghi (mất cùng môi trường làm việc 9/12).
