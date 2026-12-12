# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm                | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ                              | Trả về trong các bẫy                                                                                                                              |
| ------------------ | ---------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `remove_cancelled` | list[tuple[str, str]]  | số lượng đơn đã hủy bị xóa tại chỗ khỏi        | Bẫy 1 — Đơn hủy đứng liền nhau<br />Bẫy 2 — Không có đơn hủy, hoặc toàn bộ đều hủy<br />Bẫy 4 — Sửa tại chỗ<br />Bẫy 5 — 200.000 đơn trong 1 giây |
| `keep_last`        | list[tuple[str, str]]  | số lượng đơn cũ ở đầu list bị loại bỏ          | Bẫy 3 — k ở biên<br />Bẫy 4 — Sửa tại chỗ<br />Bẫy 5 — 200.000 đơn trong 1 giây                                                                   |
| `cleanup_message`  | list[tuple[str, str]]  | Đã xóa {x} đơn hủy, bỏ {y} đơn cũ, còn {z} đơn | Tổng hợp kết quả trả về từ 2 hàm trên, bảo toàn tham chiếu gốc và in đúng số liệu ở mọi trường hợp biên                                           |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

1. Vì sao bỏ sót đơn hủy đứng liền nhau:
   Xét ví dụ orders = [GF1, GF2(CANCELLED), GF3(cancelled), GF4, GF5, GF6(Cancelled), GF7] (chỉ số 0..6):

- i = 0: gặp GF1 (hợp lệ) bỏ qua.
- i = 1: gặp GF2 (hủy) gọi remove(GF2). Toàn bộ phần tử phía sau bị dồn sang trái 1 ô: GF3 tụt từ chỉ số 2 xuống chỉ số 1.
- i = 2: vòng lặp tự tăng i lên 2, đọc phần tử tại chỉ số 2 lúc này là GF4 GF3 ở chỉ số 1 bị nhảy qua hoàn toàn (bỏ sót).
- Tương tự, khi i = 4 (sau khi dồn), gặp GF6 (hủy) remove(GF6) dồn GF7 xuống chỉ số 4, kết thúc vòng lặp. Kết quả sai: GF3 vẫn còn nằm trong danh sách.

2. Số tham chiếu phải dịch chuyển trên ví dụ:

- Khi xóa GF2 (tại vị trí 1 trong list dài 7): Python phải dịch chuyển 7-1-1=5 tham chiếu (GF3, GF4, GF5, GF6, GF7) sang trái.
- Khi xóa GF6 (tại vị trí 4 trong list lúc này dài 6): Python phải dịch chuyển 6-4-1=1 tham chiếu (GF7) sang trái.
- Tổng cộng bản cũ phải dịch 6 tham chiếu. Trên n=200.000 đơn với ~66.667 đơn hủy, số lần dịch tham chiếu lên tới 1266.667133.3334,4109 thao tác, vượt quá giới hạn 1 giây.

## 3. Cách dọn một lượt; chạy tay ví dụ

| Bước     | Chỉ số đọc | Chỉ số ghi | List                                               |
| -------- | ---------- | ---------- | -------------------------------------------------- |
| Khởi tạo | -          | 0          | [GF1, GF2(Hủy), GF3(Hủy), GF4, GF5, GF6(Hủy), GF7] |
| 1        | 0          | 0 -> 1     | [GF1, GF2(Hủy), GF3(Hủy), GF4, GF5, GF6(Hủy), GF7] |
| 2        | 1          | 1          | [GF1, GF2(Hủy), GF3(Hủy), GF4, GF5, GF6(Hủy), GF7] |
| 3        | 2          | 1          | [GF1, GF2(Hủy), GF3(Hủy), GF4, GF5, GF6(Hủy), GF7] |
| 4        | 3          | 1 -> 2     | [GF1, GF4, GF3(Hủy), GF4, GF5, GF6(Hủy), GF7]      |
| 5        | 4          | 2 -> 3     | [GF1, GF4, GF5, GF4, GF5, GF6(Hủy), GF7]           |
| 6        | 5          | 3          | [GF1, GF4, GF5, GF4, GF5, GF6(Hủy), GF7]           |
| 7        | 6          | 3 -> 4     | [GF1, GF4, GF5, GF7, GF5, GF6(Hủy), GF7]           |
| Cắt đuôi | -          | 4          | [GF1, GF4, GF5, GF7]                               |

## 4. keep_last có ghi đè không

- Không bao giờ ghi đè lên đơn chưa kịp dời.
- Giải thích: Gọi n=len(orders) và {start_idx} = n - k. Trường hợp cần dời chỉ xảy ra khi 0<k<n, suy ra {start_idx} = n - k > 0.
  Khi vòng lặp chạy `write_idx` tăng dần từ `0` đến `k - 1`, tại mọi bước ta luôn có:
  {write_idx} < {write_idx} + {start_idx} = {read_idx}
  Tức là vị trí bị ghi đè (`write_idx`) luôn nằm bên trái vị trí đang được đọc (`read_idx`), thuộc vùng các phần tử cũ đã bị loại bỏ hoặc đã được sao chép sang trái ở các bước trước đó. Dữ liệu của k đơn cuối nằm từ `start_idx` trở đi luôn được đọc xong trước khi bị chạm tới.

## 5. Bộ dữ liệu thử

| Dữ liệu    | Kết quả mong đợi                                     | Kết quả chạy thật |
| ---------- | ---------------------------------------------------- | ----------------- |
| Bẫy 1      | Đã xóa 3 đơn hủy, bỏ 1 đơn cũ, còn 3 đơn             | Đạt               |
| Bẫy 2      | Trả về 0 (Toàn đơn hủy)                              | Đạt               |
| Bẫy 3      | Trả về 0 (k >= len(orders))                          | Đạt               |
| Bẫy 4 và 5 | Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn | Đạt               |

## 6. Độ phức tạp

| Cách             | Thời gian | Bộ nhớ phụ |
| ---------------- | --------- | ---------- |
| Bản cũ           | O(n^2)    | O(n)       |
| remove_cancelled | O(n)      | O(n)       |
| keep_last        | O(k)      | 0 < k < n  |
