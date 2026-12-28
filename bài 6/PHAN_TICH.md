# Phân tích lỗi: báo cáo số đơn theo khung giờ

Kho nộp bài: `[Tên Lớp]_IT301_Session19_Ex06`

## 1. List gộp của mã hiện tại

Với dữ liệu đầu vào:
- `kho_a = ['07:05', '07:40', '08:00', '09:15', '10:00']`
- `kho_b = ['07:30', '08:00', '08:45', '10:00', '11:20']`

Hàm `load_times(kho_a, kho_b)` hiện tại chỉ thực hiện `return kho_a + kho_b` (nối thẳng hai list), trả về:

```python
['07:05', '07:40', '08:00', '09:15', '10:00', '07:30', '08:00', '08:45', '10:00', '11:20']
```

Cặp phần tử liền kề **đầu tiên** vi phạm thứ tự tăng dần nằm tại ranh giới nối giữa `kho_a` và `kho_b`:
- Chỉ số `4`: **`'10:00'`** (phần tử cuối của `kho_a`)
- Chỉ số `5`: **`'07:30'`** (phần tử đầu của `kho_b`)
- Vì `'10:00' > '07:30'`, list gộp không còn tăng dần, vi phạm điều kiện tiên quyết của module `bisect`.

## 2. Vị trí chèn trên list chưa xếp

Quy ước tìm kiếm nhị phân của `bisect_left(a, x)`: khởi tạo `lo = 0`, `hi = len(a) = 10`; mỗi bước tính `mid = (lo + hi) // 2`, nếu `a[mid] < x` thì `lo = mid + 1`, ngược lại `hi = mid`; dừng khi `lo == hi` và trả về `lo`.

### Chạy tay `bisect_left(times, "08:00")` trên list chưa xếp

`times = ['07:05', '07:40', '08:00', '09:15', '10:00', '07:30', '08:00', '08:45', '10:00', '11:20']`

| Bước | `lo` | `hi` | `mid` | `times[mid]` | So sánh `times[mid] < '08:00'` | Đoạn mới `[lo, hi]` |
|---|---|---|---|---|---|---|
| 1 | `0` | `10` | `5` | `'07:30'` | `True` (`'07:30' < '08:00'`) | `[6, 10]` |
| 2 | `6` | `10` | `8` | `'10:00'` | `False` | `[6, 8]` |
| 3 | `6` | `8` | `7` | `'08:45'` | `False` | `[6, 7]` |
| 4 | `6` | `7` | `6` | `'08:00'` | `False` | `[6, 6]` |

Kết quả trả về: **`6`**. Thực tế trong `times` chỉ có **`3`** đơn trước `'08:00'` (`'07:05'` ở chỉ số `0`, `'07:40'` ở chỉ số `1`, `'07:30'` ở chỉ số `5`).

### Chạy tay `bisect_left(times, "08:00")` trên list đã xếp đúng

`times = ['07:05', '07:30', '07:40', '08:00', '08:00', '08:45', '09:15', '10:00', '10:00', '11:20']`

| Bước | `lo` | `hi` | `mid` | `times[mid]` | So sánh `times[mid] < '08:00'` | Đoạn mới `[lo, hi]` |
|---|---|---|---|---|---|---|
| 1 | `0` | `10` | `5` | `'08:45'` | `False` | `[0, 5]` |
| 2 | `0` | `5` | `2` | `'07:40'` | `True` (`'07:40' < '08:00'`) | `[3, 5]` |
| 3 | `3` | `5` | `4` | `'08:00'` | `False` | `[3, 4]` |
| 4 | `3` | `4` | `3` | `'08:00'` | `False` | `[3, 3]` |

Kết quả trả về: **`3`**, khớp chính xác số đơn nhỏ hơn `'08:00'` (`'07:05'`, `'07:30'`, `'07:40'`).

### Vì sao vị trí chèn không còn là "số đơn trước 08:00"

Tìm kiếm nhị phân dựa trên giả định **đơn điệu**: nếu `a[mid] < x` thì toàn bộ các phần tử bên trái (`0..mid`) đều nhỏ hơn `x`, nên được phép bỏ qua nửa trái. Trên list chưa xếp, ở bước 1 `times[5] = '07:30' < '08:00'` khiến thuật toán tin nhầm rằng cả `6` phần tử `0..5` đều trước `'08:00'`, bỏ sót `'08:00'` (chỉ số `2`), `'09:15'` (chỉ số `3`) và `'10:00'` (chỉ số `4`) nằm bên trái nó. Vì vậy chỉ số trả về không còn đại diện cho số đơn nhỏ hơn `'08:00'`, làm kết quả đếm khung phụ thuộc vào thứ tự nối kho.

