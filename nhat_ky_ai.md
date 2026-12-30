# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Biến CSS `:root { --page: #f7f6f2; ... }` và `var(--page)` | Loại bỏ | Môn học tới Session 12 chưa dạy biến CSS, script báo ngoài phạm vi | `kiem_tra.py` báo hàm `var()` chưa học |
| `flex: 1 1 calc(25% - 18px)` và `calc(50% - 12px)` | Sửa | Đổi sang `flex-basis` phần trăm thuần (`20%` và `45%`) vì chưa học `calc()` | `kiem_tra.py` báo đạt mục 1, 2, 4 thẻ mỗi dòng ở 390, 768, 1024, 1280 px |
| Khối `@media (prefers-reduced-motion: reduce)` | Loại bỏ | Đề bài yêu cầu đúng 2 khối `@media` là `min-width: 768px` và `1024px` | `kiem_tra.py` báo thừa khối `@media` ngoài yêu cầu |
| `.contact-layout` xếp dọc gốc, từ 1024 px `flex-direction: row` tỷ lệ `1 : 2` | Giữ | Đúng bản bàn giao thiết kế mục 5 và 7 | 1280 px: `.contact-info` và `.contact-form` xếp ngang theo tỷ lệ 1 : 2 |
| `.form-field input`, `textarea` với `display: block`, `width: 100%`, `padding: 10px 12px` | Giữ | Ô nhập rộng hết khung biểu mẫu, vùng chạm cao từ 44 px | 390 px: ô nhập cao 47,6 px (10 + 25,6 + 10 + 2 px viền) |

## Câu lệnh đã gửi AI

Viết CSS thuần cho khối Liên hệ (`.contact`, `.contact-layout`, `.contact-info`, `.contact-list`, `.contact-form`, `.form-hint`, `.form-field`, nhãn, ô nhập, vùng văn bản) và phần Nâng cao (`.journey`, `.journey-list`, `.journey-item`, `.project-card` dọc để nút sát đáy). Yêu cầu: ưu tiên điện thoại trước, chỉ dùng đúng hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)`, không dùng Grid, không dùng biến CSS, không dùng `calc()`, chỉ dùng màu trong bảng màu của bản thiết kế.
