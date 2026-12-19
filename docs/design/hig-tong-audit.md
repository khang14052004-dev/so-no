# Audit Done Nha theo Apple HIG – Foundations, Patterns, Components

Ngày 18/12/2026. Code: `done-nha` nhánh `so-no-moi`, commit `f08accb`. Chỉ đề xuất, chưa sửa code.
Nguồn: `apple-hig-foundations-patterns-components.md`. Hai audit trước: `icon-design-audit.md`, `layout-organization-audit.md`.

## 1. Kết luận nhanh
Done Nha đã khớp Apple ở hầu hết các mẫu khó: hoãn đăng nhập (khách trước), xóa tài khoản trong app, xin quyền camera đúng lúc, khung chờ + bản lưu khi mất mạng, mỗi màn một nút chính, bảng đáy có thanh kéo và vuốt đóng, rung đúng nghĩa (chỉ khi máy chủ nhận), báo lỗi sát chỗ sai, tôn trọng Giảm chuyển động.

Đợt này có **1 việc cần anh quyết sớm** (khóa phóng to trang), **3 việc nên làm**, **4 ý nhỏ / sau chuyến**.

## 2. Đang làm tốt
| Apple | Done Nha |
|---|---|
| Hoãn đăng nhập; giải thích lợi ích tài khoản | Dùng bằng khách; "Lưu bằng Google" khi cần giữ tên |
| Xóa tài khoản trong app, dễ tìm, nói khi xong | Tôi › Xóa tài khoản, 3 chặng, xóa ngay |
| Xin quyền khi dùng tính năng | Camera chỉ khi bấm Chụp; bị chặn thì gợi Up hình |
| Hiện gì đó ngay; dữ liệu lưu khi mất mạng; không hộp cảnh báo khi mở app | Bản lưu `dn.snap.*`, thanh "Mất mạng · bản lưu 14:05" |
| 1–2 nút nổi bật mỗi màn; nút xóa không làm nút chính | Một nút vàng; xóa dùng đỏ / bấm 2 lần |
| Không hỏi lại cho thao tác thường gặp, hoàn tác được | Xóa khoản có Hoàn tác, không hộp hỏi |
| Vòng quay trong nút khi chưa xong ngay | `aria-busy`, vòng quay sau 300ms |
| Sheet: thanh kéo, vuốt xuống đóng, một bảng một lúc | `sheetDrag.js` (17/12), `backLayer` |
| Rung theo nghĩa, đi kèm phản hồi khác | `haptic()` chỉ khi máy chủ nhận, kèm dấu tích |
| Hiện kết quả hoàn tác | `markJust` nháy dòng vừa khôi phục |
| Kiểm tra ngay khi nhập; nút chỉ bật khi đủ | "= 276.000đ", nút mờ + lý do (`aria-disabled`) |
| Màn trống có bước tiếp | Báo nợ trống: "Chưa ghi nợ ai" + Ghi nợ |
| Gợi ý theo ngữ cảnh thay vì loạt màn hướng dẫn | Gợi ý vuốt một lần (`dn.hint.swipe`) |
| Không giải thích thành phần chuẩn; chữ ngắn | Luật viết 29/10 (bỏ câu hướng dẫn tĩnh) |
| Tránh "chúng tôi" | Không có chỗ nào dùng "chúng tôi" |
| Tùy chọn theo việc để ngay tại màn đó | Bánh răng Ghi nhanh, công tắc trong Tổng kết |
| Bước tăng giảm đi kèm ô gõ | Chia đều: − ô số người + |
| Dùng bảng chia sẻ hệ thống | `navigator.share`, không tự làm lại |
| Giảm chuyển động | Phương án B 17/12 |

## 3. Vấn đề

### H1. App khóa phóng to trang (cần anh quyết)
- **Hiện trạng:** `index.html` đặt `maximum-scale=1, user-scalable=no`; `lib/noZoom.js` chặn cử chỉ hai ngón toàn app (anh dặn 11/12, để khỏi lỡ phóng khi thao tác). Chữ dùng cỡ px cố định.
- **Apple (Accessibility, Typography):** cho người dùng **phóng chữ ít nhất 200%**; bố cục phải chịu được chữ to. WCAG 1.4.4 cũng yêu cầu như vậy.
- **Hệ quả:** người mắt kém (nhóm lớn tuổi, đọc số tiền nhỏ ở dòng phụ) không phóng được để đọc. Đây là chỗ duy nhất trong đợt này Done Nha **ngược** hướng Apple.
- **Lựa chọn:**

