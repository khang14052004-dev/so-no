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

| Tuần | Gói việc | Trọng số | Xong 11/12 |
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
| 14–20/12 | Tổng kết chuyến, xóa chuyến dọn hình | 1 | 0,8 (Tổng kết chuyến code xong 10–11/12 trên `so-no-moi`, chưa gộp `main`, chưa thử máy thật; xóa chuyến dọn hình đã có từ 3/12; còn: anh duyệt, gộp `main`, thử iPhone/Android) |
| 21–28/12 | Sửa lỗi, hướng dẫn cài, tạo chuyến Đà Lạt thật | 1 | 0 |
| **Tổng** | | **11,5** | **10,2 = 89%** |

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

## Bản mới nhất (11/12/2026, chiều)
> Tài liệu phát hành: `docs/phat-hanh-2026-12.md` (10/12).

**89%** (thiết kế 100%, code 86%) · thời gian đã qua 78% · **sớm khoảng 8 ngày**. Tăng 7 điểm so với chiều 10/12 (chủ yếu do tuần 14–20/12 làm sớm: Tổng kết chuyến).

Đã xong (10/12 chiều → 11/12), tất cả trên nhánh `so-no-moi` (Staging), CHƯA gộp `main`:
- **Khóa phóng to trang bằng hai ngón** toàn app và **zoom camera khi chụp bill** (chụm hai ngón hoặc 1×/2×/3×).
- **Tổng kết chuyến** (`/g/<id>/tong-ket`, ảnh story 1080×1920): làm lại nhiều vòng theo góp ý và Figma của anh: kiểu bìa sổ dán, tờ lịch tháng đi có kẹp (hình của anh), thẻ polaroid theo Figma 108:66, vé Tổng chi + hóa đơn nhỏ theo Figma 103:66, tiêu đề recap với dòng "ngày đi → ngày về" mũi tên gợn sóng (113:87), chọn tối đa 8 hình, hình nền tự up có lớp tối, kéo/xoay/phóng được từng hình, tiêu đề, vé, hóa đơn (thanh Cỡ/Xoay), nút Bước trước / Bước sau, Xếp lại, giữ nguyên chỉnh tay khi thoát ra vào lại (hình nền lưu trên máy). `npm test` 307 đạt, build đạt.
- Xuất 8 ảnh mẫu (1–8 hình) gửi anh để dùng trên Figma; không đưa lên Figma được vì máy làm việc bị chặn tải lên Figma.

Việc hoãn sau chuyến Đà Lạt: B2, B3, Chia theo món. U3 để nhánh `u3-toast`, không gộp.

Tiếp theo:
- Claude: gộp Tổng kết chuyến + khóa zoom vào `main` khi anh duyệt (qua Staging → anh duyệt → `main`; không có migration); hướng dẫn cài, tạo chuyến Đà Lạt thật (21–28/12); nút tải hình QR báo rõ hơn (nếu anh muốn); sau chuyến: B2, B3, Chia theo món. Anh nói khi cần chỉnh Tổng kết thêm.
- Anh: thử Tổng kết trên điện thoại thật (nhất là iPhone: Chia sẻ hình, hình bill thật từ máy chủ); Google Publish + email liên hệ; chép bản sao lưu Production sang ổ thứ hai; `link` lại Staging; xử lý mật khẩu database trong lịch sử PowerShell.

Trễ:
- Google Publish (hạn 7/12): trễ 4 ngày, anh giữ.
- Chốt UI/flow A–E (hạn 29/11): trễ 12 ngày, anh giữ (nhiều mục đã hoãn sau chuyến).
- Duyệt bàn giao Lịch và Vào nhóm: trễ ~48 ngày, đề xuất đóng.

Đang chờ anh:
- Google Publish, email liên hệ thật (từ 25/11)
- Đối chiếu số S5 Thống kê (từ 23/11)
- Duyệt gộp Tổng kết chuyến vào `main`; thử iPhone (Android đã thử đạt 11/12) (từ 11/12)
- `link` lại Staging, xử lý mật khẩu database sau khi sao lưu (từ 10/12)

Rủi ro:
| Việc | Cần trước | Vì sao |
|---|---|---|
| Tổng kết chuyến: anh đã thử trên Android (hình bill thật, đăng Instagram story, 11/12 16:27) đạt; còn iPhone (bảng chia sẻ) và camera zoom chưa thử | 20/12 (ngừng thêm tính năng) | iPhone chỉ cho gọi bảng chia sẻ ngay trong cú bấm |
| Hình kẹp, mảnh giấy, logo ngân hàng, chữ DONE NHA có nguồn chưa rõ giấy phép | trước lên cửa hàng ứng dụng | nhãn hiệu và tài nguyên của bên khác |
| Google Publish | trước mở cho người ngoài nhóm | chưa Publish thì chỉ email trong Test users đăng nhập được |
| Bản sao lưu Production chỉ một bản ở ổ D, chưa có khóa | ngay, rồi xóa sau chuyến | chứa dữ liệu thật của nhóm |
| Mật khẩu database Production nằm trong lịch sử PowerShell | ngay | ai mở máy đọc được; đặt lại mật khẩu hoặc xóa tệp lịch sử |
| `db push` sau này lỡ nhầm đích (đang `link` Production) | trước lần `db push` kế | chỉ cần `link` lại Staging |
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
| 11/12 | 89% | 100% | 86% | 78% | sớm ~8 ngày |

Ghi chú: các mốc 28/11–6/12 không còn trong bản ghi (mất cùng môi trường làm việc 9/12).
