# Nghiên cứu Apple HIG – Icons, áp dụng cho Done Nha

Ngày 17/12/2026. Chỉ nghiên cứu và đề xuất: không sửa code, không đổi giao diện. Bản audit chi tiết từng icon: `icon-design-audit.md` (cùng thư mục).

Ký hiệu dùng trong báo cáo:
- **[Apple]** là ý trang Apple viết (đã diễn đạt lại bằng lời của em, không chép nguyên văn).
- **[Nhận xét]** là cách em hiểu, suy ra từ ý đó.
- **[Done Nha]** là đề xuất riêng cho app.

## 1. Phạm vi và mức độ đã đọc

| Nội dung | Đã đọc? | Ghi chú |
|---|---|---|
| Trang `…/icons?changes=l_9_3` | **Đọc hết trên Chrome của anh** (17/12) | Lần đầu công cụ đọc trang chỉ thấy câu "This page requires JavaScript" nên đọc bản Markdown; lần 2 mở thẳng trong Chrome, đọc chữ và xem từng hình. Chữ khớp bản Markdown, có thêm chú thích dưới hình. |
| Bản Markdown `…/icons.md` | **Đọc hết**, từ đầu tới cuối | Gồm phần mở đầu, Best practices, Standard icons (9 bảng), Platform considerations (macOS · Document icons), Resources, Change log. Bản máy lấy được lưu ngày 15/12/2026. |
| Hình minh họa trong trang | **Đã xem từng hình** (17/12) | Ghi chú những gì thấy ở mục 2.6. |
| Phần "changes=l_9_3" | Đối chiếu qua Change log | Tham số này dùng để tô các thay đổi. Change log ghi: 9/6/2025 thêm bảng SF Symbols cho các hành động phổ biến; 21/6/2023 thêm visionOS. |
| Trang liên quan | **Đã đọc 3 trang** (17/12): SF Symbols, Tab bars, Accessibility (phần Mobility) | Chưa đọc: App icons (không liên quan icon trong app), Inclusion, VoiceOver, Right to left. Ghi chú ở mục 2.7. |
| Video WWDC 2017 (session 823) | Chưa xem | Trang chỉ có link. |

## 2. Tổng hợp nội dung trang, theo đúng thứ tự

### 2.1 Mở đầu
- **[Apple]** Một icon tốt là hình truyền đạt **một ý duy nhất** mà người ta hiểu ngay.
- **[Apple]** Trang phân biệt hai loại:
  - **App icon** được dùng chi tiết phong phú (đổ bóng, chất liệu, ánh sáng) để thể hiện cá tính.
  - **Interface icon (glyph)** dùng hình gọn và chút màu để nói một ý đơn giản.
- **[Apple]** Có thể tự vẽ glyph hoặc dùng SF Symbols (giữ nguyên hay chỉnh). Cả hai chỉ vẽ bằng đen và trong suốt; hệ thống tô màu khác lên phần đen.
- Hình minh họa (theo alt text): bản phác icon phím Command đặt trên lưới chữ nhật và lưới tròn.
- **[Nhận xét]** Với UI/UX, đây là ranh giới quan trọng nhất của trang: icon giao diện là "chữ bằng hình", không phải tranh. Màu của icon do ngữ cảnh quyết định, không vẽ cứng vào hình.

### 2.2 Best practices (11 nguyên tắc)

1. **Hình dễ nhận ra, tối giản.**
   - **[Apple]** Nhiều chi tiết làm icon rối, khó đọc. Nên chọn ẩn dụ quen thuộc, gắn trực tiếp với hành động hay nội dung mà icon đại diện.
2. **Nhất quán giữa mọi icon trong app.**
   - **[Apple]** Dù dùng icon tự vẽ, icon hệ thống hay trộn cả hai, phải giữ cùng kích thước, mức chi tiết, độ dày nét và góc nhìn.
   - **[Apple]** Icon "nhẹ" hình phải chỉnh kích thước cho cân thị giác.
   - Hình minh họa: máy ảnh, trái tim, phong bì, đồng hồ báo thức xếp một hàng. Đồng hồ nhô quá đường trên vì hình nhẹ hơn nên cần cao hơn mới cân. Hình thứ hai cho thấy mọi nét dùng cùng một độ dày.
