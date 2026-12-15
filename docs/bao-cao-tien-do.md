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

| Tuần | Gói việc | Trọng số | Xong 15/12 |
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
| 30/11–6/12 | Thống kê, Tôi, Quyền riêng tư, CSV, mất mạng/gửi lỗi/sửa trùng, trang chủ + Chính sách quyền riêng tư (Google Publish) | 1 | 1 (Thống kê, Tôi, CSV, Xóa tài khoản đã lên Production 9/12; Google Publish xong 12/12) |
| Chen ngang 16–17/11 | Sửa Auth P0 (A1–A3, Q12 khoản cần xử lý): rà soát, phương án, bản vẽ, lõi thuần | 0,5 | 0,5 (Auth P0 lõi + Khoản cần xử lý + STK/cài đặt theo chủ xong, đã lên Production; iPhone 12 màn anh xác nhận ổn 9/12, không kèm ảnh) |
| 7–13/12 | Thử kín cả nhóm, sửa lỗi (4/12 đổi: bỏ thử kín, thay bằng kiểm Staging + iPhone) | 1 | 1 (Cổng 1–3 xong 9/12; Lỗi A gộp `main`; Đăng xuất, gia cố 46 hàm lên Production 10/12; Google Publish 12/12; hướng dẫn Safari sửa theo iPhone thật 15/12; U3 để dành) |
| 14–20/12 | Tổng kết chuyến, xóa chuyến dọn hình | 1 | 0,9 (Tổng kết chuyến code xong 10–11/12, anh thử iPhone đạt 15/12; xóa chuyến dọn hình có từ 3/12; còn: gộp `main`) |
| 21–28/12 | Sửa lỗi, hướng dẫn cài, tạo chuyến Đà Lạt thật | 1 | 0,2 (làm sớm 11–15/12: canh khung hình bill, hình đại diện nhóm, 21 loại khoản, hướng dẫn cài iPhone theo máy thật; còn thanh nhắc cài trên Production, tạo chuyến Đà Lạt thật) |
| **Tổng** | | **11,5** | **10,60 = 92%** |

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

## Bản mới nhất (15/12/2026, 13:45 thứ Ba)
> Tài liệu phát hành: `docs/phat-hanh-2026-12.md` (10/12).

**92%** (thiết kế 100%, code 91%) · thời gian đã qua 83% · **sớm khoảng 7 ngày**. (Sửa 13:50: anh báo sáng 15/12 đã thử iPhone bằng hình, Tổng kết, canh khung, camera đều ổn.)

Đã xong (14/12 → 15/12, tất cả trên `so-no-moi` + Staging, CHƯA gộp `main`):
- Chuông + màn Thông báo (Cần bạn / Mới cập nhật, tìm, lọc nhóm); số việc mới + dấu "Mới" trong nhóm; tiêu đề 6 màn gốc cùng hàng.
- Hướng dẫn thêm vào màn hình chính sửa theo iPhone thật (Chrome 3 bước, Safari 4 bước).
- Thẻ Số dư thu gọn / mở rộng theo Figma anh duyệt (tiến trình Khóa → Chuyển → Xác nhận, icon nét mảnh).
- Chi tiết khoản chi: Lịch sử thay đổi; Gửi đề nghị sửa TRONG APP (migration `de_nghi_sua`, đã có trên Staging): người được nhờ thấy ở Thông báo, khung đầu màn nhóm, nhãn trên thẻ, dòng in đậm + số đỏ ở danh sách nhóm; Bỏ qua kèm câu trả lời; người gửi rút lại được.
- **Chiều 15/12 (14:00–14:15): đã lên Production.** Sao lưu Production (`prod-2026-12-15.sql`, 232 KB) → anh `db push` migration `de_nghi_sua` (dry-run đúng Production, đúng 1 file) → em đọc lại: 7 migration, `server_features` có `fix1`, RLS + cổng chặn app cũ + quyền 4 hàm đúng → gộp `so-no-moi` vào `main` (`0d011f4` → `8f44970`, 48 commit, fast-forward). Anh đã `link` lại Staging và xóa lịch sử PowerShell; chưa đặt lại mật khẩu database (anh quyết).

Việc của anh:
| Việc | Mục đích | Cần trước |
|---|---|---|
| Thử trên Staging bằng 2 tài khoản: đề nghị sửa, Thông báo, thẻ Số dư | Phần gọi máy chủ mới chỉ thử bằng giả lập | 18/12 |
| Thử app trên `done-nha.pages.dev` sau khi gộp (nhóm thử, không dùng nhóm Đà Lạt thật) | Xác nhận bản Production chạy ổn | 16/12 |
| Xem lại 21 loại khoản | Em đoán chủ đề | 20/12 |
| Đối chiếu số Thống kê với Sổ nợ và Số dư | Em chỉ kiểm bằng giả lập | Chờ từ 23/11 |
| `link` lại Staging sau mỗi lần đẩy Production | Tránh `db push` nhầm | Trước lần `db push` kế |
| Chọn Supabase Free hay lên Pro | Free tự ngủ khi ít hoạt động | 28/12 |
| Hỏi luật sư về dữ liệu cá nhân | Em chỉ suy luận từ văn bản luật | Trước khi mở cho người ngoài nhóm bạn |

Tiếp theo (Claude, Opus): sửa lỗi anh thử Staging → soạn kế hoạch gộp `main` (thứ tự: sao lưu, `db push` Production `de_nghi_sua`, gộp code, kiểm chỉ đọc) → 21–28/12 thanh nhắc cài trên Production, tạo chuyến Đà Lạt thật, sao lưu khoảng 1/1. Sau chuyến: B2, B3, Chia theo món, thông báo đẩy, ô tìm loại khoản.

Trễ: chốt UI/flow A–E (hạn 29/11) trễ 16 ngày, anh giữ (đề xuất đóng, phần còn lại đã hoãn sau chuyến).

Rủi ro:
| Việc | Cần trước | Vì sao |
|---|---|---|
| Gộp `main` một lượng lớn (Tổng kết, Thông báo, Số dư, đề nghị sửa) | 20/12 | Còn 5 ngày tới ngừng thêm tính năng; càng dồn càng khó soát |
| Migration `de_nghi_sua` lên Production | Cùng lúc gộp `main` | App mới tự nhận máy chủ chưa có thì dùng cách gửi tin, nhưng nên đẩy trước khi đi |
| Supabase bảo trì tối nay 21:15–22:15 | 15/12 | Đừng thử hay đẩy gì giờ đó |
| Giấy phép hình kẹp, mảnh giấy, logo ngân hàng, icon nét, chữ DONE NHA | Trước lên cửa hàng ứng dụng | Nguồn chưa rõ |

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
| 11/12 | 89% | 100% | 86% | 78% | sớm ~8 ngày |
| 12/12 | 90% | 100% | 88% | 79% | sớm ~8 ngày |
| 14/12 | 90% | 100% | 88% | 82% | sớm ~7 ngày |
| 15/12 | 92% | 100% | 91% | 83% | sớm ~7 ngày |

Ghi chú: các mốc 28/11–6/12 không còn trong bản ghi (mất cùng môi trường làm việc 9/12).
