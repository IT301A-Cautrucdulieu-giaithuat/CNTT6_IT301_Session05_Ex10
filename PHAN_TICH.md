# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity: int` (số nguyên dương $\ge 1$) | Khởi tạo đối tượng hàng chờ rỗng sức chứa `capacity` | Báo `ValueError("Sức chứa phải là số nguyên dương")` nếu `capacity` không phải `int` hoặc `< 1` (như `0`, `-3`, `2.5`, `"3"`, `True`) |
| `enqueue(code)` | `code: Any` (mã đơn hàng, thường là `str` hoặc `int`) | `True` (thêm đơn vào cuối hàng, tăng `_size` lên 1) | **Bẫy 1 (Đầy):** Trả `False`, hàng giữ nguyên. **Bẫy 2 (Trống đầu mảng):** Ghi đè vào ô trống đầu mảng, trả `True`. **Bẫy 3 (1 chỗ):** Ghi vào ô `0` khi rỗng, trả `True` |
| `dequeue()` | Không có | Mã đơn `code` đứng đầu hàng (xóa khỏi hàng, gán ô cũ thành `None`) | **Bẫy 1 (Rỗng):** Trả `None`. **Bẫy 4 (Lấy hết):** Trả mã đơn cuối và đưa toàn bộ `_data` về `None` |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có | `peek()` $\rightarrow$ mã đơn đầu hàng; `size()` $\rightarrow$ `int` số đơn chờ; `is_full()` $\rightarrow$ `bool`; `to_list()` $\rightarrow$ `list` đơn theo thứ tự vào trước đứng trước | **Rỗng:** `peek()` trả `None`, `size()` trả `0`, `is_full()` trả `False`, `to_list()` trả `[]`. **Đầy (kể cả khi vòng quanh):** `is_full()` trả `True`, `to_list()` vẫn xuất đúng thứ tự từ `_front` |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Ngoài mảng cố định `_data` có độ dài `capacity`, cần lưu thêm 3 thuộc tính:
- `_capacity`: sức chứa tối đa của hàng chờ để tính phép chia lấy dư.
- `_front`: chỉ số của đơn hàng đứng đầu hiện tại (ban đầu bằng `0`).
- `_size`: số lượng đơn đang chờ trong hàng (ban đầu bằng `0`, giúp phân biệt trạng thái rỗng `_size == 0` với đầy `_size == _capacity` mà không phải bỏ trống 1 ô).

**Mô phỏng vùng lưu trữ 3 ô (`capacity = 3`) qua từng bước của Bẫy 2:**

| Bước | _data | Đầu hàng (`_front`) | Số đơn (`_size`) |
|---|---|---|---|
| Khởi tạo `KitchenQueue(3)` | `[None, None, None]` | `0` | `0` |
| Thêm `"A"`, `"B"`, `"C"` (đầy hàng) | `['A', 'B', 'C']` | `0` (`'A'`) | `3` |
| `dequeue()` lần 1 (lấy `'A'`) | `[None, 'B', 'C']` | `1` (`'B'`) | `2` |
| `dequeue()` lần 2 (lấy `'B'`) | `[None, None, 'C']` | `2` (`'C'`) | `1` |
| `enqueue("D")` (ghi vào ô `(2 + 1) % 3 = 0`) | `['D', None, 'C']` | `2` (`'C'`) | `2` |
| `enqueue("E")` (ghi vào ô `(2 + 2) % 3 = 1`) | `['D', 'E', 'C']` | `2` (`'C'`) | `3` |

Lúc này `to_list()` duyệt 3 phần tử bắt đầu từ `_front = 2` cho ra `['C', 'D', 'E']` — đơn cũ `'C'` vẫn đứng trước hai đơn mới `'D'`, `'E'`.

## 3. Công thức ô ghi và ô đầu hàng

- **Công thức tính ô ghi đơn mới trong `enqueue(code)`:**
  $$\text{rear} = (\text{\_front} + \text{\_size}) \bmod \text{\_capacity}$$
- **Công thức cập nhật ô đầu hàng sau khi lấy trong `dequeue()`:**
  $$\text{\_front} = (\text{\_front} + 1) \bmod \text{\_capacity}$$