3. **Độ đậm icon khớp chữ bên cạnh.**
   - **[Apple]** Trừ khi muốn nhấn icon hay chữ, dùng cùng độ đậm cho cả hai để mức nhấn đồng đều.
4. **Thêm khoảng đệm để canh giữa thị giác.**
   - **[Apple]** Icon lệch (ví dụ mũi tên tải xuống nặng ở đáy) canh giữa hình học sẽ trông bị thấp.
   - **[Apple]** Cách xử lý: dời nhẹ icon lên, rồi đóng phần dời thành khoảng đệm ngay trong tệp icon. Khi đó canh giữa hình học tệp là ra canh giữa thị giác.
   - Chỉnh rất nhỏ nhưng ảnh hưởng lớn tới cảm giác chỉn chu. Ba hình minh họa: trước, khung đệm, trước và sau.
5. **Chỉ vẽ bản "đang chọn" khi thật cần.**
   - **[Apple]** Icon trong thành phần chuẩn (thanh công cụ, thanh tab, nút) thì hệ thống tự đổi giao diện khi chọn.
   - Hình minh họa: hai nút thanh công cụ, nút Lọc đang chọn có nền tô màu nhấn, nút Thêm ở trạng thái thường.
6. **Hình bao quát mọi người.** **[Apple]** Ưu tiên hình người trung tính về giới, tránh hình khó hiểu ở văn hóa hay ngôn ngữ khác.
7. **Chỉ đưa chữ vào icon khi bắt buộc.**
   - **[Apple]** Ví dụ icon định dạng chữ. Có chữ thì phải bản địa hóa.
   - **[Apple]** Muốn gợi "một đoạn văn" thì vẽ trừu tượng (các vạch ngang) và có bản lật cho ngôn ngữ viết phải sang trái.
   - Hình minh họa: ký tự chữ A với 8 bản theo hệ chữ, và icon trang văn bản có bản trái và phải.
8. **Icon tự vẽ dùng định dạng vector (PDF, SVG).**
   - **[Apple]** Vector tự co giãn theo màn độ phân giải cao. PNG phải cung cấp nhiều cỡ.
   - **[Apple]** Hoặc tạo SF Symbol riêng và chọn scale khớp chữ bên cạnh.
9. **Có nhãn thay thế cho icon tự vẽ.** **[Apple]** Nhãn này không hiện trên màn nhưng VoiceOver đọc lên, giúp người khiếm thị.
10. **Không vẽ lại thiết bị phần cứng của Apple.** **[Apple]** Hình thiết bị thay đổi nhanh nên icon dễ lỗi thời. Cần thì dùng tài nguyên chính thức.
11. *(Phần mở đầu của Best practices không tách mục riêng; 10 mục trên là toàn bộ các câu in đậm.)*

### 2.3 Standard icons (thêm 9/6/2025)
**[Apple]** Bảng SF Symbols gợi ý cho các hành động phổ biến trong menu, thanh công cụ, nút. Em tóm theo nhóm, chỉ ghi các cặp hành động → tên symbol cần cho việc đối chiếu:

| Nhóm | Hành động → symbol |
|---|---|
| Chỉnh sửa | Done/Save → `checkmark`; Cancel/Close → `xmark`; Delete → `trash`; Undo → `arrow.uturn.backward`; Redo → `arrow.uturn.forward`; Compose → `square.and.pencil`; Rename → `pencil`; Add → `plus`; More → `ellipsis`; Copy, Paste, Cut, Duplicate, Attach, Move to |
| Chọn | Select → `checkmark.circle`; Deselect/Close → `xmark`; Delete → `trash` |
| Định dạng chữ | Superscript, Subscript, Bold, Italic, Underline, canh lề |
| Tìm | Search → `magnifyingglass`; Find; Filter → `line.3.horizontal.decrease` |
| Chia sẻ, xuất | Share/Export → `square.and.arrow.up`; Print |
| Người dùng | Account/User/Profile → `person.crop.circle` |
| Đánh giá | Like, Dislike (ngón cái) |
| Thứ tự lớp | Bring to front… |
| Khác | Alarm, Archive → `archivebox`; Calendar → `calendar` |