## 3. Ngày chỉ có một kho

Mỗi kho gửi một list **đã xếp tăng dần**. Khi ngày đó chỉ có một kho gửi đơn (tức list còn lại rỗng `[]`), thao tác nối `kho_a + []` hoặc `[] + kho_b` tạo ra một bản sao giữ nguyên thứ tự tăng dần sẵn có của kho duy nhất đó, không phát sinh điểm đảo thứ tự nào ở ranh giới nối. Do đó `bisect` luôn hoạt động đúng về mặt thứ tự.

*(Lưu ý thêm: với dữ liệu chỉ có một kho, nếu chưa sửa lỗi biên trong `count_in_window` thì vẫn sẽ xảy ra đếm trùng khi có đơn rơi đúng vào `end` — ví dụ chỉ có `kho_a` thì `07:00 - 08:00` đếm `3` đơn, `08:00 - 10:00` đếm `3` đơn, `10:00 - 12:00` đếm `1` đơn, tổng `7 / 5` thay vì `2, 2, 1`, tổng `5 / 5`.)*

## 4. Lỗi đếm trùng ở biên

Sau khi **chỉ sửa `load_times`** (`return sorted(kho_a + kho_b)`) mà giữ nguyên `count_in_window`, chạy lại kịch bản trên `times = ['07:05', '07:30', '07:40', '08:00', '08:00', '08:45', '09:15', '10:00', '10:00', '11:20']`:

- `07:00 - 08:00`: `bisect_right(times, '08:00') - bisect_left(times, '07:00') = 5 - 0 = 5 đơn`
- `08:00 - 10:00`: `bisect_right(times, '10:00') - bisect_left(times, '08:00') = 9 - 3 = 6 đơn`
- `10:00 - 12:00`: `bisect_right(times, '12:00') - bisect_left(times, '10:00') = 10 - 7 = 3 đơn`
- Cộng ba khung: **`14 / 10`** (thừa **`4`** đơn: đếm trùng 2 đơn lúc `'08:00'` và 2 đơn lúc `'10:00'`).

**Dòng gây lỗi trong `count_in_window`:**

```python
return bisect_right(times, end) - bisect_left(times, start)
```

Cụ thể là việc dùng **`bisect_right(times, end)`** ở biên kết thúc thay vì `bisect_left(times, end)`.

Bảng giá trị `bisect_left` và `bisect_right` trên list `times` đã xếp đúng:

| Giờ | `bisect_left` | `bisect_right` |
|---|---|---|
| `'08:00'` | `3` | `5` |
| `'10:00'` | `7` | `9` |
| `'12:00'` | `10` | `10` |

## 5. Quy ước [start, end) và hàm bisect

Với list `times` đã xếp tăng dần:
- **`bisect_left(times, x)`** trả về số phần tử **nhỏ hơn hẳn** `x` (`< x`).
- **`bisect_right(times, x)`** trả về số phần tử **nhỏ hơn hoặc bằng** `x` (`<= x`).

### Vì sao `[start, end)` cần `bisect_left` cho cả hai biên

Khung nửa mở `[start, end)` chứa đúng các đơn có giờ `t` thỏa mãn `start <= t < end`:
- Tập đơn có `t < end` có số lượng là **`bisect_left(times, end)`** (loại bỏ mọi đơn có `t == end`).
- Tập đơn có `t < start` có số lượng là **`bisect_left(times, start)`** (giữ lại mọi đơn có `t == start` khi lấy hiệu).
- Hiệu `bisect_left(times, end) - bisect_left(times, start)` đếm đúng các đơn trong `[start, end)`. Nhờ vậy với hai khung liền nhau `[a, b)` và `[b, c)`, phần tử `bisect_left(times, b)` tự triệt tiêu khi cộng lại, đảm bảo không đếm trùng và không bỏ sót đơn nào ở biên `b`.

### Nếu quy ước đổi thành đoạn đóng `[start, end]`

Đoạn đóng `[start, end]` chứa các đơn có `start <= t <= end` (gồm cả `start` lẫn `end`). Khi đó cần:
- Số đơn có `t <= end`: **`bisect_right(times, end)`**.
- Số đơn có `t < start`: **`bisect_left(times, start)`**.
- Công thức: **`bisect_right(times, end) - bisect_left(times, start)`**.

*(Kiểm chứng trên `times` đã xếp đúng: `[07:00, 08:00]` → `5 - 0 = 5`, `[08:00, 08:00]` → `5 - 3 = 2`, `[08:00, 10:00]` → `9 - 3 = 6`, `[10:00, 12:00]` → `10 - 7 = 3`.)*

