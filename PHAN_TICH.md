# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: `int` (`>= 1`) | Khởi tạo đối tượng hàng chờ rỗng với sức chứa `capacity` | Ném `ValueError("Sức chứa phải là số nguyên dương")` nếu `capacity` không phải `int` (kể cả `bool`, `float`, `str`) hoặc `< 1` |
| `enqueue(code)` | `code`: mã đơn (thường là `str`, ví dụ `"GF1"`) | `True` (ghi `code` vào cuối hàng) | - Bẫy 1 (hàng đầy): trả `False`, giữ nguyên `_data`, `_front`, `_size`<br>- Bẫy 2 (trống ở đầu mảng): ghi vòng về đầu vùng lưu trữ và trả `True`<br>- Bẫy 3 (hàng 1 chỗ): ghi vào ô `0` khi rỗng trả `True`, đầy trả `False` |
| `dequeue()` | Không có | Mã đơn đứng đầu hàng (`code`), đồng thời gán ô vừa lấy thành `None` | - Bẫy 1 (hàng rỗng): trả `None`<br>- Bẫy 3 (hàng 1 chỗ): lấy và xóa tham chiếu, trả `code`<br>- Bẫy 4: khi lấy hết đơn, toàn bộ ô trong `_data` đều là `None` |
| `peek()` | Không có | Mã đơn đứng đầu hàng (`_data[_front]`), không thay đổi trạng thái hàng | Hàng rỗng (lúc mới tạo hoặc sau khi nấu hết): trả `None` |
| `size()` | Không có | `int`: số đơn hiện đang chờ (`0 <= size <= capacity`) | Hàng rỗng trả `0`; hàng đầy trả `capacity` |
| `is_full()` | Không có | `bool`: `True` nếu `size == capacity`, ngược lại `False` | Hàng 1 chỗ có 1 đơn trả `True`; sau `dequeue()` trả `False` |
| `to_list()` | Không có | `list` chứa các mã đơn theo thứ tự từ đầu hàng (`_front`) tới cuối hàng | - Hàng rỗng trả `[]`<br>- Bẫy 2 (đơn đầu ở giữa/cuối mảng, đơn mới vòng về đầu mảng): vẫn trả về đúng thứ tự đơn cũ trước, đơn mới sau |

---

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Ngoài mảng cố định `self._data` có độ dài `self._capacity`, cần lưu thêm hai số nguyên:
* `self._front`: chỉ số của đơn đứng đầu hàng trong `_data` (ban đầu bằng `0`).
* `self._size`: số đơn hiện đang có trong hàng (ban đầu bằng `0`).

Từ hai giá trị này luôn xác định được vị trí ghi đơn mới (`rear = (_front + _size) % _capacity`) mà không cần dịch phần tử.

**Vùng lưu trữ 3 ô (`_capacity = 3`) qua từng bước của Bẫy 2:**

| Bước | `_data` | Đầu hàng (`_front`) | Số đơn (`_size`) |
|---|---|---|---|
| Khởi tạo `KitchenQueue(3)` | `[None, None, None]` | `0` | `0` |
| Thêm 3 đơn `"A"`, `"B"`, `"C"` (hàng đầy) | `['A', 'B', 'C']` | `0` | `3` |
| `dequeue()` lần 1 $\rightarrow$ trả `'A'` | `[None, 'B', 'C']` | `1` | `2` |
| `dequeue()` lần 2 $\rightarrow$ trả `'B'` | `[None, None, 'C']` | `2` | `1` |
| `enqueue('D')` $\rightarrow$ ghi vào `(2 + 1) % 3 = 0` | `['D', None, 'C']` | `2` | `2` |
| `enqueue('E')` $\rightarrow$ ghi vào `(2 + 2) % 3 = 1` | `['D', 'E', 'C']` | `2` | `3` |

Khi gọi `to_list()` ở bước cuối, hệ thống duyệt `offset = 0, 1, 2` theo `(2 + offset) % 3` $\rightarrow$ chỉ số `2, 0, 1`, cho kết quả `['C', 'D', 'E']` (đơn cũ `'C'` đứng trước, hai đơn mới `'D'`, `'E'` theo sau).

---

## 3. Công thức ô ghi và ô đầu hàng

* **Công thức tính ô ghi đơn mới khi `enqueue(code)` (khi hàng chưa đầy):**
  $$\text{rear} = (\text{\_front} + \text{\_size}) \bmod \text{\_capacity}$$
  Sau khi gán `self._data[rear] = code`, tăng `self._size += 1`.
* **Công thức cập nhật ô đầu hàng khi `dequeue()` (khi hàng không rỗng):**
  Lấy `code = self._data[self._front]`, gán `self._data[self._front] = None`, giảm `self._size -= 1`, và cập nhật:
  $$\text{\_front} = (\text{\_front} + 1) \bmod \text{\_capacity}$$
* **Cách "quay về đầu vùng" khi chạm ô cuối:** Phép chia lấy dư `% self._capacity` ánh xạ mọi chỉ số chạy từ `0` đến `_capacity - 1` thành một vòng khép kín. Khi `_front` đang ở ô cuối (`_capacity - 1`), `(_front + 1) % _capacity` cho kết quả `0`, đưa con trỏ quay lại đầu mảng mà không vượt quá biên `len(_data)`. Tương tự, khi `_front + _size >= _capacity`, phần dư modulo tự động quay về các ô trống `0, 1, ...` ở đầu mảng.

---

## 4. So với `list` và `pop(0)`

* **Bản cũ (`list` + `pop(0)`):** Khi hàng chờ đầy `50` đơn, mỗi lần gọi `pop(0)` lấy đơn đầu hàng, Python phải dịch chuyển toàn bộ `49` tham chiếu phía sau lên trước 1 vị trí. Với `200.000` lượt lấy đơn khi hàng luôn duy trì quanh mức đầy (`40–50` đơn), tổng số tham chiếu phải dịch là khoảng:
  * Với `40` đơn chờ liên tục (như kịch bản chạy thử): $199.960 \times 40 = 7.998.400$ lượt dịch tham chiếu.
  * Với hàng đầy `50` đơn: $200.000 \times 49 = 9.800.000$ lượt dịch tham chiếu (chưa kể chi phí cấp phát/co giãn bộ nhớ của `list` động).
* **Hàng chờ vòng (`KitchenQueue`):** Số tham chiếu phải dịch là **`0`**. Mỗi lượt `enqueue` và `dequeue` chỉ thực hiện phép chia lấy dư và gán trực tiếp theo chỉ số, chạy `200.000` lượt trên Python mất khoảng `0.38s` (`< 1s`), không cấp phát thêm bất kỳ ô nhớ nào.

**Mở rộng khi được cấp thêm bộ nhớ (như mảng động):**
Nếu sau này cho phép tăng gấp đôi sức chứa (`new_capacity = 2 * self._capacity`) khi đầy, không được sao chép thẳng `new_data[j] = self._data[j]` vì các phần tử có thể đang bị vắt ngang qua cuối mảng sang đầu mảng (`_front > 0`). Thay vào đó, phải chép theo đúng thứ tự logic của hàng chờ (`offset` từ `0` đến `_size - 1`):
```python
new_data = [None] * new_capacity
for offset in range(self._size):
    new_data[offset] = self._data[(self._front + offset) % self._capacity]
self._data = new_data
self._capacity = new_capacity
self._front = 0

