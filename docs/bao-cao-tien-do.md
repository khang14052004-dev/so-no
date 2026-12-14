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

| Tuần | Gói việc | Trọng số | Xong 12/12 |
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
| 7–13/12 | Thử kín cả nhóm, sửa lỗi (4/12 đổi: bỏ thử kín, thay bằng kiểm Staging + iPhone) | 1 | 0,98 (Cổng 1–3 xong 9/12; B1, U2, U5 đạt; Lỗi A gộp `main`; 10/12: Đăng xuất + chỉnh Xóa tài khoản lên Production, gia cố 46 hàm áp Staging và Production; U3 để dành; Google Publish xong 12/12; còn soát lại hướng dẫn Safari theo số iOS) |
| 14–20/12 | Tổng kết chuyến, xóa chuyến dọn hình | 1 | 0,8 (Tổng kết chuyến code xong 10–11/12 trên `so-no-moi`, chưa gộp `main`, chưa thử máy thật; xóa chuyến dọn hình đã có từ 3/12; còn: anh duyệt, gộp `main`, thử iPhone/Android) |
| 21–28/12 | Sửa lỗi, hướng dẫn cài, tạo chuyến Đà Lạt thật | 1 | 0,1 (làm sớm 11/12: canh khung hình bill, xem hình đại diện nhóm, thêm 14 loại khoản + bảng chọn, loại mới dùng lên đầu; còn hướng dẫn cài, tạo chuyến thật) |
| **Tổng** | | **11,5** | **10,38 = 90%** |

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

## Bản mới nhất (14/12/2026, sáng thứ Hai)
> Tài liệu phát hành: `docs/phat-hanh-2026-12.md` (10/12).

**90%** (thiết kế 100%, code 88%) · thời gian đã qua 82% · **sớm khoảng 7 ngày**. Không đổi so với 12/12 vì cuối tuần chưa có commit mới; khoảng sớm giảm ~1 ngày do thời gian trôi.

Đã xong (12/12 → 14/12): chỉ phần bảo mật và Google Publish đã ghi ở bản 12/12 (Publish, khóa bản sao lưu bằng mật khẩu và chép lên OneDrive, đặt lại mật khẩu database Production). `main` vẫn `0d011f4`; `so-no-moi` vẫn `73b4653`; không đổi database.

Việc của anh và lý do:
| Việc | Mục đích | Cần trước |
|---|---|---|
| Thử iPhone: Tổng kết (bảng chia sẻ), canh khung hình, camera zoom | iPhone khác Android ở bảng chia sẻ; cả nhóm Đà Lạt dùng iPhone | 20/12 |
| Xem lại 21 loại khoản (đổi tên, bỏ, thêm) | Em đoán chủ đề, anh biết nhóm hay chi gì | 20/12 |
| Duyệt gộp Tổng kết, khóa zoom, canh khung, loại khoản vào `main` | Đưa lên Production; em không tự gộp vì có dữ liệu thật | 20/12 |
| Đối chiếu số Thống kê với Sổ nợ và Số dư | Em chỉ kiểm bằng giả lập; số tiền sai là mất lòng tin | Đang chờ từ 23/11 |
| `link` lại Staging | Máy anh đang trỏ Production, `db push` lần sau dễ nhầm | Trước lần `db push` kế |
| Chọn Supabase Free hay lên Pro | Free tự ngủ khi ít hoạt động | 28/12 |
| Hỏi luật sư về dữ liệu cá nhân | Em chỉ suy luận từ văn bản luật | Trước khi mở cho người ngoài nhóm bạn |

Tiếp theo (Claude): gộp tính năng mới vào `main` khi anh duyệt (Staging → anh duyệt → `main`); hướng dẫn cài app (thanh nhắc cài, hướng dẫn iPhone có hình, soát chữ Safari theo số iOS); tạo chuyến Đà Lạt thật (21–28/12); chụp bản sao lưu mới khoảng 1/1 và sau chuyến. Sau chuyến: B2, B3, Chia theo món, ô tìm trong bảng loại khoản.

Trễ: chốt UI/flow A–E (hạn 29/11) trễ 15 ngày, anh giữ (nhiều mục đã hoãn sau chuyến, đề xuất đóng).

Rủi ro: iPhone chưa thử, còn 6 ngày tới mốc ngừng thêm tính năng 20/12 (iPhone chỉ cho gọi bảng chia sẻ ngay trong cú bấm); nguồn hình kẹp, mảnh giấy, logo ngân hàng, chữ DONE NHA chưa rõ giấy phép (trước lên cửa hàng ứng dụng); Supabase Free trước 28/12; pháp lý chưa hỏi luật sư; Supabase bảo trì 15/12 21:15–22:15.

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

Ghi chú: các mốc 28/11–6/12 không còn trong bản ghi (mất cùng môi trường làm việc 9/12).
