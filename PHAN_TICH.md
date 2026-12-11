
# PHÂN TÍCH BÀI 7: HÀNG CHỜ TỔNG ĐÀI TIKI

## 1. Phân tích lỗi mã nguồn hiện tại

Ban đầu:
- waiting: []

Thêm YC01:
- waiting: [YC01]

Thêm YC02:
- waiting: [YC01, YC02]

Thêm YC03:
- waiting: [YC01, YC02, YC03]

Thêm yêu cầu gấp GAP1:
- waiting: [YC01, YC02, YC03, GAP1]

Phục vụ lần 1:
- Phục vụ: GAP1
- waiting: [YC01, YC02, YC03]

Phục vụ lần 2:
- Phục vụ: YC03
- waiting: [YC01, YC02]

Phục vụ lần 3:
- Phục vụ: YC02
- waiting: [YC01]

Thêm YC04:
- waiting: [YC01, YC04]

Phục vụ lần 4:
- Phục vụ: YC04
- waiting: [YC01]

Phục vụ lần 5:
- Phục vụ: YC01
- waiting: []

Phục vụ lần 6:
- Gây lỗi IndexError vì hàng chờ đã rỗng.

### Giải thích lỗi

Hàng chờ đang hoạt động như Stack (LIFO) vì sử dụng append() và pop().

GAP1 được phục vụ đầu tiên vì được thêm cuối cùng và pop() lấy phần tử cuối.

Nếu thêm yêu cầu thường sau GAP1, yêu cầu thường đó sẽ được phục vụ trước GAP1. Điều này sai đặc tả.

## 2. Cách sửa lỗi

### Sửa add_urgent()

Sử dụng appendleft() để đưa yêu cầu gấp lên đầu hàng.

```python
def add_urgent(self, code):
    self.waiting.appendleft(code)
```

Nếu thêm G1 rồi G2 thì G2 được phục vụ trước vì G2 nằm ở đầu hàng. Điều này đúng đặc tả.

### Sửa serve()

Sử dụng popleft() để lấy yêu cầu ở đầu hàng và kiểm tra hàng rỗng trước khi lấy.

```python
def serve(self):
    if not self.waiting:
        return None

    code = self.waiting.popleft()
    self.recent.appendleft(code)
    return code
```

Khi hàng rỗng, serve() trả về None và không thêm None vào recent vì không có yêu cầu nào được phục vụ.

## 3. Phân tích recent

recent sử dụng deque(maxlen=3) và appendleft().

Khi đủ 3 phần tử, phần tử cũ nhất nằm bên phải sẽ tự động bị loại bỏ khi thêm phần tử mới.

Ví dụ:
- Ban đầu: [YC01, YC02, YC03]
- Thêm YC04: [YC04, YC01, YC02]

Nếu đổi appendleft() thành append(), phần tử mới nhất sẽ nằm bên phải. Khi đó recent_list() cần dùng reversed():

```python
def recent_list(self):
    return list(reversed(self.recent))
```

## 4. Bốn bộ dữ liệu kiểm thử

### Test 1: Hàng chờ rỗng

Dữ liệu:
- Khởi tạo SupportDesk.
- Gọi serve().

Kết quả mong đợi:
- serve() trả về None.
- recent_list() trả về [].
- Không xảy ra lỗi.

### Test 2: Chỉ có yêu cầu gấp

Dữ liệu:
- add_urgent("G1")
- add_urgent("G2")
- Gọi serve() hai lần.

Kết quả mong đợi:
- Lần 1: G2
- Lần 2: G1
- recent_list(): [G1, G2]

### Test 3: Phục vụ 5 lượt rồi xem gần nhất

Dữ liệu:
- Thêm A, B, C, D, E.
- Phục vụ 5 lần.

Kết quả mong đợi:
- Thứ tự phục vụ: A, B, C, D, E.
- recent_list(): [E, D, C]

### Test 4: Xen kẽ thêm và phục vụ

Dữ liệu:
- Thêm A, B.
- Phục vụ một lần.
- Thêm yêu cầu gấp G.
- Thêm C.
- Phục vụ ba lần.

Kết quả mong đợi:
- Thứ tự phục vụ: A, G, B, C.
- recent_list(): [C, B, G]

## 5. Phân tích độ phức tạp Big-O

| Phương thức | Big-O | Giải thích |
|---|---|---|
| add() | O(1) | append() thêm cuối deque |
| add_urgent() | O(1) | appendleft() thêm đầu deque |
| serve() | O(1) | popleft() lấy đầu deque |
| recent_list() | O(1) | Chỉ lấy tối đa 3 phần tử |

Các thao tác thêm và lấy phần tử ở hai đầu deque đều có độ phức tạp O(1).

## 6. Kết luận

Đã sửa ba lỗi:
- add_urgent() sử dụng appendleft().
- serve() sử dụng popleft().
- serve() kiểm tra hàng rỗng trước khi lấy phần tử.

Chương trình sử dụng deque đúng nguyên tắc FIFO, ưu tiên yêu cầu gấp và lưu lại 3 yêu cầu được phục vụ gần nhất.