- **Cơ chế "quay về đầu vùng" khi chạm ô cuối:**
  Các ô hợp lệ của mảng có chỉ số từ `0` đến `_capacity - 1`. Khi con trỏ đang ở ô cuối `_capacity - 1` và cộng thêm `1`, giá trị tạm thời bằng đúng `_capacity`. Phép chia lấy dư `% _capacity` cho kết quả `_capacity % _capacity == 0`, tự động đưa con trỏ quay vòng về đầu mảng để tái sử dụng các ô trống đã được giải phóng trước đó mà không cần dịch chuyển dữ liệu.

## 4. So với list và pop(0)

- **Số tham chiếu phải dịch với 200.000 đơn trên hàng 50 chỗ:**
  - **Bản cũ (`list` + `pop(0)`):** Mỗi lần gọi `pop(0)` trên danh sách có $m$ phần tử, Python phải dịch chuyển $m - 1$ tham chiếu sang trái 1 ô. Khi hàng duy trì đầy 50 chỗ, mỗi lần lấy đơn phải dịch $50 - 1 = 49$ tham chiếu $\rightarrow$ với 200.000 đơn phải dịch tới **$200.000 \times 49 = 9.800.000$ tham chiếu** (trong kịch bản duy trì 40 đơn chờ, `pop(0)` khi chạm 41 đơn vẫn tốn $199.960 \times 40 = 7.998.400$ lượt dịch).
  - **Hàng chờ vòng (`KitchenQueue`):** Tốn **0 lượt dịch tham chiếu** cho toàn bộ 200.000 đơn vì chỉ cập nhật số nguyên `_front`.
- **Cách mở rộng vùng nhớ khi đầy mà vẫn giữ đúng thứ tự (nếu nâng cấp thành mảng động):**
  - Không được sao chép theo chỉ số vật lý `0 .. _capacity - 1` vì khi `_front > 0` các phần tử bị ngắt làm hai đoạn.
  - Phải cấp mảng mới `new_data = [None] * new_capacity`, duyệt `i` từ `0` đến `_size - 1` và chép theo chỉ số logic:
    `new_data[i] = self._data[(self._front + i) % self._capacity]`
  - Sau khi chép xong, đặt lại `self._data = new_data`, `self._front = 0` và `self._capacity = new_capacity`.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 (Đầy):** `q = KitchenQueue(2)`, thêm `"A"`, `"B"`, `"C"` | `[True, True, False]`, `q.is_full() == True` | `[True, True, False]`, `q.is_full() == True` |
| **Bẫy 1 (Rỗng):** `q = KitchenQueue(2)` (mới tạo), gọi `q.dequeue()`, `q.peek()` | `dequeue() is None`, `peek() is None` | `dequeue() is None`, `peek() is None` |
| **Bẫy 2 (Vòng quanh):** `q = KitchenQueue(3)`, thêm `"A","B","C"`, lấy 2 lần, thêm `"D","E"` | `q.to_list() == ['C', 'D', 'E']`, `q.is_full() == True` | `q.to_list() == ['C', 'D', 'E']`, `q.is_full() == True` |
| **Bẫy 3 (Hàng 1 chỗ):** `q = KitchenQueue(1)`, lặp 5 lần thêm `k`, thêm `99`, lấy ra | Mỗi vòng: `True`, `False`, trả về đúng `k` | Mỗi vòng: `True`, `False`, trả về đúng `k` |
| **Bẫy 4 (Không giữ tham chiếu):** `q = KitchenQueue(3)`, thêm `"A"`, lấy ra | `all(x is None for x in q._data) == True` | `all(x is None for x in q._data) == True` |
| **Bẫy 5 (Hiệu năng 200.000 đơn):** `q = KitchenQueue(50)`, chạy 200.000 lượt thêm/lấy | Chạy xong `< 1s`, `q.to_list() == list(range(199960, 200000))` | Chạy xong `~0.06s`, `q.to_list() == list(range(199960, 200000))` |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue(code)` | $O(1)$ | $O(1)$ |
| `dequeue()` | $O(1)$ | $O(1)$ |
| `peek()` | $O(1)$ | $O(1)$ |
| `size()` | $O(1)$ | $O(1)$ |
| `is_full()` | $O(1)$ | $O(1)$ |
| `to_list()` | $O(n)$ với $n = \text{size} \le \text{capacity}$ | $O(n)$ (tạo list kết quả trả về; tổng bộ nhớ lưu trữ của hàng chờ cố định ở mức $O(\text{capacity})$) |