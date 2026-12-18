# Nghiên cứu Apple HIG – Foundations, Patterns, Components

Ngày 18/12/2026. Người làm: Claude (Opus). Đi kèm: `hig-tong-audit.md` (đối chiếu Done Nha).
Hai phần đã làm riêng trước đó: Icons (`apple-hig-icons-research.md`), Layout and organization (`apple-hig-layout-research.md`).

## 1. Đã đọc những gì

- Lấy **bản Markdown chính thức của cả 107 trang** (18 Foundations, 25 Patterns, 64 Components trong 8 nhóm). Đọc ngay trong Chrome của anh, cùng tên miền Apple. Tổng ~1,07 triệu ký tự, lưu đủ trong máy làm việc.
- **Tất cả 107 trang:** em đọc hết các tiêu đề mục và mọi câu nguyên tắc in đậm (cấu trúc Apple là một câu in đậm + đoạn giải thích).
- **Đọc toàn văn 43 trang liên quan tới app điện thoại web:**
  - Foundations: Accessibility, Color, Dark Mode, Layout, Typography, Writing, Motion, Privacy, Inclusion, Branding, Materials.
  - Patterns: Feedback, Loading, Launching, Modality, Onboarding, Managing accounts, Offering help, Playing haptics, Settings, Undo and redo, Searching, Entering data, Charting data, Managing notifications, Collaboration and sharing.
  - Components: Buttons, Alerts, Action sheets, Sheets, Scroll views, Popovers, Toggles, Segmented controls, Text fields, Virtual keyboards, Pickers, Steppers, Progress indicators, Context menus, Menus, Activity views (bảng chia sẻ), Toolbars (phần đầu).
- **Search fields, Notifications, Tab bars (đã đọc riêng đợt Icons), Charts, Text views:** đọc theo câu in đậm. Bảng ở mục 4 ghi đúng mức đó.
- **Chỉ đọc câu in đậm** ở các trang chỉ có trên Mac / TV / Apple Watch / Vision Pro, hoặc ngoài phạm vi app (danh sách ở mục 5).
- **Chưa xem hình** ở đợt này (bản Markdown chỉ có mô tả chữ). Bảng cỡ chữ Dynamic Type đã đọc phần iOS.

## 2. Foundations – điều cốt lõi

| Trang | Ý chính dùng được cho Done Nha |
|---|---|
| Accessibility | Cho phóng chữ ít nhất **200%**. Tương phản theo WCAG AA. Không truyền tin chỉ bằng màu. Vùng bấm 44×44pt (tối thiểu 28). Khoảng cách quanh nút có viền ~12pt, không viền ~24pt. Cử chỉ phức tạp phải có cách bấm thay thế. **Hạn chế thứ tự biến mất theo giờ**, ưu tiên đóng bằng thao tác rõ ràng. Tôn trọng Giảm chuyển động. Việc khó hoàn tác thì hỏi lại. |
| Color | Một màu một nghĩa. Màu phải ổn ở sáng, tối, tương phản cao. Không chỉ dựa vào màu. Màu nhấn dùng tiết chế, chủ yếu cho nút chính và chỉ báo trạng thái. |
| Dark Mode | Người dùng chọn tối cho cả máy và mong mọi app theo. **Không làm công tắc sáng/tối riêng trong app.** Tương phản tối thiểu 4,5:1, chữ nhỏ nên 7:1. Làm dịu nền trắng của hình trong chế độ tối. |
| Layout | Quan trọng để trên và bên trái. Canh hàng, thụt đầu dòng để thể hiện cấp. Gom nhóm bằng khoảng trống / khung / đường kẻ. Mở dần (progressive disclosure). Phân biệt điều khiển với nội dung. Chuẩn bị cho chữ to (xếp dọc lại, dòng cao lên). Tôn trọng vùng an toàn. |
| Typography | Cỡ chữ mặc định iOS: thân 17pt, tối thiểu 11pt. Tránh nét mảnh. **Ít kiểu chữ.** Chữ to lên thì ưu tiên nội dung chính, giữ thứ bậc, hạn chế cắt chữ. Dùng phông riêng cho tiêu đề, phông hệ thống cho chữ thân là cách hay. |
| Writing | Giọng nhất quán, tông theo tình huống. Nút dùng động từ, rõ hơn khéo. Ít dùng "của bạn". **Tránh "chúng tôi"** ("Không tải được nội dung" rõ hơn "Chúng tôi gặp sự cố…"). Màn trống phải có bước tiếp. Lỗi đặt sát chỗ sai, không đổ lỗi, nói cách sửa, không "ối!". Nhãn cài đặt đơn giản; muốn chỉ tới cài đặt thì đưa nút / link thẳng. |
| Motion | Có mục đích, ngắn, chính xác. Không bắt chờ hoạt cảnh. Tránh hoạt cảnh cho thao tác lặp nhiều. Chuyển động phải đi theo cử chỉ (kéo xuống mở thì kéo lên đóng). Chuyển động là tùy chọn. |
| Privacy | Chỉ xin quyền khi cần, đúng lúc dùng tính năng. Câu xin quyền ngắn, cụ thể. Màn trước hộp hỏi quyền chỉ một nút "Tiếp tục". Không tự chế cách đăng nhập; tránh chỉ dùng mật khẩu. |
| Inclusion | Gọi người dùng là "bạn". Tránh từ chuyên môn chưa giải thích, **tiếng lóng khó dịch, đùa giỡn quá đà**. Không mặc định giới tính. |
| Branding | Giọng thương hiệu trong chữ. Màu nhấn tiết chế. Phông riêng được, nhưng phải đọc rõ. Thương hiệu nhường chỗ cho nội dung; không rải logo khắp app. |
| Materials | Lớp kính (Liquid Glass) chỉ cho thanh điều khiển nổi, **không dùng trong lớp nội dung**, dùng tiết chế. |
| Images | Cung cấp hình đủ độ phân giải, có hồ sơ màu, thử trên máy thật. |
| App icons | Nội dung chính ở giữa (tránh bị cắt góc). Không chữ nếu không cần. Có bản tối / bản nhuộm màu. |

