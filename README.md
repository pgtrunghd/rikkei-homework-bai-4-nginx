# Bài 4 – Tối ưu Nginx và reload cấu hình không gián đoạn

Thêm nội dung [nginx-optimization.conf](nginx-optimization.conf) vào khối `server` của site E-commerce. Các chỉ thị này cũng có thể đặt trong file riêng rồi nhúng bằng `include` bên trong khối `server`.

## Giới hạn upload và nén phản hồi

- `client_max_body_size 10m` đặt giới hạn thân yêu cầu ở 10 MiB. Ảnh 3 MB nằm dưới giới hạn này, miễn là các lớp phía sau Nginx cũng chấp nhận yêu cầu. Nginx trả 413 nếu thân yêu cầu vượt giới hạn.
- Với upload `multipart/form-data`, giới hạn tính cả ảnh, metadata và các trường biểu mẫu. Nếu nghiệp vụ cần chấp nhận **file đúng 10 MiB**, đặt giới hạn thân yêu cầu cao hơn một chút, chẳng hạn `11m`, rồi thực thi giới hạn file 10 MiB tại ứng dụng.
- `gzip on` bật nén phản hồi cho client hỗ trợ gzip. Nginx tự áp dụng cho HTML đủ điều kiện. `gzip_types` bổ sung CSS, JavaScript và JSON theo MIME type.
- `gzip_min_length 1024` đặt ngưỡng kích thước nén dựa trên `Content-Length` khi có header này. `gzip_vary on` thêm `Vary: Accept-Encoding` để bộ nhớ đệm phân biệt các biến thể phản hồi.

## Kiểm tra và reload trên production

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Chạy `nginx -t` trước để kiểm tra cú pháp và khả năng mở các tệp được tham chiếu. Toán tử `&&` chỉ chạy lệnh reload khi kiểm tra thành công.

Với **reload**, tiến trình master nạp cấu hình và khởi động worker mới. Worker cũ ngừng nhận kết nối mới và xử lý nốt các yêu cầu đang phục vụ trước khi thoát. Khách hàng vẫn có thể gửi yêu cầu trong lúc chuyển đổi. Đây là cơ chế graceful reload thường dùng để áp dụng cấu hình mà không gây gián đoạn dịch vụ.

Với **restart**, systemd dừng rồi khởi động lại dịch vụ. Trong lúc chuyển đổi, yêu cầu mới có thể thất bại. Các yêu cầu đang xử lý cũng có thể bị cắt nếu quá trình dừng kết thúc trước khi chúng hoàn tất. Nếu cấu hình mới khiến dịch vụ không thể khởi động, sự gián đoạn sẽ kéo dài.

Có thể kiểm tra nén bằng GET với một tệp CSS, JS hoặc phản hồi JSON đủ lớn. Kiểm tra các header `Content-Encoding: gzip` và `Vary: Accept-Encoding`.

```bash
curl -sS -D - -o /dev/null -H 'Accept-Encoding: gzip' https://example.com/assets/app.js
```
