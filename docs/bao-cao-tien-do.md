# Báo cáo tiến độ (anh nhắn "Báo cáo")

Lập 30/10/2026 theo lời anh dặn: anh nhắn **"Báo cáo"** ở bất kỳ phiên nào thì Claude gửi báo cáo tiến độ Done Nha theo mẫu dưới, gồm: việc đã xong, việc tiếp theo, % tiến độ, việc bị trễ.

## Cách làm mỗi lần
1. Đọc nguồn: `CLAUDE.md` mục 1 (hiện trạng), 9 (đang chờ), 10 (sau chuyến), `git log` của `so-no` và `done-nha` kể từ ngày của "Bản mới nhất".
2. Sửa cột "Xong" ở bảng trọng số cho đúng hôm nay, tính lại %.
3. Xét trễ và rủi ro theo luật ở dưới.
4. Gửi báo cáo trong chat theo mẫu (tiếng Việt, ngắn, có bảng).
5. Ghi đè mục "Bản mới nhất", thêm một dòng vào "Lịch sử %", commit.

Phiên không có repo (vd chat claude.ai): gửi "Bản mới nhất" trong file này nếu đọc được, nói rõ đó là số của ngày nào.

## Cách tính %
Tính theo khối lượng kế hoạch: mỗi tuần kế hoạch là 1 phần; pha 1 thiết kế (13–25/10) 2 phần, pha 2 (26/10–28/12) 9 phần, tổng 11. **Từ 17/11 thêm 0,5 phần cho gói sửa Auth P0 (việc chen ngang 16–17/11), pha 2 thành 9,5, tổng 11,5**; vì vậy % từ 17/11 thấp hơn cách tính cũ khoảng 1 điểm. Việc "code xong, chờ anh thử máy thật" vẫn tính xong, kèm ghi chú.

| Tuần | Gói việc | Trọng số | Xong 23/12 |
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
| 14–20/12 | Tổng kết chuyến, xóa chuyến dọn hình | 1 | 1 (Tổng kết chuyến, Thông báo, thẻ Số dư, đề nghị sửa đã lên Production 15/12; iPhone anh thử đạt) |
| 21–28/12 | Sửa lỗi, hướng dẫn cài, tạo chuyến Đà Lạt thật | 1 | 0,75 (canh khung hình bill, hình đại diện nhóm, 21 loại khoản, hướng dẫn cài iPhone, thanh nhắc cài; chuyến thật "Đà lạt bộ 4 nguyên tử" 4/4 người đã vào, thủ quỹ Kiệt dùng Google; 16/12 thêm: nhập Sổ nợ cũ, mất mạng vẫn ghi tiền nhóm, QR từng người, sửa tuổi nợ, phép cộng, xưng hô; còn sửa lỗi tới 28/12; 22/12: gộp 20 commit của `so-no-moi` lên `main`) |
| **Tổng** | | **11,5** | **11,25 = 98%** |

- Thiết kế % = phần pha 1 xong ÷ 2. Code % = phần pha 2 xong ÷ 9.
- Thời gian đã qua = (hôm nay − 13/10) ÷ 76 ngày (13/10 → 28/12).
- Sớm/chậm = (% xong − % thời gian) × 76 ngày. Dương là sớm.

## Luật xét trễ
- **Trễ:** việc có hạn (tuần kế hoạch, mốc pha) đã qua mà chưa xong. Ghi ai đang giữ (Anh / Claude) và trễ mấy ngày.
- **Đang chờ:** việc của anh chưa có hạn, ghi từ ngày nào.
- **Rủi ro:** chưa trễ nhưng chặn mốc sau; ghi "cần trước ngày nào".
- Mốc cứng: thử kín 7–13/12 · Google Publish trước 7/12 · ngừng thêm tính năng 20/12 · sẵn sàng 28/12 · Supabase Free (giữ hoạt động hoặc lên Pro) trước 28/12 · đi Đà Lạt **9/1/2027** (dời 16/12, chuyến 9–12/1).

## Mẫu báo cáo
1. Một dòng: **X%** (thiết kế Y%, code Z%) · thời gian đã qua T% · sớm/chậm N ngày.
2. Đã xong (từ lần báo cáo trước; lần đầu thì tóm tắt tất cả).
3. Tiếp theo: Claude (thứ tự, model) và Anh.
4. Trễ (ai giữ, mấy ngày) và việc đang chờ anh.
5. Rủi ro sắp tới (bảng: việc, cần trước, vì sao).

## Bản mới nhất (23/12/2026, sáng thứ Tư)
> Tài liệu phát hành: `docs/phat-hanh-2026-12.md` (10/12).

**98%** (thiết kế 100%, code 97%) · thời gian đã qua 93% · **sớm khoảng 3 ngày**.

Đã lên Production từ báo cáo 22/12, `main` = `386ffcd` = `so-no-moi` (không migration; lùi thì về `e1e94a0`):
- Sổ nợ: nút Lịch sử ra đầu màn, bỏ mục 5 khoản ở cuối (`e1e94a0`).
- Màn nhóm: nút Chia sẻ link mời cạnh bánh răng; Lịch tháng ô dọc, hình phủ kín ô (`386ffcd`). Chưa thử trên máy thật.

Đang chờ anh quyết: phân tích hành vi cách A (đề xuất 21/12, chưa code; đề xuất làm sau chuyến).

Trễ (chưa nghe anh báo kết quả): chốt UI/flow A–E (hạn 29/11, 24 ngày); thử Production bằng 2 tài khoản (hạn 17/12, 6 ngày); thử mất mạng ghi góp quỹ / Done nha trên Production và xem 21 loại khoản (hạn 20/12, 3 ngày). Chờ từ 23/11: đối chiếu số Thống kê.

Tiếp theo (Claude): sửa lỗi tới 28/12, kiểm cuối 28/12, sao lưu Production 7/1 (anh chạy lệnh).

Rủi ro: bản 22/12 chưa thử trên iPhone thật; đã qua mốc ngừng thêm tính năng 20/12 mà vẫn đổi giao diện; Supabase Free tự ngủ (trước 9/1); mật khẩu database Production chưa đặt lại; hỏi luật sư trước khi mở cho người ngoài nhóm bạn; giấy phép hình, logo, icon trước khi lên cửa hàng.

Tài liệu: 23/12 gộp mọi quyết định vào một `CLAUDE.md`, bản cũ ở `docs/luu-tru/`. `docs-work` đã gộp vào `claude/v3-ghi-no-nhieu-nguoi` 23/12 (anh duyệt); từ nay đẩy tài liệu thẳng lên nhánh này.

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
| 16/12 sáng | 93% | 100% | 92% | 84% | sớm ~7 ngày |
| 16/12 chiều | 97% | 100% | 96% | 84% | sớm ~10 ngày (bảng trọng số, chưa có bản báo cáo riêng) |
| 17/12 | 98% | 100% | 97% | 86% | sớm ~9 ngày |
| 22/12 | 98% | 100% | 97% | 92% | sớm ~4 ngày |
| 23/12 | 98% | 100% | 97% | 93% | sớm ~3 ngày |

Ghi chú: các mốc 28/11–6/12 không còn trong bản ghi (mất cùng môi trường làm việc 9/12).