## 3. Patterns – điều cốt lõi

| Trang | Ý chính |
|---|---|
| Feedback | Phản hồi nhiều kênh (màu, chữ, âm, rung). **Đưa trạng thái vào giao diện gần chỗ nó nói.** Hộp cảnh báo chỉ cho tin quan trọng. Cảnh báo mất dữ liệu bất ngờ, không hoàn tác được; không cảnh báo khi mất dữ liệu là điều người dùng muốn. Xác nhận việc quan trọng đã xong. Nói rõ vì sao không làm được. |
| Loading | Hiện gì đó ngay (khung chờ). Cho làm việc khác trong lúc tải. Tải lâu thì nói đang làm gì, bao lâu. |
| Launching | Mở ngay. Màn khởi động giống màn đầu, không chữ, không quảng cáo. **Mở lại đúng chỗ người dùng rời đi.** |
| Modality | Chỉ dùng khi có lợi rõ. Ngắn, đơn giản, không thành "app trong app". Luôn có cách đóng rõ. **Hỏi trước khi đóng nếu mất nội dung người dùng đã gõ.** Đóng cái cũ rồi mới mở cái mới. |
| Onboarding | Dạy bằng làm thử; gợi ý theo ngữ cảnh tốt hơn một loạt màn hướng dẫn. Hoãn cài đặt không cần. Xin quyền khi cần. |
| Managing accounts | Giải thích lợi ích tài khoản. **Hoãn đăng nhập càng lâu càng tốt.** Nói rõ cách đăng nhập. Có xóa tài khoản trong app, dễ tìm, nói khi nào xong; có thể cho hẹn xóa. |
| Offering help | Giúp đúng việc đang làm. Không giải thích thành phần chuẩn. Mẹo (tip) ngắn 1–2 câu, chỉ cho tính năng ≤ 3 bước, không hiện cho người đã biết, có nhịp (vd mỗi ngày một lần). |
| Playing haptics | Dùng rung theo đúng nghĩa (thành công / cảnh báo / lỗi / va chạm / chọn). Nhất quán. Đi kèm phản hồi khác. Đừng lạm dụng. Rung ngắn cho sự kiện rời rạc. **Cho tắt rung.** |
| Settings | Mặc định tốt cho số đông. Ít cài đặt. Không hỏi cái hệ thống đã biết. **Không làm lại cài đặt của hệ thống trong app.** Tùy chọn theo việc thì để ngay tại màn đó. |
| Undo and redo | Cho đoán được sẽ hoàn tác gì. **Hiện kết quả hoàn tác** (cuộn tới chỗ được khôi phục). Hoàn tác nhiều lần. Mô tả ngắn thao tác ("Hoàn tác xóa…"). |
| Searching | Tìm ở một chỗ rõ ràng. Nói phạm vi đang tìm. Gợi ý. Cân nhắc riêng tư khi hiện lịch sử tìm. |
| Entering data | Lấy từ hệ thống nếu được. Nói rõ cần gì, có ví dụ. Ưu tiên chọn hơn gõ. Cho dán. **Kiểm tra ngay khi nhập.** Nút Tiếp chỉ bật khi đủ dữ liệu. |
| Charting data | Biểu đồ khi cần làm nổi bật điều gì. Đơn giản, chi tiết mở khi muốn. Kiểu quen thuộc. Có câu tóm tắt. Mọi biểu đồ phải dùng được bằng trình đọc màn hình. |
| Managing notifications | Mức khẩn đúng thật. Không gửi quảng cáo khi chưa xin. Có chỗ chỉnh thông báo trong app. |
| Collaboration and sharing | Nút chia sẻ dễ thấy; câu quyền chia sẻ ngắn ("Chỉ người được mời mới sửa được"). |

## 4. Components – điều cốt lõi (phần áp dụng được)