## 6. Gộp bằng sorted hay merge

Gọi `n = len(kho_a)` và `m = len(kho_b)` (tổng số đơn sau gộp là `n + m`).

| Tiêu chí | `sorted(kho_a + kho_b)` | Hàm `merge(kho_a, kho_b)` (Session 17) |
|---|---|---|
| **Thời gian (tổng quát / xấu nhất)** | **`O((n + m) log(n + m))`** theo phân tích thuật toán sắp xếp tổng quát *(riêng Timsort của Python nhận diện 2 đoạn đã tăng dần sẵn có nên thực tế cũng chạy `O(n + m)`)* | **Chắc chắn `O(n + m)`** (mỗi bước chỉ so sánh hai đầu con trỏ và nối phần tử nhỏ hơn) |
| **Bộ nhớ phụ** | **`O(n + m)`** (tạo list nối `kho_a + kho_b` và bộ đệm sắp xếp) | **`O(n + m)`** cho list kết quả mới (không tạo list trung gian nối trước) |
| **Tính dễ đọc / bảo trì** | Rất ngắn gọn (1 dòng), chuẩn Python, không sửa đầu vào | Dài hơn vài dòng nhưng thể hiện rõ giả định "đầu vào đã xếp" |

Tóm lại, về mặt lý thuyết thuật toán, `merge` của Session 17 tối ưu hơn (`O(n + m)` tuyệt đối thay vì `O((n + m) log(n + m))`) và tận dụng trực tiếp tính chất đã xếp của hai kho; còn `sorted(kho_a + kho_b)` vẫn rất nhanh trong Python nhờ Timsort và giữ mã ngắn gọn đúng yêu cầu đề bài.

## 7. Độ phức tạp

Gọi **`n = len(times)`** là tổng số đơn hàng trong list đã xếp:

- **`count_in_window(times, start, end)`:**
  - **Thời gian:** **`O(log n)`** — gồm 1 phép so sánh `start > end` (`O(1)`), 2 lần gọi tìm kiếm nhị phân `bisect_left` (mỗi lần `O(log n)`), và 1 phép trừ (`O(1)`). Với `n = 1.000.000` đơn cũng chỉ mất vài chục phép so sánh thay vì duyệt 1 triệu phần tử.
  - **Bộ nhớ phụ:** **`O(1)`** (không dùng vòng lặp đếm, không tạo list phụ).

## 8. Bộ dữ liệu thử

Đã tự chạy kiểm chứng trực tiếp cả 5 bộ dữ liệu thử trên `dem_don_khung_gio.py` sau khi sửa:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| **1. Khung rỗng:** `times` mẫu, `start="08:00"`, `end="08:00"` | `0` | `0` |
| **2. Khung sai:** `times` mẫu, `start="10:00"`, `end="08:00"` | `'Khung giờ không hợp lệ: 10:00 - 08:00'` | `'Khung giờ không hợp lệ: 10:00 - 08:00'` |
| **3. List rỗng:** `times=[]`, `start="07:00"`, `end="12:00"` | `0` | `0` |
| **4. Hai khung liền nhau phủ cả buổi:** `times` mẫu, `[07:00, 09:00)` + `[09:00, 12:00)` | `6 + 4 = 10` (`== len(times)`) | `6 + 4 = 10` (`== len(times)`) |
| **5. Giờ trùng đúng biên:** `times` mẫu (có 2 đơn `'08:00'`), `[07:00, 08:00)` và `[08:00, 08:01)`; và `['08:00', '08:00', '08:00']` với `[07:00, 08:00)`, `[08:00, 09:00)` | `3` và `2`; `0` và `3` | `3` và `2`; `0` và `3` |

Kết quả chạy trực tiếp `python dem_don_khung_gio.py`:

```text
Giờ tạo đơn: ['07:05', '07:30', '07:40', '08:00', '08:00', '08:45', '09:15', '10:00', '10:00', '11:20']
07:00 - 08:00 : 3 đơn
08:00 - 10:00 : 4 đơn
10:00 - 12:00 : 3 đơn
Cộng ba khung: 10 / 10
Khung giờ không hợp lệ: 10:00 - 08:00
```

Tất cả 5 hàm kiểm thử trong `test_dem_don_khung_gio.py` (`test_kich_ban_cua_de`, `test_khung_lien_nhau_khong_dem_trung`, `test_khung_rong_va_sai`, `test_khong_sua_dau_vao`, `test_ngau_nhien_so_voi_dem_tung_don` chạy 200 ca ngẫu nhiên với `Random(19)`) đều đạt.
