| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 35 px (ở khung 390 px, nếu phần tử cha không có đệm/lề ngang) |
| Chiều cao tính đến viền | 174px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

- **Nếu bỏ quy tắc `box-sizing`:** Thẻ rộng **367 px** tính đến viền (vì mặc định là `content-box`, `width: 20rem` = 320 px chỉ là vùng nội dung; trình duyệt sẽ cộng thêm `padding` trái/phải 20 + 20 = 40 px và `border` trái/phải 6 + 1 = 7 px).
- **Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px:** Thẻ dùng `width: 20rem` cố định (không có `max-width`). Khi đổi cỡ chữ trình duyệt sang Lớn (1rem = 20 px), `20rem` thành 400 px, vượt quá 390 px của khung điện thoại.