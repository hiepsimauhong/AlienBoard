# AlienBoard

Bảng vẽ cho Windows và macOS của Alien Academy. Viết tay, nhập công thức LaTeX, chèn ảnh và tài liệu PDF trên cùng một bảng.

**[Tải AlienBoard cho Windows 10 và 11 (64 bit)](https://github.com/hiepsimauhong/AlienBoard/releases/latest/download/AlienBoard-Setup.exe)**

[Xem các phiên bản và mã kiểm tra SHA-256](https://github.com/hiepsimauhong/AlienBoard/releases)

## macOS · Bản thử nghiệm ngoại tuyến

**[Tải AlienBoard cho macOS (ZIP)](https://github.com/hiepsimauhong/AlienBoard/releases/latest/download/AlienBoard-macOS.zip)**

1. Giải nén **AlienBoard-macOS.zip** và mở **AlienBoard.html** bằng Google Chrome trên Mac.
2. Chọn thư mục lưu bảng hoặc lưu trong trình duyệt. Nếu dùng cách thứ hai, hãy xuất bản sao trước khi xóa dữ liệu trình duyệt hoặc chuyển tệp ứng dụng.
3. Mở lại tệp HTML để sử dụng khi không có mạng.

Đây là ứng dụng web ngoại tuyến. Bản này đã được thử trên Chrome cho Windows, chưa được kiểm tra trực tiếp trên macOS. Tính năng nhận diện hình của Windows Ink chưa được hỗ trợ.

## Cài đặt trên Windows

1. Tải tệp **AlienBoard-Setup.exe**. Các tệp ZIP và TAR do GitHub tạo chỉ chứa tài liệu của kho này.
2. Mở bộ cài và chọn **Cài đặt**. Ứng dụng đã bao gồm môi trường chạy cần thiết.
3. Chọn **Mở AlienBoard**. Lần sau, mở **AlienBoard** trên màn hình nền hoặc trong trình đơn Bắt đầu.

Bộ cài chưa có chữ ký số. Nếu Windows hiển thị cảnh báo, hãy kiểm tra nguồn tải và đối chiếu SHA-256 với thông tin trên trang phát hành.

## Cập nhật

**Windows** · Nếu đang dùng bản 1.0.1, hãy đóng AlienBoard và chạy bộ cài mới nhất một lần. Từ bản 1.0.2, AlienBoard tự kiểm tra khi mở và có kết nối mạng. Chọn **Cập nhật ngay** để ứng dụng lưu bảng, tải bộ cài, xác minh và mở lại. Bạn có thể chọn **Để sau** hoặc vào **Cài đặt → Kiểm tra cập nhật**. Hãy lưu bảng và đóng các cửa sổ AlienBoard khác trước khi cập nhật. Từ bản 1.0.6, nếu được nhắc đóng cửa sổ khác, bạn có thể chọn **Thử lại** sau khi đóng. Không cần tải tệp AlienBoard-update.json.

**macOS** · Hãy xuất bản sao lưu trước khi thay tệp HTML. Từ bản 1.0.5, khi có mạng, ứng dụng tự kiểm tra phiên bản trên GitHub. Bạn cũng có thể chọn **Cài đặt → Kiểm tra cập nhật**. Tải và giải nén gói ZIP, đóng bản cũ, thay AlienBoard.html tại đúng vị trí cũ rồi chọn lại thư mục lưu bảng. Trình duyệt không tự ghi đè tệp.

## Sử dụng

- Chọn bút để viết, kéo chuột phải để di chuyển bảng và cuộn để thu phóng.
- Dùng **Ctrl + Z** để hoàn tác và **Ctrl + Y** để làm lại.
- Trong ô văn bản, nhập công thức như `$x^2 + y^2$` để hiển thị biểu thức toán học.

## Sao lưu và dữ liệu cá nhân

Trong bảng, mở **Cài đặt → Xuất bản sao lưu**. Bạn có thể nhập lại tệp ở trang chủ. Giới hạn cho một bảng là 32 MiB. Nếu bảng quá lớn, hãy chia nhỏ trước khi xuất. Tính năng kiểm tra cập nhật kết nối đến GitHub và không gửi nội dung bảng.

Trên Windows, các bảng được lưu trên máy trong `%LOCALAPPDATA%\AlienBoard\boards`. Dán đường dẫn này vào thanh địa chỉ của trình quản lý tệp để sao lưu. Gỡ ứng dụng vẫn giữ lại thư mục bảng.

Kho này chỉ dùng để phân phối bộ cài và tài liệu. Khi báo lỗi, vui lòng che thông tin riêng tư trong ảnh chụp vì các báo cáo ở đây được công khai.