**[Nhận xét]** Giá trị của bảng không nằm ở tên SF Symbol (Done Nha là PWA, không dùng được SF Symbols). Giá trị là quy ước **một hành động ↔ một hình** mà người dùng iPhone đã quen. Hai điểm đáng chú ý:
- Undo là mũi tên chữ U quay lại, không phải mũi tên tròn.
- Share là hộp có mũi tên lên.

### 2.4 Platform considerations
- **[Apple]** iOS, iPadOS, tvOS, visionOS, watchOS không có lưu ý thêm.
- **[Apple]** Riêng macOS có mục **Document icons**, gồm các ý sau:
  - Icon tài liệu là tờ giấy gấp góc trên phải. Không tự làm thì hệ thống ghép app icon với đuôi tệp.
  - Có thể làm bộ icon cho nhiều loại tệp (ví dụ Xcode).
  - Ba lớp: nền, hình giữa, chữ. Hệ thống tự xếp lớp, cắt khuôn, ghép.
  - Hình đơn giản, ít màu, vì nhỏ nhất chỉ 16×16px.
  - Có thể chỉ dùng một hình nền giàu tính biểu cảm (Xcode, TextEdit).
  - Giảm chi tiết ở cỡ nhỏ. Ví dụ icon trái tim có lưới: cỡ vừa thì bớt vạch lưới và làm dày vạch, cỡ 16px thì bỏ hẳn lưới.
  - Không đặt nội dung quan trọng ở góc trên phải vì sẽ bị góc gấp đè.
  - Các cỡ nền: 512, 256, 128, 32, 16 (kèm @2x). Hình giữa bằng một nửa canvas.
  - Chừa lề khoảng 10% canvas, hình chiếm khoảng 80%.
  - Chữ ngắn thay đuôi tệp lạ (ví dụ "scene" thay "scn"); hệ thống viết hoa toàn bộ.
- **[Nhận xét]** Phần macOS không dùng trực tiếp cho Done Nha. Nhưng ba ý dùng được cho bất kỳ hình nhỏ nào: **giảm chi tiết theo cỡ**, **lề khoảng 10% trong khung**, **hình nằm khoảng 80% khung**.

### 2.5 Resources, Change log
- Liên quan: App icons, SF Symbols. Video WWDC17-823.
- Change log: 9/6/2025 (bảng Standard icons), 21/6/2023 (visionOS).

### 2.6 Những gì thấy trên hình (xem trên Chrome, 17/12)
- **Hình đồng đều (Best practices):** 4 icon đặc (máy ảnh, tim, phong bì, đồng hồ báo thức) đặt trên dải hồng có vạch đỏ ở giữa. Đồng hồ báo thức ló ra ngoài dải, cố ý cho nặng mắt bằng các icon kia. Hình thứ 2 tô xanh các nét bên trong: mọi icon **cùng một độ dày nét**. Đây chính là chỗ Done Nha lệch (Phosphor nét 1,5 trên khung 24 cạnh icon nét Figma 1,2px).
- **Canh giữa bằng mắt:** icon tải xuống trong đĩa đen, có hai thanh hồng chỉ phần đệm. Bản "trước" canh đúng toán học nhưng trông lệch; bản "sau" dời nhẹ cho cân. Áp cho icon menu hình không đối xứng (B6/C4 trong audit).
- **Thanh công cụ:** icon đang chọn nằm trên **viên bo tròn màu nhấn**, hình icon giữ nguyên nét. Done Nha đổi cả hình (Fill) lẫn nền viên vàng: hai tín hiệu cùng lúc. Không sai, và trang Tab bars của Apple (mục 2.7) nói thanh tab nên dùng bản đặc.
- **Bảng Standard icons:** toàn bộ là bản **viền, nét Regular, mảnh** (kéo, tài liệu, tích, x, thùng rác, mũi tên chữ U, bút trên ô vuông, cộng, ba chấm, kính lúp, bộ lọc, chia sẻ, máy in, người, ngón cái, lịch, hộp lưu trữ…). Khớp với lựa chọn Phosphor Regular làm mặc định của Done Nha.
- **Hoàn tác / Làm lại:** Apple dùng `arrow.uturn.backward` / `arrow.uturn.forward` (mũi tên chữ U). Củng cố đề xuất A1: "Bước trước / Bước sau" ở Tổng kết chuyến dùng mũi tên chữ U, không dùng vòng xoay.
- **Bản địa hóa:** bảng chữ nhiều hệ chữ (Latin, Ả Rập, Bengal, Gujarat, Do Thái, Hindi, Nhật, Kannada) và icon trang chữ có bản trái-phải / phải-trái. Done Nha chỉ tiếng Việt nên chưa cần, ghi để biết.
- **Document icons (macOS):** hình tờ giấy gấp góc, nền, hình giữa, chữ; bản 16px bỏ bớt chi tiết (bỏ lưới, chỉ giữ nét chính). Ý dùng được: **icon nhỏ thì bỏ chi tiết**, giống sticker Done Nha khi hiện 36–44px.

