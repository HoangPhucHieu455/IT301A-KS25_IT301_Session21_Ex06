# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]` (`n = 8`), ban đầu `total = sum(counts[:3]) = 40 + 55 + 70 = 165` (`TB = 55.0`):

| `i` | `counts[i]` | `total` sau vòng (`total += counts[i]`) | Tổng đúng của cửa sổ |
|---|---|---|---|
| `3` | `120` | `165 + 120 = 285` *(TB `95.0`)* | `55 + 70 + 120 = 245` *(TB `81.7`)* |
| `4` | `90` | `285 + 90 = 375` *(TB `125.0`)* | `70 + 120 + 90 = 280` *(TB `93.3`)* |
| `5` | `60` | `375 + 60 = 435` *(TB `145.0`)* | `120 + 90 + 60 = 270` *(TB `90.0`)* |
| `6` | `30` | `435 + 30 = 465` *(TB `155.0`)* | `90 + 60 + 30 = 180` *(TB `60.0`)* |
| `7` | `85` | `465 + 85 = 550` *(TB `183.3`)* | `60 + 30 + 85 = 175` *(TB `58.3`)* |

## 2. Lỗi làm tổng chỉ tăng

- **Dòng làm tổng chỉ tăng:** `total += counts[i]` (dòng 6 trong `window_sums`).
- Lỗi này **trái với Bước 3 của giải thuật cửa sổ trượt** (*"cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ"*): hàm chỉ cộng thêm phần tử mới `counts[i]` mà **quên trừ phần tử vừa rời khỏi cửa sổ `counts[i - k]`**, biến `total` thành tổng tích lũy từ đầu dãy.
- Ở vòng `i = 3` (khi `k = 3`), giờ đáng lẽ phải được trừ ra là **`counts[3 - 3] = counts[0] = 40`**.

## 3. Vì sao k = 8 vẫn đúng

- Khi `k = 8 = len(counts)`, vòng `for i in range(8, 8):` chạy **0 lần** (chỉ tính `total = sum(counts[:8]) = 550` và trả `[550]`, chia `8` ra `68.75 ≈ 68.8`), nên không bao giờ đi vào dòng trượt bị lỗi `total += counts[i]`.
- Điều này cho thấy khi chọn dữ liệu thử, chỉ thử trường hợp biên `k = n` sẽ che giấu hoàn toàn lỗi ở vòng lặp trượt — bắt buộc phải thử nhiều giá trị `k` (`k = 1`, `1 < k < n`, `k = n`, `k > n`, `k <= 0`).

## 4. k lớn hơn số giờ

- Với `k = 9` trên `8` giờ:
  - **Mã hiện tại:** `counts[:9]` lấy cả 8 phần tử có tổng `550`, `range(9, 8)` rỗng, nên `window_sums` trả về `[550]`; sau đó `moving_average` chia `550 / 9 = 61.11...` và in sai `TB 9 giờ: 61.1`.
  - **Theo đặc tả:** Khi `k > len(counts)` phải trả về **`[]`** (số cửa sổ `8 - 9 + 1 < 1` nghĩa là không có cửa sổ hợp lệ nào).
  - **Vì sao `[]` hợp lý hơn báo lỗi:** `k = 9` là trường hợp thiếu dữ liệu bình thường trên biểu đồ (ví dụ khách sạn mới mở chưa đủ 9 giờ dữ liệu), hàm trả `[]` giúp giao diện `average_line` hiển thị lịch sự `(không đủ dữ liệu)` mà không làm sập luồng vẽ biểu đồ.

## 5. k = 0

- Với `k = 0`:
  - Trong mã cũ, `window_sums(counts, 0)` không báo lỗi mà trả về `[0, 40, 95, ...]` (`sum(counts[:0]) = 0`), sau đó lỗi **`ZeroDivisionError: division by zero`** phát sinh ở **`moving_average`** tại dòng `[total / k for total in window_sums(counts, k)]`.
  - **Vì sao nên báo `ValueError("k phải lớn hơn 0")` ngay trong `window_sums`:** `window_sums` là hàm nghiệp vụ gốc nhận tham số `k`; phát hiện và báo `ValueError` ngay đầu `window_sums` giúp chặn đầu vào phi lý (`k <= 0`) từ gốc và thông báo lỗi nghiệp vụ rõ ràng cho mọi hàm gọi nó (chứ không riêng `moving_average`).

## 6. Chạy tay sau khi sửa (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]` và `k = 3`:
1. Cửa sổ `[0..2]` (`40, 55, 70`): tổng = **`165`** (TB `55.0`).
2. `i = 3`: `165 + 120 - 40 =` **`245`** (TB `81.7`).
3. `i = 4`: `245 + 90 - 55 =` **`280`** (TB `93.3`).
4. `i = 5`: `280 + 60 - 70 =` **`270`** (TB `90.0`).
5. `i = 6`: `270 + 30 - 120 =` **`180`** (TB `60.0`).
6. `i = 7`: `180 + 85 - 90 =` **`175`** (TB `58.3`).

- **Trung bình cao nhất:** **`93.3`** lượt/giờ (`280 / 3`), đạt được ở **ba giờ liên tiếp `2, 3, 4`** (`70, 120, 90`).

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` giờ và `k = 50.000` (tổng cộng có `200.000 - 50.000 + 1 = 150.001` cửa sổ):
- **Cách tính lại từ đầu (`sum(counts[i:i + k])` cho mỗi cửa sổ):**
  - Mỗi cửa sổ cần `49.999` phép cộng → cần khoảng $150.001 \times 49.999 \approx \mathbf{7,5 \times 10^9}$ (**7,5 tỉ** phép cộng!).
  - Độ phức tạp thời gian: **`O(k · (n - k + 1))`** (xấu nhất **`O(n²)`** khi $k \approx n/2$).
- **Cách cửa sổ trượt:**
  - Cửa sổ đầu tiên cần `49.999` phép cộng; `150.000` lần trượt sau mỗi lần chỉ cần `1` phép cộng + `1` phép trừ (`2` phép tính) → tổng cộng chỉ khoảng **`350.000` phép tính** (nhanh hơn cách tính lại hơn **21.000 lần**!).
  - Độ phức tạp thời gian: **`O(n)`**; bộ nhớ phụ: **`O(n - k + 1)`** (tối đa `O(n)` cho danh sách kết quả).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 1` trên `COUNTS` | `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 55, 70, 120, 90, 60, 30, 85]` (Đạt) |
| `k = n` (`k = 8` trên `COUNTS`) | `[550]` (`TB 8 giờ: 68.8`) | `[550]` (`TB 8 giờ: 68.8`) (Đạt) |
| `k = n + 1` (`k = 9` trên `COUNTS`) | `[]` (`TB 9 giờ: (không đủ dữ liệu)`) | `[]` (`TB 9 giờ: (không đủ dữ liệu)`) (Đạt) |
| Dãy rỗng `window_sums([], 1)` | `[]` | `[]` (Đạt) |
| `k = 0` (`window_sums(COUNTS, 0)`) | Báo `ValueError("k phải lớn hơn 0")` | Báo `ValueError("k phải lớn hơn 0")` (Đạt) |
