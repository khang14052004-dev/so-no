# Quy ước tương tác Done Nha (bản 3, 17/12: bản 2 đã duyệt 14:39 + khóa thêm 4 điểm lúc 14:48)

Nguyên tắc: Done Nha không cần làm mọi thao tác sinh động. Thao tác quan trọng phải **dễ hiểu, có phản hồi, đáng tin**. Sau mỗi thao tác tiền, người dùng luôn biết 3 điều: mình vừa làm gì, dữ liệu đã được ghi nhận chưa (và ở đâu), quay lại hay khôi phục được không.

Bộ trạng thái dưới đây là **bộ tham chiếu để kiểm tra**, không phải thành phần nào cũng phải đủ. Ô "—" nghĩa là không áp dụng.

## 1. Quy ước chung

**Trạng thái tương tác**
- **Mặc định**
- **Nhấn:** co 0,96 ngay khi chạm, thả ra giãn về trong 120ms. Máy giảm ảnh động: không co, nút tối màu nhẹ (brightness 0,92) lúc nhấn.
- **Focus (bàn phím):** vòng `:focus-visible` 2px. Ô nhập đang chọn: viền xanh 1px.
- **Chưa bấm được:** `aria-disabled` + nút mờ. *Mục tiêu:* lý do phải nhìn thấy được mà không cần bấm (hiện tại vài nút chỉ nói lý do khi bấm; danh sách rà ở mục 4).
- **Đang chờ:** `aria-busy` trên nút, vòng quay chỉ hiện nếu quá 300ms. `aria-busy` không thay cho thông báo: kết quả luôn đi qua vùng `aria-live` (toast, câu báo).
- **Đã chọn / Mở rộng:** chọn MỘT trong nhiều lựa chọn loại trừ nhau (Segmented: Ghi nợ/Ghi trả, Ngày/Tuần/Tháng…) dùng `radiogroup` + `radio` + `aria-checked`; nút bật/tắt độc lập dùng `aria-pressed`; chuyển vùng nội dung kiểu tab (Lịch / Số dư / Quỹ) dùng `tablist` / `tab` + `aria-selected`; vùng xổ xuống dùng `aria-expanded` (mũi tên xoay theo).

**Kết quả thao tác**
- **Thành công (máy chủ đã nhận):** dấu tích trên nút ~0,9 giây nếu ở lại màn; rời màn thì khoản vừa ghi xuất hiện ở màn đích (phản hồi chính), toast có số tiền + rung "xong" (phụ).
- **Lưu trên máy, chờ gửi (mất mạng):** KHÔNG dấu tích, KHÔNG rung "xong", KHÔNG thanh Hoàn tác. Câu "Đã lưu … trên máy. Có mạng tự gửi nha." (toast chỉ là phụ) và **nhãn Chờ gửi nằm lâu dài ngay tại dòng / thẻ / lượt tương ứng** tới khi máy chủ nhận. Đây không phải khoản đã ghi nhận trên sổ chung. Muốn bỏ một khoản đang chờ thì dùng thao tác riêng "Bỏ khoản chờ" (không gọi là Hoàn tác).
- **Thất bại:** câu báo nói thao tác nào chưa được ghi nhận + làm gì tiếp, `aria-live="polite"`. Ô nhập sai: viền đỏ + `aria-invalid` + câu báo. Không lắc. Bấm nút chưa bấm được: rung "lỗi" 2 nhịp (nếu máy hỗ trợ).

**Hành vi thoát**
- **Hủy / Đóng:** dừng thao tác chưa xong, không ghi gì. Đóng bảng bằng X, nền mờ, kéo xuống, Esc, nút back.
- **Quay lại:** về màn trước. Thêm khoản chi mới giữ **nháp trong phiên** (giá, tên, người chia, ai trả, loại, ngày; không giữ hình); ghi xong thì xóa nháp. Nháp không lên sổ.
- **Hoàn tác:** đảo ngược thao tác máy chủ ĐÃ xác nhận (thanh Hoàn tác có vạch đếm lùi). Chỉ hiện khi máy chủ xác nhận thành công; khoản chờ gửi không có Hoàn tác mà có "Bỏ khoản chờ". Khác với Hủy.

