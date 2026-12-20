# Sổ thôn Hòa An – bản dùng thử

Bản dùng thử app quản lý thôn: hộ dân, nhân khẩu, thu tiền theo đợt, sổ quỹ, họp & lịch, hội đoàn, báo cáo, xuất Excel.

- **Mở dùng thử:** https://trinhpd-93.github.io/so-thon-hoa-an/
- **Phiên bản:** 0.8.0.
- **Dữ liệu:** chỉ có dữ liệu giả (400 hộ, 2.000 nhân khẩu). Mọi thay đổi chỉ lưu trong trình duyệt của người đang thử, không gửi đi đâu. Không nhập thông tin thật của người dân vào bản này.

## Cách thử

1. Mở link là vào thẳng Trang chủ với dữ liệu mẫu, không cần đăng nhập hay đặt PIN.
2. Thử các mục: Hộ dân → chọn một hộ → thu tiền; Sổ quỹ → Chi từ quỹ; Họp & lịch; Báo cáo → Xuất Excel.
3. Kéo xuống cuối Trang chủ để đổi vai trò (Trưởng thôn, Phó thôn, Thủ quỹ) và xem mỗi vai trò thấy gì.
4. Muốn làm lại từ đầu: bấm **Đặt lại dữ liệu mẫu** ở cuối Trang chủ.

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

`index.html` là bản dựng sẵn từ mã nguồn 0.8.0 (file `Demo.html`), chỉ thêm thẻ chặn Google lập chỉ mục.
