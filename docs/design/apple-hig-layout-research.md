# Nghiên cứu Apple HIG – Layout and organization, áp dụng cho Done Nha

Ngày: 17/12/2026. Người làm: Claude (Opus). Đi kèm: `layout-organization-audit.md` (đối chiếu từng chỗ trong app).

## 1. Phạm vi và mức độ đã đọc

| Nội dung | Đã đọc? | Ghi chú |
|---|---|---|
| Trang tổng `layout-and-organization` | **Đọc hết** | Mở trên Chrome của anh. Trang chỉ là mục lục 10 thành phần. |
| 10 trang con: Boxes, Collections, Column views, Disclosure controls, Labels, Lists and tables, Lockups, Outline views, Split views, Tab views | **Đọc hết chữ** | Lấy bản Markdown chính thức của từng trang (cùng tên miền Apple, đọc ngay trong Chrome), từ đầu tới Change log. |
| Hình minh họa | **Xem trực tiếp** ở Lists and tables, Disclosure controls; các trang còn lại đọc qua mô tả chữ của Apple | Hình ở các trang còn lại chủ yếu là hình macOS / tvOS / Apple Watch, không áp cho Done Nha. |
| Trang liên quan (Layout, Sidebars, Segmented controls, Sheets, Drag and drop) | Chưa đọc | Chỉ đọc khi cần cho đề xuất cụ thể. |

## 2. Tóm tắt từng thành phần

### 2.1 Boxes (khối gom nhóm)
- Khối dùng viền hoặc nền để gom thông tin liên quan, có thể có tiêu đề.
- **Giữ khối nhỏ so với màn chứa nó**: khối to gần bằng màn thì mất tác dụng tách nhóm và làm chật.
- **Không lồng khối trong khối**; muốn chia nhỏ bên trong thì dùng khoảng cách và canh hàng.
- Tiêu đề khối: cụm ngắn, viết hoa kiểu câu, không dấu chấm cuối.
- iOS mặc định dùng nền phụ (secondary/tertiary background) cho khối.

### 2.2 Collections (lưới, hàng hình)
- Hợp với nội dung là **hình**. Dùng hàng ngang hoặc lưới chuẩn, tránh bố cục lạ.
- Nội dung chữ thì dùng danh sách thay lưới.
- Chọn mục phải dễ: chừa đệm quanh hình.
- Mặc định: chạm để chọn, nhấn giữ để sửa, vuốt để cuộn.
- Có hiệu ứng khi thêm / xóa / sắp lại.
- **iOS: cẩn thận khi bố cục tự đổi.** Tránh đổi bố cục khi người dùng đang xem, trừ khi họ bấm làm việc đó.

### 2.3 Column views, Outline views (chỉ macOS)
- Duyệt dữ liệu nhiều tầng theo cột (Finder) hoặc dạng cây có tam giác xổ.
- **Không có trên iPhone.** Ý dùng được: nhớ trạng thái mở/đóng của người dùng; cắt chữ ở giữa ("Nguyễn…Lan 2") để giữ cả đầu và cuối.

### 2.4 Disclosure controls (xổ ra / thu lại)
- Ẩn chi tiết tới khi cần; thứ hay dùng để trên, nâng cao ẩn mặc định.
- Hai loại:
  - **Tam giác xổ**: trỏ vào trong (›) khi đóng, trỏ xuống khi mở. Dùng cho danh sách, nhóm mục (Finder, "Tùy chọn nâng cao").
  - **Nút xổ**: trỏ xuống khi đóng, trỏ lên khi mở. Đặt sát nội dung nó mở; **mỗi màn tối đa một nút xổ**.
- Nhãn phải nói rõ thứ được mở ra.
- Hình trên trang: ba thư mục, mũi tên › ở mép trái; mở thì mũi tên xoay xuống, thư mục con thụt vào.

### 2.5 Labels (chữ tĩnh)
- Chữ không sửa được: trong nút, trong dòng danh sách, chữ giới thiệu.
- Dùng 4 bậc màu chữ: chính, phụ (tiêu đề phụ, chữ bổ sung), mờ (mục không dùng được), rất mờ (chữ chìm).
- **Cho chọn và chép chữ hữu ích**: câu báo lỗi, địa điểm, địa chỉ.

### 2.6 Lists and tables (danh sách)
- Chữ thì ưu tiên danh sách; hình nhiều hoặc kích thước lệch nhau thì dùng lưới.
- Cho sắp lại khi hợp lý.
- **Phản hồi khi chọn:** danh sách dẫn vào trang con thì tô dòng đang chọn; danh sách lựa chọn thì tô thoáng qua rồi hiện dấu tích.
- Chữ trong dòng ngắn gọn; dài thì chỉ hiện tiêu đề, bấm vào xem chi tiết.
- Giữ chữ đọc được khi bị cắt: **cắt ở giữa** giúp phân biệt mục khi đầu giống nhau.
- iOS: kiểu nhóm có tiêu đề, chân và khoảng trống giữa nhóm.
- iOS: **nút (i) chỉ để xem thông tin** của dòng. Đi vào trang con thì dùng **mũi tên ›** (chỉ báo mở). Hình trên trang: bên trái dòng "Title" có (i) xanh ở mép phải; bên phải dòng "Title · Detail ›".
- Không đặt thanh chữ cái nhảy nhanh ở mép phải khi dòng đã có điều khiển ở mép phải: hai thứ sát nhau dễ bấm nhầm.

### 2.7 Lockups (chỉ tvOS)
- Thẻ, nút có chú thích, ảnh người (monogram), poster.
- Ý dùng được: **ưu tiên hình người hơn chữ cái đầu**; các phần tử cùng hàng cùng cỡ.

### 2.8 Split views (chia khung)
- Hiện nhiều tầng cạnh nhau: danh sách bên trái, chi tiết bên phải; tô mục đang chọn ở mỗi khung.
- **iPhone dọc: không dùng** (không đủ chỗ). iPad / màn rộng: 2–3 khung, phải tính cả bề rộng hẹp.

### 2.9 Tab views (khung thẻ; trên iPhone dùng segmented control)
- Các thẻ chứa nội dung liên quan; **điều khiển trong một khung chỉ tác động khung đó**.
- Nhãn thẻ là danh từ ngắn (động từ ngắn cũng được).
- Một chạm để đổi; tránh dùng menu xổ để đổi thẻ.
- **Không quá 6 thẻ.**
- iOS: dùng segmented control.

## 3. Nguyên tắc quan trọng cho Done Nha
1. Khối ít và nhỏ, không lồng khối (trùng luật "không khối nổi" 12/11 và 26/11).
2. Bố cục không tự đổi khi người dùng không yêu cầu.
3. Chữ hữu ích phải chép được.
4. Dòng đi vào trang con dùng mũi tên ›, một kiểu thống nhất; nút (i) chỉ để xem thông tin.
5. Xổ ra / thu lại có nhãn rõ, nhớ trạng thái người dùng chọn.
6. Cắt chữ không được làm mất phần phân biệt (số "2" trong "Lan 2").
7. Segmented ≤ 6 mục, nhãn danh từ, điều khiển chỉ tác động khung của nó.
8. Trên điện thoại không chia khung; trên màn rộng mới tính tới.

## 4. Thành phần không áp dụng
Column views, Outline views (macOS), Lockups (tvOS), Split views trên iPhone. Chỉ lấy vài ý phụ ghi ở 2.3, 2.7, 2.8.