**Rung** (chỉ bổ sung; giao diện và chữ phải tự nói đủ khi máy không rung, nhất là iPhone dưới iOS 18)
| Thao tác | Rung |
|---|---|
| Ghi nợ, trả, góp quỹ, khoản chi, Done nha / Đã nhận ở Cân đối (máy chủ đã nhận) | "xong" |
| Công tắc, mở dòng vuốt, nhấn giữ | rất nhẹ |
| Bấm nút chưa bấm được | "lỗi" 2 nhịp |
| Đổi mục thanh menu, đổi tên, sửa ghi chú, lưu trên máy | không rung |

**Giảm ảnh động:** bỏ trượt cả trang, bảng đáy chỉ mờ vào; không co nút (đổi màu); giữ viên trượt nhỏ, xổ xuống, mũi tên, vạch đếm lùi, vòng quay; KHÔNG chạy gợi ý vuốt (xem mục 3).

## 2. Bảng theo thành phần

| Thành phần | Tương tác | Thành công | Chờ gửi / Thất bại | Thoát |
|---|---|---|---|---|
| Nút vàng Ghi nợ (Sổ nợ) | Nhấn, chờ, chưa bấm được | Dấu tích + rung; form trống; dòng người sáng vàng nhạt | Chờ gửi: dòng người sáng, thanh Chờ gửi; lỗi: câu báo trong form | — |
| Done nha (Thêm khoản chi) | Nhấn, "Đang lưu…" | Về Lịch, cuộn tới thẻ mới, thẻ bay nhẹ vào + viền vàng 0,4 giây, toast, rung | Chờ gửi: thẻ có nhãn Chờ gửi, không rung; lỗi: câu đỏ dưới thẻ | Quay lại: giữ nháp |
| Done nha / Đã nhận (Cân đối) | Nhấn, khóa nút khi chờ | Rung, dòng đổi trạng thái, Hoàn tác 8 giây | Chờ gửi: nhãn Chờ gửi tại dòng chuyển + toast; không Hoàn tác | Hoàn tác (chỉ khi máy chủ đã nhận) |
| Góp quỹ | Nhấn, chờ | Rung, về Quỹ, toast | Chờ gửi: nhãn Chờ gửi tại dòng góp ở Quỹ + toast | Quay lại |
| Bảng đáy | Kéo theo ngón tay | — | — | X, nền, kéo xuống (chưa tới ngưỡng thì bật về), Esc, back |
| Công tắc | Nhấn: núm giãn | Núm trượt, nền đổi màu, rung rất nhẹ | — | Bấm lại |
| Ô chọn (Segmented) | Nhấn, `aria-pressed` | Viên trượt sang lựa chọn mới | — | — |
| Dòng người Sổ nợ | Nhấn; vuốt trái hiện Trả hết / Nhắc nợ (cũng có ở mũi tên xổ xuống) | Sáng vàng nhạt khi vừa ghi | — | Chạm dòng / vuốt phải để đóng |
| Thanh menu | Nhấn | Viên lướt giãn sang mục mới, trang lướt theo hướng | — | Back về Nhóm |
| Ô nhập | Focus viền xanh 1px | — | Viền đỏ + câu báo | — |
| Thanh Hoàn tác | — | — | — | Bấm Hoàn tác trong thời gian vạch chạy |

## 3. Gợi ý vuốt
CHỈ khi máy KHÔNG bật giảm ảnh động: lần đầu dòng người đầu tiên lọt hẳn vào màn thì nhích trái 64px rồi về (1,1 giây). Chỉ một lần trên máy; tự vuốt mở được thì cũng thôi gợi ý. Máy bật giảm ảnh động: không chạy hiệu ứng; nếu cần thì dùng một dòng chữ tĩnh một lần ("Vuốt trái để Trả hết, Nhắc nợ"). Trả hết / Nhắc nợ luôn mở được bằng mũi tên xổ xuống.

## 4. Rà soát bản thử theo bản 3 (17/12, chưa sửa code)

Đánh dấu: ✅ Đúng chuẩn · ⚠️ Chưa đúng chuẩn · ⏳ Chưa triển khai. Rà trên bản `so-no-moi` (chuyển động đang thử), không phải app thật.

