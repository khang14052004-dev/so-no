# Quy ước tương tác Done Nha (bản 2, 17/12; anh duyệt các quyết định lúc 14:39)

Nguyên tắc: Done Nha không cần làm mọi thao tác sinh động. Thao tác quan trọng phải **dễ hiểu, có phản hồi, đáng tin**. Sau mỗi thao tác tiền, người dùng luôn biết 3 điều: mình vừa làm gì, dữ liệu đã được ghi nhận chưa (và ở đâu), quay lại hay khôi phục được không.

Bộ trạng thái dưới đây là **bộ tham chiếu để kiểm tra**, không phải thành phần nào cũng phải đủ. Ô "—" nghĩa là không áp dụng.

## 1. Quy ước chung

**Trạng thái tương tác**
- **Mặc định**
- **Nhấn:** co 0,96 ngay khi chạm, thả ra giãn về trong 120ms. Máy giảm ảnh động: không co, nút tối màu nhẹ (brightness 0,92) lúc nhấn.
- **Focus (bàn phím):** vòng `:focus-visible` 2px. Ô nhập đang chọn: viền xanh 1px.
- **Chưa bấm được:** `aria-disabled` + nút mờ. *Mục tiêu:* lý do phải nhìn thấy được mà không cần bấm (hiện tại vài nút chỉ nói lý do khi bấm; danh sách rà ở mục 4).
- **Đang chờ:** `aria-busy` trên nút, vòng quay chỉ hiện nếu quá 300ms. `aria-busy` không thay cho thông báo: kết quả luôn đi qua vùng `aria-live` (toast, câu báo).
- **Đã chọn / Mở rộng:** `aria-pressed`, `aria-checked`, `aria-expanded` (mũi tên xoay theo `aria-expanded`).

**Kết quả thao tác**
- **Thành công (máy chủ đã nhận):** dấu tích trên nút ~0,9 giây nếu ở lại màn; rời màn thì khoản vừa ghi xuất hiện ở màn đích (phản hồi chính), toast có số tiền + rung "xong" (phụ).
- **Lưu trên máy, chờ gửi (mất mạng):** KHÔNG dấu tích, KHÔNG rung "xong". Câu "Đã lưu … trên máy. Có mạng tự gửi nha.", thẻ/dòng có nhãn **Chờ gửi**. Đây không phải khoản đã ghi nhận trên sổ chung.
- **Thất bại:** câu báo nói thao tác nào chưa được ghi nhận + làm gì tiếp, `aria-live="polite"`. Ô nhập sai: viền đỏ + `aria-invalid` + câu báo. Không lắc. Bấm nút chưa bấm được: rung "lỗi" 2 nhịp (nếu máy hỗ trợ).

**Hành vi thoát**
- **Hủy / Đóng:** dừng thao tác chưa xong, không ghi gì. Đóng bảng bằng X, nền mờ, kéo xuống, Esc, nút back.
- **Quay lại:** về màn trước. Thêm khoản chi mới giữ **nháp trong phiên** (giá, tên, người chia, ai trả, loại, ngày; không giữ hình); ghi xong thì xóa nháp. Nháp không lên sổ.
- **Hoàn tác:** đảo ngược thao tác ĐÃ xong (thanh Hoàn tác có vạch đếm lùi). Khác với Hủy.

**Rung** (chỉ bổ sung; giao diện và chữ phải tự nói đủ khi máy không rung, nhất là iPhone dưới iOS 18)
| Thao tác | Rung |
|---|---|
| Ghi nợ, trả, góp quỹ, khoản chi, Done nha / Đã nhận ở Cân đối (máy chủ đã nhận) | "xong" |
| Công tắc, mở dòng vuốt, nhấn giữ | rất nhẹ |
| Bấm nút chưa bấm được | "lỗi" 2 nhịp |
| Đổi mục thanh menu, đổi tên, sửa ghi chú, lưu trên máy | không rung |

**Giảm ảnh động:** bỏ trượt cả trang, bảng đáy chỉ mờ vào; không co nút (đổi màu); giữ viên trượt nhỏ, xổ xuống, mũi tên, vạch đếm lùi, vòng quay; không nhích gợi ý vuốt.

## 2. Bảng theo thành phần

| Thành phần | Tương tác | Thành công | Chờ gửi / Thất bại | Thoát |
|---|---|---|---|---|
| Nút vàng Ghi nợ (Sổ nợ) | Nhấn, chờ, chưa bấm được | Dấu tích + rung; form trống; dòng người sáng vàng nhạt | Chờ gửi: dòng người sáng, thanh Chờ gửi; lỗi: câu báo trong form | — |
| Done nha (Thêm khoản chi) | Nhấn, "Đang lưu…" | Về Lịch, cuộn tới thẻ mới, thẻ bay nhẹ vào + viền vàng 0,4 giây, toast, rung | Chờ gửi: thẻ có nhãn Chờ gửi, không rung; lỗi: câu đỏ dưới thẻ | Quay lại: giữ nháp |
| Done nha / Đã nhận (Cân đối) | Nhấn, khóa nút khi chờ | Rung, dòng đổi trạng thái | Chờ gửi: toast lưu trên máy | Hoàn tác 8 giây |
| Góp quỹ | Nhấn, chờ | Rung, về Quỹ, toast | Chờ gửi: toast lưu trên máy | Quay lại |
| Bảng đáy | Kéo theo ngón tay | — | — | X, nền, kéo xuống (chưa tới ngưỡng thì bật về), Esc, back |
| Công tắc | Nhấn: núm giãn | Núm trượt, nền đổi màu, rung rất nhẹ | — | Bấm lại |
| Ô chọn (Segmented) | Nhấn, `aria-pressed` | Viên trượt sang lựa chọn mới | — | — |
| Dòng người Sổ nợ | Nhấn; vuốt trái hiện Trả hết / Nhắc nợ (cũng có ở mũi tên xổ xuống) | Sáng vàng nhạt khi vừa ghi | — | Chạm dòng / vuốt phải để đóng |
| Thanh menu | Nhấn | Viên lướt giãn sang mục mới, trang lướt theo hướng | — | Back về Nhóm |
| Ô nhập | Focus viền xanh 1px | — | Viền đỏ + câu báo | — |
| Thanh Hoàn tác | — | — | — | Bấm Hoàn tác trong thời gian vạch chạy |

## 3. Gợi ý vuốt
Lần đầu dòng người đầu tiên lọt hẳn vào màn: dòng nhích trái 64px rồi về (1,1 giây). Chỉ một lần trên máy; tự vuốt mở được thì cũng thôi gợi ý.

## 4. Việc còn lại
- Rà các nút `aria-disabled` chỉ nói lý do khi bấm, đổi sang lý do nhìn thấy được (Sổ nợ Ghi nợ chưa chọn người, Thêm khoản chi chưa có giá…).
