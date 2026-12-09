# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Mỗi lần `push` tạo nút mới trỏ tới head cũ, rồi gán head = nút mới. Sau `push("PX01")`, `push("PX02")`, `push("PX03")`:

```
head
 │
 ▼
[PX03 | •]──►[PX02 | •]──►[PX01 | None]
```

`_size = 3`.

**Sau lần `pop` đầu tiên của mã hiện tại:** `pop` chỉ đọc `self.head.value` rồi trả về. Nó không gán lại `self.head` và không giảm `_size`. Vì vậy `head` **vẫn trỏ tới nút PX03**, chuỗi nút giữ nguyên, `_size` vẫn là 3.

**Vì sao lần `pop` sau vẫn ra PX03:** trạng thái của chồng không đổi sau mỗi lần `pop`, nên lần nào cũng đọc đúng nút đó. `pop` hiện tại thực chất chỉ là `peek`. Hệ quả:

- Ba lần "Xử lý" đều ra PX03; PX02, PX01 không bao giờ tới lượt.
- `size()` trả `_size` mà không ai giảm nên luôn là 3.
- `is_empty()` kiểm tra `head is None`, mà head không bao giờ về `None`, nên luôn `False`.

## 2. Sửa pop; thứ tự các dòng

Thêm hai dòng **sau** dòng đọc giá trị và **trước** `return`:

```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    value = self.head.value      # 1. đọc giá trị phiếu trên cùng
    self.head = self.head.next   # 2. chuyển head sang nút thứ hai
    self._size -= 1              # 3. giảm số phiếu
    return value                 # 4. trả mã phiếu
```

Dòng 2 và 3 đổi chỗ cho nhau được, nhưng cả hai phải nằm trước `return` (code sau `return` không bao giờ chạy).

**Nếu đổi thứ tự "đọc giá trị" và "chuyển head":**

```python
self.head = self.head.next
value = self.head.value   # SAI
```

- Giá trị đọc được là của **nút thứ hai** (PX02), không phải phiếu trên cùng. Phiếu PX03 bị bỏ khỏi chồng mà **không ai nhận được mã**: mất phiếu, đơn đó không bao giờ xuất kho.
- Khi chồng chỉ còn 1 phiếu, sau khi chuyển thì `self.head` là `None`, nên `self.head.value` gây `AttributeError: 'NoneType' object has no attribute 'value'`. Màn hình quầy bị crash thay vì trả phiếu cuối.

Nếu muốn chuyển head trước thì phải giữ tham chiếu tới nút cũ: `old = self.head; self.head = old.next; return old.value`. Cách này tương đương cách đã sửa.

## 3. Nút PX03 cũ sau khi sửa

Sau `pop` đầu tiên:

```
          (không ai trỏ tới)
          [PX03 | •]──┐
                      ▼
head ──────────────►[PX02 | •]──►[PX01 | None]
```

- `head` giờ trỏ tới PX02. Nút PX03 **không còn được tham chiếu từ đâu cả**: không phải `head`, cũng không phải `next` của nút nào (nút PX03 là nút đầu, không có nút nào đứng trước nó). Biến cục bộ `value` chỉ giữ chuỗi `"PX03"`, không giữ nút; mà biến đó cũng mất khi hàm kết thúc.
- Việc nút PX03 vẫn có `next` trỏ tới PX02 không quan trọng: tham chiếu đi **ra** từ một nút không giữ nút đó sống, chỉ tham chiếu đi **vào** mới giữ.
- CPython dùng **đếm tham chiếu** (reference counting): số tham chiếu tới nút PX03 về 0 nên nó được **giải phóng ngay**. Khi đó tham chiếu của nó tới nút PX02 cũng bị bỏ (PX02 vẫn sống vì `head` đang trỏ tới). Chuỗi `"PX03"` vẫn còn chừng nào phía gọi còn giữ nó. Không cần, và cũng không nên, xoá tay; bộ gom rác dò vòng (`gc`) chỉ cần khi có tham chiếu vòng, ở đây không có.

## 4. peek trả None

**Sai đặc tả:** đặc tả nói rõ chồng rỗng thì `pop()` **và** `peek()` đều báo `IndexError("ngăn xếp rỗng")`. Trả `None` làm hai phương thức xử lý trường hợp rỗng khác nhau, và người gọi không thể dùng `try/except IndexError` như kịch bản kiểm tra (dòng `Xem chồng rỗng:` sẽ in `None` thay vì `ngăn xếp rỗng`).

Ngoài ra, `None` là một giá trị "hợp lệ" về mặt kiểu: nó lặng lẽ đi tiếp vào code phía sau thay vì dừng lại ngay tại chỗ sai. Lỗi bị đẩy ra xa nơi phát sinh nên khó tìm.

**Tình huống ở màn hình quầy:**

- Màn hình hiển thị `"Phiếu tiếp theo: " + str(slips.peek())` thì in ra **"Phiếu tiếp theo: None"**. Nhân viên tưởng có một phiếu mã "None", đi tìm phiếu không tồn tại, trưởng ca không biết chồng đã hết để kết thúc ca.
- Code tra cứu đơn kiểu `orders[slips.peek()]` hay `slips.peek().startswith("PX")` sẽ ném `KeyError`/`AttributeError` ở một chỗ khác hẳn, thông báo không liên quan gì tới "chồng rỗng".
- Nếu ai đó lỡ `push(None)` (ví dụ máy in đọc lỗi mã phiếu) thì `peek()` trả `None` cũng không phân biệt được "chồng rỗng" với "trên cùng là phiếu lỗi".