| # | Hành vi | Ở đâu | Đánh dấu | Ghi chú |
|---|---|---|---|---|
| 1 | Nhấn co 0,96 / giảm ảnh động thì tối màu | Mọi nút, chip, dòng, thanh menu | ✅ | |
| 2 | Vòng focus bàn phím 2px | Toàn app (`:focus-visible`) | ✅ | |
| 3 | Ô nhập viền xanh 1px khi chọn | Màn mới | ✅ | |
| 4 | Ô nhập viền xanh 1px khi chọn | Màn nhóm (base.css còn 2–2,5px) | ✅ | Đã đổi 1px (17/12, `8eee6a1`) |
| 5 | Nút mờ nói lý do mà không cần bấm | Ghi nợ (chưa chọn người / chưa gõ tiền), Done nha khoản chi (chưa có giá), Khóa cân đối | ✅ | Ghi nợ, Done nha khoản chi, Góp quỹ đã có câu lý do dưới nút (17/12). Nút mờ ở màn khác vẫn nói lý do khi bấm |
| 6 | Segmented dùng radio + `aria-checked` | `Segmented` (ui.jsx) | ✅ | Đã đổi radiogroup + `aria-checked`, mũi tên trái/phải (17/12) |
| 7 | Lịch / Số dư / Quỹ dùng tablist / tab | Màn nhóm | ✅ | Đã đổi tablist / tab + `aria-selected` (17/12) |
| 8 | Kết quả qua vùng `aria-live` | Toast, câu báo form | ✅ | |
| 9 | Ghi nợ: dấu tích + rung khi máy chủ nhận | Sổ nợ › Ghi nhanh, ghi trả nhanh | ✅ | |
| 10 | Ghi nợ chờ gửi: không tích, nhãn lâu dài | Sổ nợ (thanh Chờ gửi theo lượt ghi) | ✅ | |
| 11 | Khoản chi: thẻ về chỗ, rung khi máy chủ nhận | Thêm khoản chi → Lịch | ✅ | |
| 12 | Khoản chi chờ gửi: nhãn Chờ gửi trên thẻ, không rung | Xấp hình, Lịch tháng | ✅ | |
| 13 | Done nha ở Cân đối: Hoàn tác chỉ khi máy chủ nhận | Cân đối | ✅ | Lưu trên máy chỉ có toast, không Hoàn tác |
| 14 | Done nha ở Cân đối chờ gửi: nhãn Chờ gửi tại dòng chuyển | Cân đối | ✅ | Nhãn "Chờ gửi" tại dòng chuyển (17/12) |
| 15 | Góp quỹ chờ gửi: nhãn Chờ gửi tại dòng góp | Quỹ | ✅ | Dòng ghi "Lưu trên máy … · chưa tới thủ quỹ" + nhãn Chờ gửi (17/12) |
| 16 | Đã nhận / xác nhận góp chờ gửi: nhãn tại dòng | Quỹ, Cân đối | ✅ | Nhãn Chờ gửi tại dòng góp / dòng chuyển (17/12) |
| 17 | Bỏ khoản chờ tách khỏi Hoàn tác | Sổ nợ (Bỏ khoản chờ ✅); nhóm: Xóa khoản chờ gửi ở chi tiết khoản | ✅ | |
| 18 | Hoàn tác lệnh hủy còn chờ gửi | Sổ nợ › Lịch sử | ✅ | Lệnh hủy chờ gửi không còn thanh Hoàn tác; hàng chờ có "Bỏ lệnh hủy" (17/12) |
| 19 | Kéo bảng đáy để đóng | Mọi bảng có nền mờ | ✅ | |
| 20 | Nháp Thêm khoản chi trong phiên | Thêm khoản chi | ✅ | |
| 21 | Gợi ý vuốt chỉ khi không giảm ảnh động | Sổ nợ | ✅ | |
| 22 | Gợi ý chữ tĩnh khi giảm ảnh động | Sổ nợ | ⏳ | Tùy chọn ("nếu cần") |
| 23 | Rung chỉ cho thao tác tiền đã ghi nhận | Toàn app | ✅ | |
| 24 | Đường thay cho vuốt | Mũi tên xổ xuống dòng người | ✅ | |

Tóm tắt: 15 ✅ · 6 ⚠️ · 3 ⏳. Ưu tiên trước chuyến (nhóm tiền + offline): #14, #15, #16, #18. Sau đó: #5, #6, #7. #4 theo việc A–E. #22 tùy anh.

## 4. Việc còn lại
- Rà các nút `aria-disabled` chỉ nói lý do khi bấm, đổi sang lý do nhìn thấy được (Sổ nợ Ghi nợ chưa chọn người, Thêm khoản chi chưa có giá…).
