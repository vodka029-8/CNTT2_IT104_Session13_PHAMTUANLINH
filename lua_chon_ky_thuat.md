# Lựa chọn kỹ thuật và lý do

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

- Lựa chọn: Dùng `display: flex`, `flex-wrap: wrap` và `gap: 24px` ở `.project-list`. Với `.project-card`, đặt `flex: 1 1 100%` trên điện thoại, `flex-basis: 45%` từ 768 px và `flex-basis: 20%` từ 1024 px.
- Lý do: Có cách khác là dùng `calc(25% - 18px)` nhưng môn học chưa dạy `calc()`. Dùng `flex-basis: 20%` kèm `flex-grow: 1` giúp 4 thẻ cộng 3 khoảng trống `24px` vẫn vừa khung chứa ở 1024 px (960 px) và 1280 px (1088 px), đồng thời các thẻ tự giãn đều bằng nhau. Ở 1024 px: `4 x 20%` = 768 px cộng `3 x 24` = 72 px (tổng 840 px < 960 px) nên 4 thẻ nằm gọn 1 dòng. Kiểm bằng `kiem_tra.py` và DevTools ở 390, 768, 1024, 1280 px.

## 2. Cách đặt điểm ngắt và thứ tự viết

- Lựa chọn: Viết ưu tiên điện thoại trước (quy tắc gốc cho 390 px), sau đó đặt hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)` ở cuối tệp `css/style.css`, không dùng `max-width` trong truy vấn.
- Lý do: Có cách khác là viết máy tính trước rồi dùng `max-width`, nhưng cách đó dễ làm chồng chéo hoặc bỏ sót khoảng bề rộng. Xếp khối `min-width` nhỏ trước lớn sau đảm bảo khi màn hình lớn dần, chỉ những thuộc tính thay đổi mới bị ghi đè. Kiểm bằng cách kéo bề rộng từ 320 px tới 1400 px trên Chrome DevTools, bố cục chỉ đổi đúng ở 768 px và 1024 px.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

- Lựa chọn: Đặt `box-sizing: border-box` cho `*`, giới hạn `.container` bằng `width: 100%`, `max-width: 1152px`, `margin: 0 auto` và `padding: 0 16px` (`0 32px` từ 768 px); mọi ảnh đặt `max-width: 100%` và `height: auto`.
- Lý do: Nếu đặt `width: 1152px` cố định thì màn hình nhỏ hơn sẽ bị cuộn ngang. Dùng `max-width` kèm `margin: 0 auto` giúp nền của từng vùng vẫn trải hết chiều ngang màn hình còn nội dung luôn nằm giữa. Đo ở 1280 px: vùng nội dung rộng 1088 px (bắt đầu cách mép trái 96 px) và không có thanh cuộn ngang từ 320 px tới 1400 px.