### 2.7 Trang liên quan đã đọc (17/12)
- **SF Symbols:** bản **viền** là phổ biến nhất, hợp thanh công cụ, danh sách, chỗ đặt cạnh chữ; bản **đặc** nhấn mạnh hơn, hợp **thanh tab iOS**, thao tác vuốt, và chỗ dùng màu nhấn báo đang chọn. Biến thể **gạch chéo** để báo một thứ không dùng được; biến thể **có khung tròn/vuông** giúp dễ đọc ở cỡ nhỏ. Icon tự vẽ phải giống bộ hệ thống về mức chi tiết, độ đậm, canh hàng, góc nhìn; phải có nhãn cho trình đọc màn hình. Chuyển động icon: dùng có chừng, mỗi chuyển động phải có mục đích.
- **Tab bars:** thanh tab để **đi giữa các mục**, không đặt thao tác; **luôn có nhãn chữ** dưới icon, một chữ nếu được; **ưu tiên icon đặc** cho đồng bộ nền tảng; **không ẩn hay vô hiệu nút tab** kể cả khi mục trống (giải thích vì sao trống); huy hiệu đỏ chỉ cho tin quan trọng, kẻo mất ý nghĩa; tránh màu nhãn tab giống nền nội dung.
- **Accessibility › Mobility:** cỡ điều khiển **mặc định 44×44pt, tối thiểu 28×28pt** trên iOS/iPadOS; khoảng cách giữa các nút quan trọng ngang cỡ nút, nút có viền nên chừa khoảng 12pt xung quanh. Cho phép phóng chữ và icon (tốt nhất tới 200%).

## 3. Nguyên tắc quan trọng cho Done Nha

| Nguyên tắc Apple | Ý nghĩa thiết kế | Áp dụng vào Done Nha |
|---|---|---|
| Một icon, một ý, ẩn dụ quen | Người dùng đoán đúng hành động trước khi bấm | Cao. Hiện có vài chỗ **một hình mang hai nghĩa** (mũi tên tròn vừa là "đang đồng bộ" vừa là "bước trước"). |
| Nhất quán: cỡ, chi tiết, độ dày nét, góc nhìn | Cả app như một bộ, không chắp vá | Cao. App đang có **ba họ hình** (Phosphor, icon nét Figma, icon vẽ riêng) và **10 cỡ icon** khác nhau. |
| Độ đậm icon khớp chữ cạnh bên | Icon không "nặng" hơn hay "nhạt" hơn nhãn | Trung bình. Phosphor Regular cạnh chữ 600 khá ổn. Dấu Bold 12–14px cạnh chữ thường hơi nặng. |
| Canh giữa thị giác bằng khoảng đệm | Nút nhìn ngay ngắn | Trung bình. Các icon lệch (máy bay giấy Báo nợ, tải xuống, hóa đơn %) nên đo lại trong ô tròn. |
| Chỉ làm bản "đang chọn" khi cần | Trạng thái chọn do thành phần lo, không vẽ hai bộ | Đang làm đúng: Fill chỉ ở thanh menu, nơi khác thành phần tự đổi (viên trượt, nền). |
| Hình bao quát | Người dùng nào cũng hiểu | Đúng: `users`, `user` là hình người trung tính. Sticker loại khoản gắn với Việt Nam (tô mì, xe khách) là đúng ngữ cảnh. |
| Chữ trong icon chỉ khi bắt buộc | Icon không phụ thuộc ngôn ngữ | Đúng: dấu % trong icon Chia bill là ký hiệu, không phải chữ. |
| Vector | Sắc nét mọi màn | Đúng: mọi icon là SVG nội tuyến, tô bằng `currentColor`. |
| Nhãn thay thế | Trình đọc màn hình hiểu | Đúng phần lớn: 16/16 nút chỉ có icon đều có `aria-label`; icon trang trí có `aria-hidden`. |
| Giảm chi tiết ở cỡ nhỏ (từ phần macOS) | Hình nhỏ vẫn đọc ra | Cần xem: mặt cảm xúc, sticker ở 22–28px; hình `hand-coins` 22px khá nhiều chi tiết. |