| | A. Giữ khóa (hiện tại) | B. Mở lại phóng trang, chỉ khóa chỗ cần | C. Mở lại + cỡ chữ trong app |
|---|---|---|---|
| Làm gì | Không đổi | Bỏ `user-scalable=no`, `maximum-scale`; chặn hai ngón chỉ ở khung camera và màn chỉnh Tổng kết (`touch-action: none` đã có) | B + công tắc "Chữ lớn" ở Tôi (phóng token cỡ chữ 1,15–1,3 lần) |
| Ưu | Không lỡ phóng khi chạm | Đúng chuẩn; chỗ có cử chỉ riêng vẫn không bị phóng | Đọc rõ mà bố cục vẫn gọn |
| Nhược | Người mắt kém không phóng được | Có thể lỡ phóng khi chạm hai ngón ngoài các khung trên | Phải rà bố cục ở cỡ to (360px) |

  Em đề xuất **B**: lý do khóa ban đầu là cử chỉ hai ngón ở camera và Tổng kết, mà hai chỗ đó đã tự chặn bằng `touch-action`. **C** để sau chuyến.

### H2. "Ghim" và "Xóa khỏi sổ" chỉ có khi nhấn giữ (nên làm)
- **Hiện trạng:** nhấn giữ một người trong bảng chọn người (`PersonPicker` → `SoNoScreen.jsx:1764`) mở: Ghim lên đầu, Đổi tên, Xóa khỏi sổ. "Đổi tên" còn có ở chi tiết người. **Ghim và Xóa khỏi sổ không có đường nào khác.**
- **Apple (Context menus):** mọi mục trong menu nhấn giữ phải có trong giao diện chính, vì nhấn giữ là thao tác ẩn.
- **Đề xuất:** ở chi tiết người, cạnh nút Sửa tên, thêm nút "Ghim" / "Bỏ ghim", và dòng "Xóa khỏi sổ" ở cuối trang. Chỉ hiện khi người đó sạch nợ; còn nợ thì không hiện (giống luật máy chủ). Chỉ là màn Sổ nợ, không đụng máy chủ.

### H3. Bảng có ô nhập: vuốt đóng là mất chữ đang gõ (nên kiểm rồi sửa)
- **Hiện trạng:** Thêm khoản chi đã giữ nháp (`dn.ec.draft`). Các bảng nhỏ có ô nhập vẫn đóng ngay khi vuốt xuống / bấm nền mờ / nút back: Sửa tên, Sửa khoản Sổ nợ, Gửi đề nghị sửa, Người mới. *Em suy từ code bảng đáy dùng chung, chưa bấm thử từng bảng.*
- **Apple (Modality, Sheets):** đang có thay đổi chưa lưu mà đóng thì hỏi lại, hoặc giữ lại.
- **Đề xuất:** đi theo cách Done Nha đã có, giữ nháp thay vì hỏi. Bảng có ô nhập lưu nháp trong phiên, mở lại thấy chữ cũ. Không thêm hộp hỏi.

### H4. Hoàn tác có hạn giờ (nên làm một phần)
- **Hiện trạng:** thanh Hoàn tác tự mất sau 8 giây (xóa khoản nhóm, Cân đối), 7 giây (Sổ nợ), 5 giây (Thông báo), có vạch đếm lùi.
  - Sổ nợ vẫn hủy / ghi bù được trong Lịch sử, không hạn giờ.
  - **Khoản nhóm đã xóa thì sau 8 giây không lấy lại được trong app** (phải ghi lại từ đầu, mất hình).
- **Apple (Accessibility):** hạn chế thứ tự biến mất theo giờ; người cần thêm thời gian (hay dùng trình đọc màn hình) có thể không kịp.
- **Đề xuất:** ở Lịch sử thay đổi của khoản / danh sách Lịch, cho **khôi phục khoản đã xóa** trong vài ngày, dùng cùng cách ghi bù của Hoàn tác (giữ hình). Thanh Hoàn tác giữ nguyên. Đụng màn nhóm (A–E): làm trên `so-no-moi`, anh thử.

### H5. Không theo chế độ tối của máy (ghi nhận, sau chuyến)
- `color-scheme: only light` (chốt 28/10 vì Samsung Internet tự tô tối làm hỏng màu). Apple: người dùng mong mọi app theo chế độ tối, và không nên làm công tắc riêng trong app.
- Sau chuyến: thêm bộ token tối trong Design System (màu tiền phải giữ nghĩa: đỏ / xanh dương / xanh lá đủ tương phản trên nền tối), rồi mới bật. Không làm công tắc trong app.

