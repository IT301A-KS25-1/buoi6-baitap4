# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của make_board(3) (mã hiện tại)

Code cũ:

```python
return [[]] * days
```

Khi gọi `make_board(3)`, list ngoài có 3 ô nhưng cả 3 ô cùng tham chiếu đến một list con.

Sơ đồ:

```text
board
  |
  +---- [0] ----+
  |             |
  +---- [1] ----+----> []
  |             |
  +---- [2] ----+
```

Kiểm chứng:

```python
board = make_board(3)
print(board[0] is board[1])
```

Kết quả:

```text
True
```

## 2. make_board sau khi sửa; kiểm chứng bằng is

Code sau khi sửa:

```python
def make_board(days):
    return [[] for _ in range(days)]
```

Mỗi ngày được tạo thành một list riêng.

Kiểm chứng:

```python
board = make_board(3)
print(board[0] is board[1])
print(board[0] is board[2])
print(board[1] is board[2])
```

Kết quả:

```text
False
False
False
```

## 3. Chạy tay remove_absent

Dữ liệu đầu vào:

```python
drivers = ["An", "Bình", "Chi", "Dũng", "Em"]
absent = ["Bình", "Chi"]
```

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt |
|---|---|---|---|
| 1 | 0 | An | ['An', 'Bình', 'Chi', 'Dũng', 'Em'] |
| 2 | 1 | Bình | ['An', 'Chi', 'Dũng', 'Em'] |
| 3 | 2 | Dũng | ['An', 'Chi', 'Dũng', 'Em'] |
| 4 | 3 | Em | ['An', 'Chi', 'Dũng', 'Em'] |

**Vì sao Chi bị bỏ qua:**

Khi xóa Bình ở vị trí 1, Chi được dịch từ vị trí 2 sang vị trí 1. Vòng lặp tiếp tục chuyển sang vị trí 2 nên xét Dũng, khiến Chi bị bỏ qua.

## 4. Danh sách có tên trùng

Dữ liệu:

```python
drivers = ["An", "An", "Bình", "An"]
absent = ["An"]
```

Kết quả của code cũ:

```python
["An", "Bình"]
```

Nguyên nhân: Khi xóa một An, An tiếp theo dịch sang vị trí vừa xóa nhưng vòng lặp vẫn chuyển sang phần tử kế tiếp nên bị bỏ qua.

## 5. remove_absent sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

Code sau khi sửa:

```python
def remove_absent(drivers, absent):
    remaining = [name for name in drivers if name not in absent]
    drivers[:] = remaining
```

Giải thích:
- List comprehension lọc ra những tài xế không có trong danh sách vắng.
- `drivers[:] = remaining` cập nhật trực tiếp list ban đầu.
- Giữ nguyên thứ tự tài xế còn trực.

Kiểm chứng:

```python
drivers = ["An", "Bình", "Chi", "Dũng", "Em"]
same = drivers

print(drivers is same)

remove_absent(drivers, ["Bình", "Chi"])

print(drivers)
print(drivers is same)
```

Kết quả:

```text
True
['An', 'Dũng', 'Em']
True
```

**Độ phức tạp Big-O:**

Gọi n là số tài xế trong `drivers`, m là số tên trong `absent`.

- Duyệt danh sách drivers: O(n).
- Kiểm tra tên trong absent: O(m) cho mỗi phần tử.
- Cập nhật list ban đầu: O(n).

Độ phức tạp thời gian: **O(n × m)**.

Độ phức tạp không gian: **O(n)** do tạo list `remaining`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `drivers = ["An", "Bình", "Chi", "Dũng", "Em"]`, `absent = ["Bình", "Chi"]` | `["An", "Dũng", "Em"]` | Đúng |
| `drivers = ["An", "An", "Bình", "An"]`, `absent = ["An"]` | `["Bình"]` | Đúng |
| `drivers = ["An", "Bình", "Chi"]`, `absent = []` | `["An", "Bình", "Chi"]` | Đúng |
| `drivers = ["An", "Bình", "Chi"]`, `absent = ["An", "Bình", "Chi"]` | `[]` | Đúng |