| Nhóm | Ý chính |
|---|---|
| Buttons | Vùng bấm ≥ 44pt. **Luôn có trạng thái nhấn.** Mỗi màn 1–2 nút nổi bật. Phân biệt lựa chọn bằng kiểu, không bằng cỡ. Nhãn nói rõ việc, bắt đầu bằng động từ. **Không cho nút xóa làm nút chính.** Việc chưa xong ngay thì hiện vòng quay trong nút, có thể đổi chữ ("Đang thanh toán…"). |
| Alerts | Dùng hiếm. Không dùng chỉ để báo tin. **Không hỏi lại cho thao tác thường gặp, hoàn tác được**, kể cả xóa. Không hiện khi mở app (mất mạng thì hiện dữ liệu lưu + nhãn nhỏ). Tiêu đề nói rõ chuyện gì. Nút 1–2 chữ, động từ, tránh "OK"; có "Hủy" khi có việc xóa. |
| Action sheets | Lựa chọn liên quan thao tác người dùng vừa làm. Tiêu đề 1 dòng. Nút xóa nổi bật. Không để cuộn. |
| Sheets | Một bảng một lúc. Việc dài / phức tạp thì dùng màn đầy. iPhone: có nấc nửa màn, **có thanh kéo (grabber)**, **vuốt xuống để đóng**; đang có thay đổi chưa lưu mà vuốt đóng thì hỏi. Nút Xong luôn đi với Hủy hoặc Quay lại. |
| Popovers | Không dùng trên màn hẹp; iPhone dùng sheet. |
| Scroll views | Cho thấy còn nội dung (ló mép). Không lồng cuộn cùng chiều. Tự cuộn tới chỗ cần (vd kết quả, ô đang gõ). |
| Toggles | Công tắc chỉ dùng **trong dòng danh sách**; ngoài danh sách dùng nút bật/tắt. Trạng thái khác biệt rõ, không chỉ bằng màu. |
| Segmented controls | Lựa chọn liên quan chặt. iPhone tối đa ~5 đoạn. Đoạn bằng nhau. Chữ hoặc hình, không trộn. Nhãn danh từ. Chuyển giữa các phần khác hẳn nhau thì dùng thanh tab. |
| Text fields | Có chữ gợi ý, có nhãn riêng nhắc mục đích. Ô cỡ hợp lượng chữ. Kiểm tra đúng lúc. Định dạng số. **Bàn phím đúng loại.** Nút xóa nhanh ở cuối ô. |
| Virtual keyboards | Chọn bàn phím theo nội dung; đổi nhãn phím Enter cho rõ (Tìm, Xong). Giữ phần quan trọng không bị bàn phím che. |
| Pickers / Steppers | Danh sách vừa–dài thì dùng picker; ngắn thì nút xổ. Bước tăng giảm đi kèm ô gõ khi số thay đổi nhiều. |
| Progress indicators | Có thanh tiến độ xác định thì dùng. Luôn chuyển động. Tránh chữ chung chung "Đang tải". Chỗ hiển thị nhất quán. Cho hủy nếu được. Tự làm mới định kỳ, kéo xuống làm mới là phụ. |
| Context menus (nhấn giữ) | Ít mục, liên quan. **Mọi mục trong menu nhấn giữ phải có đường khác trong giao diện chính.** Dùng nhất quán khắp app. Ẩn mục không dùng được. Mục xóa đặt cuối, màu đỏ. |
| Menus | Nhãn động từ ngắn. Mục cần thêm thông tin thì có "…". Icon dùng tiết chế, cả nhóm có hoặc không. Quan trọng lên trên. |
| Activity views | Dùng bảng chia sẻ của hệ thống, không tự làm bản sao các việc có sẵn (In, Chép). |
| Toolbars | Ít nút. Tiêu đề ngắn (< 15 ký tự), không đặt tên app làm tiêu đề. Dùng nút Quay lại / Đóng chuẩn, không chữ "Quay lại". |
| Search fields | Chữ gợi ý nói tìm được gì. Tìm ngay khi gõ. Gợi ý. Lọc kết quả. |
| Notifications (thông báo đẩy) | Ngắn, có ích. Không gửi trùng. **Huy hiệu số chỉ để đếm thông báo chưa đọc**, luôn cập nhật, không phải cách duy nhất báo tin quan trọng. |
| Tab bars | (đã đọc ở đợt Icons) Có nhãn, icon đặc, không ẩn tab, huy hiệu cho tin quan trọng. |

## 5. Không áp dụng (chỉ đọc câu in đậm)
- Chỉ Mac / TV / Watch / Vision Pro: Immersive experiences, Spatial layout, Column/Outline views, Lockups, Dock menus, The menu bar, Ornaments, Path controls, Token fields, Panels, Windows, Color wells, Combo boxes, Digit entry, Image wells, Activity rings, Gauges, Complications, Top Shelf, Watch faces, Live-viewing apps, Workouts.
- Tính năng hệ thống app web không có: App Shortcuts, Controls, Live Activities, Snippets, Widgets (riêng widget đã có skill khác), Home Screen quick actions (PWA có `shortcuts` trong manifest, xem audit), Status bars.
- Ngoài phạm vi hiện tại: Playing audio / video, Printing, File management, Drag and drop (chỉ có kéo sắp chip), Going full screen, Multitasking, Right to left, Ratings and reviews.
