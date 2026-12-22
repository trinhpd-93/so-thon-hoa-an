# Sổ thôn Hòa An – bản dùng thử

Bản dùng thử app quản lý thôn: hộ dân, nhân khẩu, vị trí nhà và bản đồ thôn, thu tiền theo đợt có mã QR và biên nhận, sổ quỹ, họp & lịch, hội đoàn, báo cáo, xuất Excel.

- **Mở dùng thử:** https://trinhpd-93.github.io/so-thon-hoa-an/
- **Phiên bản:** 0.9.2.
- **Dữ liệu:** chỉ có dữ liệu giả (400 hộ, 2.000 nhân khẩu). Mọi thay đổi chỉ lưu trong trình duyệt của người đang thử, không gửi đi đâu. Không nhập thông tin thật của người dân vào bản này, không chụp nhà hay mặt người thật.

## Cách thử

1. Mở link là vào thẳng Trang chủ với dữ liệu mẫu, không cần đăng nhập hay đặt PIN.
2. Thử các mục: Hộ dân → chọn một hộ → ghim vị trí, thu tiền; Thêm → Bản đồ; Thu tiền → nút QR, Nhắc đóng; Sổ quỹ → Chi từ quỹ; Họp & lịch; Báo cáo → Xuất Excel.
3. Kéo xuống cuối Trang chủ để đổi vai trò (Trưởng thôn, Phó thôn, Thủ quỹ) và xem mỗi vai trò thấy gì.
4. Muốn làm lại từ đầu: bấm **Đặt lại dữ liệu mẫu** ở cuối Trang chủ.

## Có gì mới ở 0.9.2

Bản sửa lỗi sau một đợt kiểm thử tất cả chức năng, không thêm chức năng mới.

- **Ô số tiền** gõ kiểu thường viết: *50.000* hay *50000* đều là năm mươi nghìn (trước đây *100.000* bị hiểu thành 100 đ). Tạo đợt thu thì app hỏi lại số hộ và tổng tiền.
- **Nút + Tạo hội** bấm được. Tìm nhân khẩu theo tên, không còn ra cả thôn khi gõ "Hòa". Tìm hộ theo số điện thoại viết kiểu nào cũng được.
- **Sổ quỹ:** phiếu đã đảo có nhãn *Đã đảo*; nút *Khóa quý* chỉ hiện ở quý đã hết; thẻ quý tính đúng thu chi.
- **Biên nhận** chỉ hiện khi sổ đã nhận khoản thu; lúc mất mạng thì ghi rõ là chưa vào sổ. Ảnh biên nhận không còn chữ đè lên số tiền.
- **Đồng bộ:** gửi lại khi mất phản hồi không ghi hai lần; "Giữ bản của tôi" không xóa phần người khác sửa ở ô khác; lỗi từ máy chủ không còn hiện thành "Mất mạng".
- **Vị trí:** tọa độ ngoài Việt Nam bị chặn, bản đồ không còn bị một chấm ở xa làm co cả thôn.

## Có gì mới ở 0.9.1

- **Giao diện mới:** đầu trang có tranh làng quê và logo thôn; ô **Tổng quan** ghi số hộ, số nhân khẩu và giờ cập nhật; các ô chức năng màu nhạt.
- **Tình trạng sinh sống** dạng thanh kèm phần trăm. Bấm vào một dòng để mở danh sách nhân khẩu đúng tình trạng đó.
- **Trang hộ** gọn hơn: nhãn tổ và diện có màu, mỗi thành viên có vòng tròn chữ cái đầu tên (hoặc ảnh chân dung), ô **Còn phải đóng** màu cam nhạt.
- App Android có biểu tượng riêng trên màn hình điện thoại.

## Có gì mới ở 0.9.0

- **Vị trí nhà:** mở một hộ → Ghim vị trí nhà → Lấy vị trí tại chỗ (trình duyệt hỏi quyền vị trí) hoặc dán tọa độ chép từ Google Maps. Hộ đã ghim có nút **Chỉ đường** mở Google Maps.
- **Bản đồ thôn** (Thêm → Bản đồ): mỗi hộ đã ghim là một chấm, màu theo tổ hoặc theo tiền đã đóng. Kéo, phóng to, chạm vào chấm để xem hộ. Sơ đồ không tải nền bản đồ nên mở được khi mất mạng.
- **Ảnh nhà, ảnh chân dung, ảnh chứng từ chi, ảnh công việc:** chụp hoặc chọn ảnh có sẵn. Bản thật lưu ảnh vào Google Drive của trưởng thôn; bản thử chỉ giữ trong trình duyệt.
- **Mã VietQR:** mỗi khoản thu có nút **QR**. Bản thử dùng tài khoản mẫu toàn số 0, quét mã không chuyển được tiền.
- **Biên nhận:** ghi thu xong hiện biên nhận có số tiền bằng chữ, gửi qua Zalo, tin nhắn hoặc dạng ảnh.
- **Nhắc đóng tiền** (Thu tiền → Nhắc đóng): danh sách hộ còn nợ, gửi từng hộ qua SMS, Zalo hoặc ảnh mã QR; thông báo chung không nêu tên hộ để gửi nhóm Zalo.
- Bộ lọc mới **Chưa ghim vị trí** ở trang Hộ dân.

## Có gì mới ở 0.8.0

- Bản dùng thật có thêm **app Android** giữ một bản sổ trên điện thoại: mất mạng vẫn xem và ghi được, có mạng lại thì tự gửi lên sổ chung.
- Trang **Đồng bộ** (bấm thanh trạng thái trên cùng, hoặc Thêm → Đồng bộ) liệt kê các thay đổi chờ gửi. Nếu người khác đã sửa cùng chỗ, app hiện hai bản "Trên sổ" và "Của bạn" để chọn, không tự ghi đè.
- Thử trong bản này: Thêm → Đồng bộ → tích **Giả lập mất mạng** → sửa vài hộ hoặc ghi thu tiền → bỏ tích để "có mạng lại". Tích thêm ô **giả lập phó thôn cũng vừa sửa đúng chỗ đó** để xem cách chọn bản giữ lại.

## Có gì mới ở 0.7.0

- Thanh trên cùng thấp gọn hơn, chừa chỗ cho nội dung.
- Ô tìm kiếm và bộ lọc nằm trên đầu danh sách Hộ dân, Nhân khẩu, Hội đoàn.
- Hội đoàn có ô chọn nhanh từng hội kèm số hội viên.
- Nút **Lưu**, **Hủy** to, dàn hết bề ngang, luôn nằm ở đáy khung nhập liệu.
- Nút **Tải lại** chuyển lên đầu trang Thêm.

Bản thử này tạm bỏ màn đăng nhập, PIN và tự khóa cho dễ xem. Bản dùng thật vẫn có đủ các lớp bảo vệ đó.

`index.html` là bản dựng sẵn từ mã nguồn 0.9.0 (file `Demo.html`), chỉ thêm thẻ chặn Google lập chỉ mục.
