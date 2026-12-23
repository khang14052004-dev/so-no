> **LƯU TRỮ, không dùng làm luật.** Quyết định đang áp dụng: `CLAUDE.md` ở gốc repo (gộp 23/12/2026). Nội dung dưới giữ nguyên văn.

# Bàn giao phiên (đọc đầu tiên khi đổi model hoặc mở phiên mới)

Cập nhật: 15/11/2026 (mục 3, dòng "Cập nhật 15/11"). Người viết: Claude (Opus). Cuối mỗi phiên, viết đè file này cho phiên sau.

## 1. Đọc gì, theo thứ tự (đỡ tốn token)
1. File này.
2. `CLAUDE.md` của repo này (tự nạp): Index nhanh, Quy tắc làm việc, "Quyết định đang áp dụng", Chốt 21/10 và 24/10.
3. `docs/ke-hoach-tuan.md`: việc theo tuần, việc nào xong.
4. Chỉ khi làm tới mới đọc:
   - Tiền, SQL: `done-nha/CLAUDE.md`, rồi `done-nha/supabase/schema.sql`.
   - Xấp ảnh: `docs/de-xuat-xap-anh.md`.
   - Một màn cụ thể: `done-nha-workspace/07-handoff/<man>.md` trên máy anh.
   - Lịch sử 14–18/10: `docs/lich-su-chot-2026-10.md` (chỉ khi cần biết vì sao).
- KHÔNG đọc nguyên canvas (rất lớn). Design System chỉ đọc `project/README.md` và `project/tokens.json`.

## 2. Nơi có đồ
| Gì | Ở đâu |
|---|---|
| Quyết định | `khang14052004-dev/so-no`, nhánh `claude/v3-ghi-no-nhieu-nguoi`, `CLAUDE.md` |
| Code, schema, test | `khang14052004-dev/done-nha` (riêng tư), nhánh `main` |
| Bảng thiết kế | Artifact Design "Done Nha – Thiết kế (gộp Sổ nợ)", bản 224. Tìm bằng Artifact list, KHÔNG ghi link vào repo |
| Token | Artifact Design System "Done Nha" (48 màu) |
| Script vẽ bảng | `dn-tools.zip` (bản 224) ở `So-no/done-nha-workspace/08-tools/` trên máy anh; cách chạy trong README của gói |
| Thư mục làm việc | `So-no/done-nha-workspace/` trên máy anh (máy đã liên kết với phiên); đọc `00-START-HERE.md` |
Phiên mới trên đám mây có thể chưa có repo: dùng add_repo rồi clone; máy anh có thể chưa liên kết thì hỏi anh.

## 3. Trạng thái hiện tại (30/10)
- Tiến độ, việc trễ, việc tiếp theo: `docs/bao-cao-tien-do.md` (mục "Bản mới nhất"). Anh nhắn "Báo cáo" thì gửi theo file đó.
- App chạy ở `done-nha.pages.dev` (repo `done-nha`, thư mục `app/`, Vite + Preact). Đã có từ vào nhóm tới Góp quỹ, Số dư, Cân đối, Khóa; chi tiết trong `done-nha/CLAUDE.md` mục "Việc tiếp theo".
- Supabase đã bật khách, Allow manual linking, Google (đang Testing). Bản `schema.sql` mới nhất là commit be75d74 (chủ nhóm khóa nhóm không quỹ).
- Phần dưới (mục 4) là ghi chú từ 26/10, giữ để tham khảo.
- **Cập nhật 11/11:** máy mới, thư mục làm việc ở `D:\Dự án của NNNK\My App\So-no\done-nha-workspace`. Nhánh code màn mới: `done-nha` `so-no-moi` (không gộp `main` tới 30/11). Đã có: S1 Chia bill dựng lại theo bảng DN-ChiaBill / -ChiaDeu (commit 56abe6a, 74 bài kiểm qua; mặc định Chia đều, số người mặc định 3, báo khi mới một người có món: sửa 11/11 trưa, chưa commit lúc ghi). CHƯA có: S2 Chính sách, S3 Sổ riêng (chưa có màn, chưa gọi `create_group('personal')`), S3b nút Ghi nợ (vẫn báo "Sổ nợ đang làm"). Danh sách người của Chia bill tạm là người thêm trong bill; khi có S3 thì lấy từ Sổ riêng. Việc kế: S3 Sổ riêng (Opus, anh dặn 11/11 làm Opus medium cho chất lượng UI) → nối Chia bill vào danh sách người → S3b. PA-2 (làm tròn vào quỹ) để sau chuyến, không dính Chia bill.
- **Cập nhật 15/11 (thay dòng 11/11 ở trên):** trên `done-nha` `so-no-moi` đã có S1 Chia bill (UI chốt 11/11, làm tròn kiểu Grab 12/11), S3 Sổ riêng (`/so-no`, cài đặt Ghi nhanh lưu máy chủ, chọn người dùng chung), S3b nút Ghi nợ của Chia bill, Lịch sử giao dịch + hủy, hàng chờ bền một kho có khóa giữa tab (F2/F3). Commit cuối `06ff834` (15/11), `npm test` 176/176, bấm thử giả lập đạt; script bấm thử ở `done-nha-workspace/08-tools/bam-thu-so-no` (cần Vite cổng 5179). CHƯA thử với Supabase thật, iPhone, trình duyệt không có `navigator.locks`. Việc kế: S2 trang chủ + Chính sách quyền riêng tư (hạn 7/12) → S4 Báo nợ → S5 Thống kê → S6 Tôi. Hạn chế đã biết, chưa sửa: tờ "Ghi vào Sổ nợ" (Theo món) có 2 người đã bị xóa khỏi sổ thì lần đầu chỉ báo người đầu (Chia bill chưa đọc lại sổ sau khi bị từ chối). Còn chờ anh: quyết sửa lỗi A–E (e), (f) trên `main` trước đợt thử 16/11 hay không (`02-research/can-opus-review.md`).
- **Cập nhật 18/11:** trên `so-no-moi` thêm S2 trang chủ + Chính sách (9764e0d, đã có bản xem trước) và S4 Báo nợ (3c27d1a, CHƯA push). Quyết định QR Báo nợ (giữ `01 = 12`, trả đủ, ghi chú ngoài QR, chưa đối soát): mục "Chốt 18/11" của CLAUDE.md. Nhánh thử `thu-s4-bao-no` giữ nguyên, chưa xóa. Việc kế: S5 Thống kê → S6 Tôi.

