| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
| --- | --- |
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 35 px, 35 px (từ `margin: 0 auto 1.5rem` trên khung 390 px; kiểm lại số thực ở Computed) |
| Chiều cao tính đến viền | Đo trực tiếp trên Computed của thẻ "Cơm cá kho tộ" ở 390 px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

1. **Nếu bỏ quy tắc `box-sizing` (về `content-box`), thẻ rộng bao nhiêu và vì sao:** Thẻ sẽ rộng **367 px** tính đến viền (`320 px` width + `6 px` viền trái + `1 px` viền phải + `20 px` đệm trái + `20 px` đệm phải), vì `content-box` chỉ tính `width: 20rem` cho vùng nội dung rồi cộng dồn đệm và viền ra ngoài.
2. **Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px:** Vì bề rộng thẻ đặt cố định bằng `20rem` (không có `max-width`). Khi đổi Cỡ chữ Chrome sang Lớn (`1rem = 20 px`), `20 × 20 = 400 px`, vượt quá `390 px` của màn hình điện thoại.