## 4. Đánh giá Done Nha

### 4.1 Đang làm tốt
- **[Nhận xét]** Có quy tắc icon từ 24/10 (Regular mặc định, Bold cho dấu nhỏ, Fill khi đang chọn ở thanh menu). Luật này nằm cả trong Design System lẫn `.claude/rules/ui.md`.
- **[Nhận xét]** Icon và sticker tách vai rõ: icon cho thao tác, sticker cho nội dung (loại khoản, minh họa). Đúng tinh thần "interface icon khác app icon" của Apple: sticker được giàu chi tiết, icon thì gọn.
- **[Nhận xét]** Màu icon theo `currentColor`, nên một icon đổi màu theo trạng thái mà không cần vẽ lại.
- **[Nhận xét]** Nút chỉ có icon đều có nhãn đọc màn hình; icon trang trí ẩn khỏi trình đọc.
- **[Nhận xét]** Trạng thái "chờ" có chữ đi kèm ("Chờ gửi", "tạm tính"), không để màu hay icon tự nói. Khớp luật màu tiền "luôn kèm chữ".

### 4.2 Chưa phù hợp (chi tiết và bằng chứng ở `icon-design-audit.md`)
1. **Một hình hai nghĩa:**
   - `arrow-counter-clockwise` vừa là "khoản chờ gửi, đang có mạng" ở Tôi, vừa là "Bước trước" ở Tổng kết chuyến.
   - Dấu `warning` vừa báo nguy hiểm thật, vừa nằm trên thông báo trung tính ("Chưa có Sổ riêng.", "Đang mở Sổ nợ…").
2. **Cùng một ý mà khác hình:**
   - Lời nhắc "chưa lưu bằng Google" dùng tam giác cảnh báo ở Sổ nợ nhưng dùng chữ i trong vòng tròn ở màn nhóm.
   - "Chờ" dùng đồng hồ cát nét Figma ở 4 chỗ và đồng hồ cát Phosphor ở chỗ khác.
3. **Ba họ hình cạnh nhau:** Phosphor (nét 1,5 trên khung 24), icon nét Figma (1,2–1,25px trên màn), hai icon vẽ riêng ở thanh menu. Thẻ Số dư đặt icon nét Figma ngay trên dòng có mũi tên xổ Phosphor Bold.
4. **Cỡ icon quá nhiều bậc:** 11, 12, 14, 16, 18, 20, 22, 24, 26, 28px. Riêng dấu đóng `x` có 5 cỡ (12–22), dấu tích có 6 cỡ (12–28).
5. **Ô bấm dưới 44px:** nút đổi Xấp hình | Lịch tháng 44×36px, nút đóng bảng 40×40px. *(Đã đối chiếu trang Accessibility của Apple 17/12: mặc định 44×44pt, tối thiểu 28×28pt. Hai nút này qua mức tối thiểu nhưng dưới mức mặc định; Done Nha tự đặt luật ≥ 44px nên vẫn sửa.)*

### 4.3 Cơ hội cải thiện
- Viết **bảng nghĩa icon** (một hành động ↔ một hình), dựa trên bảng Standard icons của Apple nhưng dùng Phosphor.
- Rút cỡ icon về **4 bậc** và độ đậm theo bậc.
- Quy ước icon cho **4 loại thông báo** (thông tin, cảnh báo, lỗi, mất mạng) thay cho mặc định tam giác.
- Gom icon nét Figma vào cùng hệ đo với Phosphor (cùng nét trên màn) và chỉ dùng ở thẻ Số dư như đã chốt.