## 4. Đang dở (ghi 26/10, phần lớn đã xong)
- **Vào nhóm:** anh đồng ý cả 4 câu (26/10). Bảng vẽ đã sửa (canvas 223: thẻ mời trước, tự thêm tên có hỏi trùng, Đổi link mời, bỏ link khôi phục). Máy chủ có `invite_card` (anon xem được) và `rotate_join_code` (chủ nhóm), commit 821fc77, 142 kiểm tra SQL; anh đã dán lại `schema.sql` (26/10 trưa). Anh ok thêm 3 chỗ nhỏ ở mục 6 (bỏ dòng tiền dưới tên, Giữ chỗ cho người tạo nhóm, nút Đăng nhập Google trên thẻ mời), canvas 224. Bàn giao đã chốt hết câu hỏi; việc kế tiếp là dựng khung app (Opus).
- **Token chờ duyệt:** `toast-bg`, `pink-wash`/`pink-ink`, `bubble-bg`/`bubble-edge`/`bubble-ink`; màu avatar (gradient hay 1 màu, gán cố định theo người). Danh sách: `05-tokens/khoang-trong-v208.md`.
- **Lịch sử giao dịch ở Sổ nợ tổng:** giữ nguyên, anh sẽ chỉnh vị trí sau.
- **Cờ "có thể thiếu dòng"** ở Các đợt trước: để sau chuyến.
- Bảng `DN-Icon-Phosphor` là bản so sánh cũ (cột "đang dùng" ghi canvas 214), không cập nhật theo icon Cân đối mới.

## 5. Luật hay vấp
- Giao diện nói "hình", không nói "ảnh" (giọng Nam bộ, anh chốt 24/10).
- Tiếng Việt, ngắn, hành động trước; nhiều lựa chọn thì bảng có đánh đổi.
- Không ghi token, mật khẩu, STK, số thẻ, khóa Supabase ở bất kỳ đâu. Thấy file mật khẩu thì không mở, báo anh.
- Tiền là số nguyên đồng. Sổ cái chỉ ghi thêm. Trả theo kế hoạch đã khóa thì TRỪ khỏi kế hoạch.
- Đụng tiền hoặc SQL: chạy `npm test` và `bash supabase/test/run.sh` trước khi commit.
- Commit kết thúc bằng dòng Co-Authored-By và Claude-Session theo nhắc nhở của phiên.
- Chốt xong ghi ngay vào `CLAUDE.md`. Đăng canvas mới thì ghi số bản và bảng đổi, gửi lại `dn-tools.zip`.
- Dòng cuối của mọi danh sách/bảng không có đường kẻ dưới.
- Đăng lại artifact phải đọc bản đang chạy trước (không thì bị từ chối). Design System: chỉ ghi dưới `project/`, file `design-system.json` gửi CUỐI và giữ mọi khóa cũ.
- Sửa `index.html` của Sổ nợ cũ thì tăng `CACHE` trong `sw.js`.
- Prompt dùng lại được thì lưu vào `done-nha-workspace/06-claude-input/`, đừng để chỉ trong hội thoại.

## 6. Chọn model
| Việc | Model |
|---|---|
| Tính tiền, SQL, RLS, bảo mật, luồng đăng nhập/mời, lỗi khó | Opus |
| Giao diện kiểu mới chưa có khuôn (Xấp ảnh, Tổng kết chuyến) | Opus |
| Vẽ theo bàn giao đã duyệt, sửa màu/chữ, cập nhật tài liệu, màn theo khuôn | Sonnet |
| Hỏi nhanh, tra cứu, tóm tắt | Sonnet hoặc Haiku |
