
# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
| ---------- | --------------------- | --------------- | ----------------- |
| 1          | ZM001                 | 1               | ZM002             |
| 2          | ZM002                 | 2               | ZM003             |
| 3          | ZM003                 | 3               | ZM004             |

Vòng lặp dừng khi current ở node nào? Node đó đã được đếm chưa?

Vòng lặp dừng khi `current` ở node **ZM004** (node cuối). Node ZM004 **chưa được đếm**: điều kiện sai `while current.next is not None` kiểm tra node kế tiếp, nên khi `current` là node cuối (có `next` là `None`) vòng lặp thoát ngay mà không tăng `total`. Vì vậy `count()` trả về **3** thay vì 4.

## 2. Điều kiện đúng của vòng while trong count

Phải kiểm tra chính `current` còn khác `None` hay không:

```python
while current is not None:
```

Như vậy mỗi node đều được đếm (kể cả node cuối), và khi đi hết danh sách `current` thành `None` thì dừng.

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

Với danh sách rỗng, `self.head` là `None` nên `current = self.head` cũng là `None`. Điều kiện sai `while current.next is not None` lập tức truy cập `current.next`, tức là gọi thuộc tính `.next` trên `None` → `AttributeError: 'NoneType' object has no attribute 'next'`.

Sau khi sửa thành `while current is not None:` thì **không còn lỗi**: điều kiện sai ngay từ đầu, vòng lặp không chạy, hàm trả về `0`.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

Trong `find` bản lỗi, biến bị dời đi chính là **`self.head`** — nó được dùng làm con trỏ duyệt (`self.head = self.head.next`) thay vì một biến tạm `current`. Vì thế mỗi lần duyệt, `head` bị đẩy về phía trước và danh sách bị "cụt" dần từ đầu.

Sau `find("ZM003")`, hàm trả về vị trí `2` và `head` đang trỏ tới node **ZM003** (node chứa mã "ZM003"), tức danh sách chỉ còn `ZM003 -> ZM004 -> None`.

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

Sau khi `head` bị dời qua ZM003, hai node ZM001 và ZM002 **không còn đi tới được** từ `head` nữa — chúng đã bị tách khỏi danh sách và coi như mất khỏi playlist. Trong Python, nếu không còn tham chiếu nào khác trỏ tới chúng thì chúng sẽ bị bộ thu gom rác (GC) thu hồi; nếu còn tham chiếu ở nơi khác thì đối tượng vẫn tồn tại trong bộ nhớ nhưng vẫn không thể duyệt tới từ `head`.

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

Vì `find("ZM003")` trước đó đã dời `head` tới node ZM003. Khi gọi `find("ZM999")`, danh sách chỉ còn 2 node (`ZM003`, `ZM004`), vòng lặp duyệt hết 2 node này, `position` tăng lên `2`, rồi hàm trả về `position` ở cuối vòng lặp → kết quả **2** (một "vị trí" vô nghĩa).

Khi không tìm thấy phải trả về **`None`**, đúng như mô tả trong đề bài.

## 7. Vòng lặp của find viết lại với biến current

```python
def find(self, code):
    position = 0
    current = self.head
    while current is not None:
        if current.value == code:
            return position
        current = current.next
        position += 1
    return None
```

Dùng biến tạm `current` để duyệt nên `self.head` (và cả `self.tail`) được giữ nguyên; danh sách không bị mất bài sau mỗi lần tìm.

## 8. Big-O thời gian của count và find, kèm lý do

Cả hai đều là **O(n)** với `n` là số bài trong danh sách:
- `count()` phải đi qua từng node đúng một lần để đếm → `n` bước.
- `find()` trong trường hợp xấu nhất (không tìm thấy hoặc tìm thấy ở cuối) cũng đi qua `n` node; trường hợp tốt nhất (bài ở đầu) là **O(1)**.

Bộ nhớ phụ của cả hai là **O(1)** vì chỉ dùng vài biến tạm (`total`, `position`, `current`), không tạo cấu trúc dữ liệu mới.
