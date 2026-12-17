# Bảng trạng thái chuẩn của thành phần (bản nháp 17/12, chờ anh duyệt)

Mỗi thành phần có đủ 6 trạng thái: mặc định, nhấn, đang chờ, xong, lỗi, hủy. Cột "Hiện có" ghi đúng hành vi app trên bản thử `so-no-moi` (17/12). Ô in nghiêng là đề xuất, chưa làm.

Quy ước chung:
- **Nhấn:** co 0,96 ngay khi chạm, thả ra giãn về trong 120ms. Máy bật giảm ảnh động vẫn giữ.
- **Đang chờ:** `aria-busy`, vòng quay chỉ hiện nếu quá 300ms. Chữ nút đổi sang "Đang …" ở nút nhỏ.
- **Xong:** dấu tích trên nút ~0,9 giây và rung "xong". Rời màn thì khoản vừa ghi bay vào chỗ ở màn đích.
- **Lỗi:** câu báo nói thao tác nào chưa được ghi nhận và làm gì tiếp. Ô nhập có viền đỏ (`aria-invalid`). Bấm nút chưa bấm được thì rung "lỗi" 2 nhịp. Không lắc.
- **Hủy:** đóng bảng bằng X, nền mờ, kéo xuống, Esc hoặc nút back. Đóng không làm mất dữ liệu đã gõ.

| Thành phần | Mặc định | Nhấn | Đang chờ | Xong | Lỗi | Hủy |
|---|---|---|---|---|---|---|
| Nút vàng (Ghi nợ, Góp quỹ…) | Vàng, chữ nói đúng việc | Co 0,96 | Vòng quay sau 300ms | Dấu tích + rung; form xóa; dòng người sáng lên (Sổ nợ) | Mờ (`aria-disabled`), bấm thì rung lỗi + câu lý do | — |
| Done nha (Thêm khoản chi) | Sticker | Co | "Đang lưu…" | Rung, về Lịch, thẻ bay vào Xấp, viền vàng tắt dần, toast | Câu đỏ dưới thẻ; mất mạng thì lưu máy | Nút quay lại (không hỏi lại, *đề xuất: hỏi khi đã gõ giá*) |
| Done nha / Đã nhận ở Cân đối | Nút trên dòng | Co | Khóa nút | Rung + thanh Hoàn tác có vạch đếm lùi 8 giây | Toast nguyên nhân | Hoàn tác |
| Bảng đáy | Trượt lên 240ms, nền mờ dần | — | — | Đóng khi chọn xong | Câu báo trong bảng | X / nền / kéo xuống / back; thả chưa tới ngưỡng thì bật về |
| Công tắc | Núm trái, nền xám | Núm giãn | — | Núm trượt, nền xanh dần, rung nhẹ | — | Bấm lại |
| Ô chọn (Segmented) | Viên trắng | Co | — | Viên trượt sang lựa chọn mới | — | — |
| Dòng người Sổ nợ | Dòng phẳng | Co | — | Sáng vàng nhạt khi vừa ghi | — | Vuốt trái hiện Trả hết / Nhắc nợ; chạm dòng hay vuốt phải đóng |
| Thanh menu | Viên vàng ở mục đang xem | Co, rung nhẹ | — | Viên lướt giãn sang mục mới, trang lướt theo hướng | — | Back về Nhóm |
| Ô nhập | Viền xanh 1px khi chọn | — | — | — | Viền đỏ + câu báo | — |
| Thanh Hoàn tác | Hiện lên từ dưới | — | — | Vạch đếm lùi chạy hết thì ẩn | — | Bấm Hoàn tác |
| Nhấn giữ (người, chip) | — | Rung "giữ" sau 0,45 giây | — | Mở bảng tác vụ | — | — |

Câu hỏi chờ anh:
1. Rời Thêm khoản chi khi đã gõ giá: hỏi lại "Bỏ khoản đang ghi?" hay giữ nháp trên máy?
2. Vuốt dòng người: có cần lần đầu hiện gợi ý (dòng nhích sang trái một chút) để người dùng biết vuốt được?
3. Rung "xong" cho mọi khoản ghi, hay chỉ những khoản tiền (bỏ rung ở thao tác như đổi tên)?