### H6. Rung không tắt được (ý nhỏ)
- Apple: rung phải là tùy chọn. Done Nha rung khi ghi xong, khi bấm nút đang khóa. Android không có cách đọc cài đặt rung của máy từ web.
- Đề xuất: công tắc "Rung" ở Tôi (lưu qua `useSetting`), mặc định bật.

### H7. Chữ "Đang tải…" chung chung (ý nhỏ)
- 9 chỗ ghi "Đang tải…". Apple: tránh chữ chung chung, nói đang làm gì.
- Đề xuất: theo mẫu đang có "Đang mở Sổ nợ…", đổi thành câu cụ thể ("Đang mở nhóm…", "Đang đọc lịch sử…").

### H8. Lối tắt khi nhấn giữ biểu tượng app (ý sau chuyến)
- Apple (Home Screen quick actions): nhấn giữ biểu tượng app hiện 3–4 việc chính, tiêu đề ngắn, icon quen.
- PWA trên Android hỗ trợ qua `shortcuts` trong manifest (iPhone không có).
- Ứng viên: Ghi nợ, Chia bill, Thêm khoản chi (nhóm gần nhất). Tạm hoãn vì manifest sinh từ `gen-tokens.mjs` và phải thử cài lại app.

### Ghi nhận, không đổi
- **Mở app luôn vào Nhóm** (anh chốt 30/11). Apple khuyên mở lại đúng chỗ cũ. Nháp và chỗ cuộn đã được giữ. Giữ nguyên.
- **Ô số tiền dùng bàn phím chữ** để gõ được "35k", "2tr5", "25k+12". Apple khuyên bàn phím đúng loại. Cách đọc số này là điểm mạnh nên giữ nguyên.
- **Màu ô lịch trùng màu tiền** (anh chốt 21/10). Apple: một màu một nghĩa. Ô lịch luôn có số kèm theo, nên chấp nhận được.

## 4. Tổng hợp ưu tiên của cả 3 audit
| Ưu tiên | Việc | Từ audit | Cỡ |
|---|---|---|---|
| P1 | **H1 mở lại phóng to trang** (chờ anh chọn A/B/C) | Tổng | Nhỏ |
| P1 | L1 cho chép chữ ở vùng nội dung | Layout | Nhỏ |
| P1 | L2 cắt tên giữ số phân biệt ("…Lan 2") | Layout | Nhỏ–vừa |
| P1 | A1 icon trùng nghĩa (đồng bộ / Bước trước), A3–A4 loại thông báo | Icons | Nhỏ |
| P2 | H2 Ghim / Xóa khỏi sổ ở chi tiết người | Tổng | Nhỏ |
| P2 | H3 giữ nháp ở bảng có ô nhập | Tổng | Nhỏ–vừa |
| P2 | L3 thống nhất mũi tên; thang cỡ icon 14/18/20/24 | Layout, Icons | Nhỏ |
| P3 | H4 khôi phục khoản nhóm đã xóa | Tổng | Vừa (A–E) |
| P3 | H6 công tắc rung, H7 chữ "Đang tải", L4 khoảng đệm Xấp | Tổng, Layout | Nhỏ |
| Sau chuyến | H5 chế độ tối, H8 lối tắt biểu tượng, L6 hình người, L7 màn rộng, H1-C chữ lớn | Tổng, Layout | Lớn |

## 5. Cần anh quyết
1. H1: chọn A (giữ khóa), B (mở lại, chỉ khóa camera / Tổng kết) hay C?
2. Làm H2 và H3 (P2) không?
3. H4: thêm khôi phục khoản nhóm đã xóa, hay giữ chỉ Hoàn tác 8 giây?
4. Các câu còn chờ ở hai audit trước (Icons mục 8, Layout mục 6).

*Giới hạn: đọc toàn văn 43 trang liên quan; 64 trang còn lại chỉ đọc tiêu đề và câu nguyên tắc in đậm. Đợt này không xem hình minh họa. Kết luận dựa trên đọc code; riêng H3 cần bấm thử từng bảng để xác nhận.*

## Cập nhật 19/12
- H1 (mở phóng to hai ngón): anh KHÔNG duyệt. Giữ khóa phóng to; người cần chữ to chỉnh cỡ chữ của máy.
- Đã làm ưu tiên 1–3 (trừ H1): `done-nha` d34bd71 trên `so-no-moi`.
