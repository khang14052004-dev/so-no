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

| Tuần | Gói việc | Trọng số | Xong 9/12 |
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
| 7–13/12 | Thử kín cả nhóm, sửa lỗi (4/12 đổi: bỏ thử kín, thay bằng kiểm Staging + iPhone) | 1 | 0,85 (Cổng 1–3 xong 9/12; B1, U2, U5 đạt; Lỗi A gộp `main`; U3 để dành; còn Google Publish, soát lại hướng dẫn Safari theo số iOS) |
| 14–20/12 | Tổng kết chuyến, xóa chuyến dọn hình | 1 | 0 |
| 21–28/12 | Sửa lỗi, hướng dẫn cài, tạo chuyến Đà Lạt thật | 1 | 0 |
| **Tổng** | | **11,5** | **9,3 = 81%** |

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

## Bản mới nhất (9/12/2026)
**81%** (thiết kế 100%, code 77%) · thời gian đã qua 75% · **sớm khoảng 4 ngày**.
Lưu ý: bảng trọng số 27/11 → 9/12 được dựng lại từ các mốc tổng còn nhớ (7/12: 76%, 8/12: 77%) vì tài liệu trung gian bị mất khi môi trường làm việc của Claude bị thay; từng hàng có thể lệch ±0,05.

Đã xong (8/12 → 9/12), **lên Production**:
- **Cổng 1**: sao lưu Production (`pg_dump` public + auth/storage + 26 hình), thử phục hồi trên Postgres 17 (8/9 bảng khớp từng mã; `members` khớp mọi cột, mã tổng lệch chỉ do Windows in chữ "à"), `migration repair` 3 migration nền, áp `xoa_tai_khoan` (4 hàm Xóa tài khoản).
- **C2**: `main` lên `6903cc9` (113 commit, fast-forward); chân trang Tôi ghi `6903cc9`; ghi thử và xóa khoản đạt.
- **C3**: áp `sua_loi_ae` trên Production: sổ migration 5 dòng, `server_features` = `{ae1}`, cổng chặn app cũ có trên 11/11 bảng; dấu vân tay cấu trúc **Production = Staging, khớp 13/13 nhóm**; dữ liệu nhóm không đổi.
- **Lỗi A** (link Cân đối khi chưa vào nhóm) đạt trên Staging, đã gộp `main` (`2a1d488`, Cloudflare thành công 14:01).
- **U3** (toast che dòng Vai trò) làm hai lần, đo giả lập đạt; anh thấy lỗi gần như không ảnh hưởng nên **không gộp**, nhánh `u3-toast` giữ lại.
- **Kiểm kê 46 hàm** `search_path` (chỉ đọc): không phải lỗ hổng, là chuẩn hóa; để sau chuyến.
- **iPhone**: anh xác nhận **12 màn ổn** (21:46, không kèm ảnh; danh sách ở lịch sử trò chuyện).
- Ổ D (BitLocker) kiểm tra: không có nguy cơ khóa, giữ nguyên theo anh.

Việc hoãn (anh chốt 9/12, sau chuyến Đà Lạt): B2 (mở lại tên thủ quỹ khách bằng mã một lần), B3 (dọn `photo_trash`), Chia theo món, gia cố 46 hàm trên Production (phải xong trước khi mở cho người ngoài nhóm bạn; trước 20/12 chỉ kiểm kê + thử Staging).

Tiếp theo:
- Claude: dựng lại tài liệu phát hành; (nếu anh muốn) sửa nút tải hình QR báo rõ hơn; trước 20/12 chuẩn bị migration 46 hàm trên Staging (Opus) + bộ hồi quy tiền; sau chuyến: B2, B3, Chia theo món.
- Anh: Google Publish + email liên hệ; chép bản sao lưu Production sang ổ thứ hai rồi xóa khỏi máy sau chuyến; kiểm chân trang Tôi ghi `2a1d488`.

Trễ:
- Google Publish (hạn 7/12): trễ 2 ngày, anh giữ.
- Chốt UI/flow A–E (hạn 29/11): trễ 10 ngày, anh giữ (nhiều mục đã hoãn sau chuyến).
- Duyệt bàn giao Lịch và Vào nhóm: trễ ~46 ngày, đề xuất đóng.

Đang chờ anh:
- Google Publish, email liên hệ thật (từ 25/11)
- Đối chiếu số S5 Thống kê (từ 23/11)
- Xác nhận chân trang `2a1d488` sau lần gộp Lỗi A (từ 9/12)

Rủi ro:
| Việc | Cần trước | Vì sao |
|---|---|---|
| Google Publish | trước mở cho người ngoài nhóm | chưa Publish thì chỉ email trong Test users đăng nhập được |
| Gia cố 46 hàm trên Production | trước mở cho người ngoài nhóm | sửa hàm tiền: cần sao lưu, hồi quy, duyệt riêng |
| Bản sao lưu Production chỉ một bản, ổ D không có khóa | ngay, rồi xóa sau chuyến | chứa dữ liệu thật của nhóm |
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

Ghi chú: các mốc 28/11–6/12 không còn trong bản ghi (mất cùng môi trường làm việc 9/12).