### 4.4 Không nên áp dụng máy móc
- **SF Symbols, weights/scales của hệ thống:** PWA không có, giữ Phosphor (anh chốt 24/10).
- **"Hệ thống tự lo trạng thái chọn":** trên web không có thành phần hệ thống làm việc đó, nên Done Nha tự làm qua viên trượt / `data-on`. Đúng tinh thần, nhưng là việc của mình.
- **Undo là mũi tên chữ U:** thanh Hoàn tác của Done Nha là chữ + vạch đếm lùi (quy ước bản 3). Không cần thêm icon. Chỉ nên chọn mũi tên chữ U cho "Bước trước" của Tổng kết.
- **Document icons macOS:** không liên quan.
- **Không làm app trông giống iOS:** sticker vẽ tay, thẻ polaroid, giọng Nam bộ là nhận diện riêng, không đụng tới.

## 5. Đề xuất (tóm tắt; bảng đầy đủ ở `icon-design-audit.md` mục 7)

Mỗi đề xuất ghi hiện trạng, nguyên tắc Apple liên quan, lợi ích và mức ưu tiên.

- **P1-1. Một hình một nghĩa cho "đồng bộ" và "bước trước".**
  - Hiện trạng: Tôi › dòng đồng bộ dùng `arrow-counter-clockwise` khi còn khoản chờ gửi mà có mạng; Tổng kết dùng cùng hình cho "Bước trước".
  - Nguyên tắc: một ý, ẩn dụ quen; bảng Standard (Undo = mũi tên chữ U).
  - Đề xuất: dòng đồng bộ dùng `cloud-arrow-up` (đang gửi lên); Bước trước / Bước sau dùng `arrow-u-up-left` / `arrow-u-up-right`.
  - Lợi ích: không ai hiểu "chờ gửi" thành "đã quay lại".
- **P1-2. Thông báo trung tính không dùng tam giác cảnh báo.**
  - Hiện trạng: `Notice` mặc định `warning`, có 20 chỗ dùng mặc định, gồm cả lúc đang tải ("Đang mở Sổ nợ…" hiện khung đỏ có tam giác).
  - Nguyên tắc: icon nói đúng ý.
  - Đề xuất: bốn loại `info` / `warning` / `danger` / `offline`. Đang tải thì không dùng Notice đỏ.
  - Lợi ích: cảnh báo thật không bị "nhờn".
- **P1-3. Cùng một rủi ro thì cùng một icon.** Lời nhắc "chưa lưu bằng Google" dùng một hình ở mọi nơi (đề xuất `warning`, vì có nguy cơ mất dữ liệu).
- **P2-1. Thang cỡ 4 bậc:** 14 (dấu trong chữ), 18 (dòng, nút nhỏ), 20 (nút, tiêu đề), 24 (thanh menu). Giữ 26–28 cho ô minh họa lớn như ngoại lệ có tên.
- **P2-2. Một bộ đồng hồ cát, một bộ dấu tích:** "chờ người khác" dùng một hình; dấu tích chọn / xong dùng một cỡ theo bậc.
- **P2-3. Ô bấm ≥ 44px** cho nút đổi kiểu xem và nút đóng bảng (giữ hình, nới vùng bấm bằng `::after` như nút Mã QR).
- **P2-4. Canh giữa thị giác** máy bay giấy, hóa đơn %, tải xuống trong ô tròn.
- **P3-1.** Giảm chi tiết `hand-coins` ở 22px, hoặc đổi sang `coins`.
- **P3-2.** Ghi bảng nghĩa icon vào Design System (mục Biểu tượng).

## 6. Thứ tự đề xuất
1. P1-1, P1-2, P1-3 (nghĩa và trạng thái), làm trước chuyến nếu anh duyệt, vì đụng ít code.
2. P2-1 → P2-4 (nhất quán), làm sau 12/1/2027 cùng đợt rà A–E.
3. P3 khi có thời gian.

## 7. Cần anh xem và duyệt
1. Duyệt hướng P1-1..P1-3 (đổi 2 icon, quy ước 4 loại thông báo).
2. Đồng ý thang cỡ 4 bậc (P2-1) hay giữ như hiện nay?
3. Ô bấm nút Xấp hình | Lịch tháng (44×36, anh chốt 24/10): nới vùng bấm vô hình lên 44px, hình giữ nguyên?
4. Icon nét Figma ở thẻ Số dư: giữ riêng cho thẻ đó (như chốt 15/12) hay dần chuyển các chỗ "chờ" khác sang cùng họ?