## 5. Big-O; vì sao cần _size

| Thao tác | Big-O | Lý do |
|---|---|---|
| `push` | O(1) | Tạo 1 nút, gán lại `head`, tăng `_size` |
| `pop` | O(1) | Đọc `head.value`, gán `head = head.next`, giảm `_size` |
| `peek` | O(1) | Đọc `head.value` |
| `size` | O(1) | Trả biến `_size` |
| `is_empty` | O(1) | So sánh `head is None` |

**Vì sao cần `_size`:** chuỗi nút không biết độ dài của nó. Muốn đếm phải đi từ `head` theo `next` tới `None`, tốn **O(n)** mỗi lần gọi. Màn hình quầy gọi `size()` liên tục để hiển thị số phiếu còn lại, nên đếm lại mỗi lần là phí. Duy trì `_size` (+1 khi `push`, −1 khi `pop`) đưa `size()` về O(1), chỉ tốn một số nguyên.

Cái giá: `_size` là dữ liệu dư, **phải được cập nhật đúng ở mọi chỗ thay đổi chuỗi**. Lỗi ban đầu cho thấy điều đó: `pop` quên `_size -= 1` nên màn hình luôn báo 3 phiếu.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| **Chồng 1 phiếu:** `push("PX01")`; `pop()`; rồi `is_empty()`, `size()` | `pop()` trả `"PX01"`; `is_empty()` là `True`; `size()` là `0` | `"PX01"`, `True`, `0`: **đạt** |
| **Pop trên chồng rỗng:** `SlipStack()`; `pop()` | `IndexError("ngăn xếp rỗng")`; `size()` vẫn là `0` (không bị âm) | Báo `IndexError: ngăn xếp rỗng`, `size()` là `0`: **đạt** |
| **Push sau khi pop hết:** `push("A")`, `push("B")`; `pop()`, `pop()`; `push("X")`; `peek()`, `size()`, `pop()`, `is_empty()` | `peek()` là `"X"`; `size()` là `1`; `pop()` là `"X"`; `is_empty()` là `True` | `"X"`, `1`, `"X"`, `True`: **đạt** |
| **Peek hai lần liên tiếp:** `push("PX01")`, `push("PX02")`; `peek()`, `peek()`; rồi `size()` | Cả hai lần `peek()` đều trả `"PX02"`; `size()` vẫn là `2` (peek không lấy phiếu) | `"PX02"`, `"PX02"`, `2`: **đạt** |
| *(Kịch bản đề bài)* PX01, PX02, PX03 | 3 dòng đúng như mục 1 của đề | In đúng 3 dòng: **đạt** |

Kết quả chạy `python chong_phieu.py` sau khi sửa:

```
Xử lý: PX03 PX02 | còn 1 phiếu, trên cùng: PX01
Xử lý: PX01 | rỗng: True | còn 0 phiếu
Xem chồng rỗng: ngăn xếp rỗng
```

`pytest -q`: **4 passed**.

## 7. So sánh SlipStack (chuỗi nút) với ArrayStack (list, đỉnh ở cuối)

| Tiêu chí | `SlipStack` (chuỗi nút, đỉnh ở head) | `ArrayStack` (list Python, đỉnh ở cuối) |
|---|---|---|
| `push` | O(1) luôn luôn | O(1) **khấu hao** (`append`); thỉnh thoảng O(n) khi list phải cấp phát lại và chép mảng |
| `pop` | O(1) luôn luôn | O(1) (`list.pop()` ở cuối) |
| `peek` | O(1) | O(1) (`data[-1]`) |
| `size` | O(1) nhờ `_size` | O(1) (`len(data)`, list tự lưu độ dài) |
| Bộ nhớ thêm | **Mỗi phiếu một đối tượng `Node`**: phần đầu đối tượng + `__dict__` + 2 tham chiếu (`value`, `next`). Khoảng vài chục tới hơn 100 byte mỗi phiếu (có thể giảm bằng `__slots__`) | **1 con trỏ (8 byte) mỗi phiếu** trong mảng liên tục, cộng phần dư cấp sẵn (list cấp thừa khoảng 12,5% để `append` nhanh) |
| Cấp phát | Mỗi `push` một lần cấp phát nhỏ; giải phóng ngay khi `pop` | Cấp theo khối; khi nhiều phiếu bị `pop` thì list có thể giữ lại dung lượng thừa |
| Truy cập theo vị trí | O(n) (phải duyệt) | O(1) (`data[i]`) |

**Kết luận:** về Big-O cả hai đều O(1) cho các thao tác ngăn xếp. `SlipStack` có O(1) **trong trường hợp xấu nhất** (không có bước chép lại mảng) nhưng tốn bộ nhớ hơn đáng kể cho mỗi phiếu và kém thân thiện với bộ nhớ đệm CPU. `ArrayStack` gọn và thường nhanh hơn trên thực tế, đổi lại có những lần `push` thỉnh thoảng tốn O(n). Với vài chục tới vài nghìn phiếu ở một quầy, cả hai đều đủ dùng; yêu cầu của bài là giữ cách cài bằng chuỗi nút và không dùng list.
