# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

Trên mã hiện tại (`return code[0] + reverse_code(code[1:])`):

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| `reverse_code("ABC")` | `"A" + reverse_code("BC")` | `"A" + "BC" = "ABC"` |
| `reverse_code("BC")` | `"B" + reverse_code("C")` | `"B" + "C" = "BC"` |
| `reverse_code("C")` | `"C" + reverse_code("")` | `"C" + "" = "C"` |
| `reverse_code("")` | (trường hợp cơ sở) | `""` |

- **Vì sao kết quả không đổi:** Ký tự đầu `code[0]` bị đặt ở **trước** kết quả đảo của phần còn lại `code[1:]`, nên các ký tự được ghép lại theo đúng thứ tự ban đầu (`"A" + "B" + "C" + "" = "ABC"`).
- **Cách sửa phần ghép:** Đặt `code[0]` vào **cuối**:

```python
return reverse_code(code[1:]) + code[0]
```

## 2. Chạy tay is_symmetric("7887")

Trên mã hiện tại (`if len(code) == 1: return True`):

| Lời gọi | Chuỗi | Ghi chú |
|---|---|---|
| 1 | `"7887"` | `len = 4 != 1`; `'7' == '7'` nên gọi `is_symmetric("88")` |
| 2 | `"88"` | `len = 2 != 1`; `'8' == '8'` nên gọi `is_symmetric("")` |
| 3 | `""` | `len = 0 != 1`; bỏ qua cơ sở rồi chạy `code[0] != code[-1]` -> **gây lỗi `IndexError: string index out of range`** |

- **Vì sao gây `IndexError`:** Mỗi bước cắt hai đầu `code[1:-1]` làm độ dài chuỗi giảm đi `2`. Chuỗi độ dài chẵn (`4 -> 2 -> 0`) rút về chuỗi rỗng `""`, nhưng trường hợp cơ sở cũ chỉ kiểm tra `len(code) == 1` nên bỏ sót `""`, dẫn đến truy cập `code[0]` trên chuỗi rỗng.

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

- `"121"` có độ dài lẻ (`3`): sau khi so `'1' == '1'`, lời gọi tiếp theo nhận `"2"` có `len == 1`, khớp đúng điều kiện `len(code) == 1` và trả về `True` trước khi có thể rơi xuống `""`.
- Thử thêm mã độ dài lẻ không đối xứng: `"12345"` (khác ngay hai đầu `'1' != '5'` -> trả về `False`) và `"12341"` (lần 1 `'1' == '1'`, lần 2 với `"234"` có `'2' != '4'` -> trả về `False`).

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

Sửa trường hợp cơ sở thành `len(code) <= 1` để bao phủ cả chuỗi 1 ký tự lẫn chuỗi rỗng:

```python
if len(code) <= 1:
    return True
```

Kiểm tra lại:
- `is_symmetric("")`: `len("") == 0 <= 1` -> `True`.
- `is_symmetric("11")`: `'1' == '1'` -> gọi `is_symmetric("")` -> `len("") <= 1` -> `True`.
- `is_symmetric("12")`: `'1' != '2'` -> `False`.

## 5. Ba câu hỏi kiểm tra sau khi sửa

- **`reverse_code(code)`:**
  1. *Trường hợp cơ sở trả đúng chưa?* Đúng (`""` đảo ngược là `""`).
  2. *Ghép từ bài toán nhỏ hơn đúng chưa?* Đúng (`reverse_code(code[1:])` đảo đúng phần đuôi, nối thêm `code[0]` vào cuối sẽ đưa ký tự đầu về vị trí cuối).
  3. *Mỗi lần gọi có tiến về cơ sở không?* Đúng (`code[1:]` ngắn hơn `code` 1 ký tự nên luôn rút dần về `""`).
- **`is_symmetric(code)`:**
  1. *Trường hợp cơ sở trả đúng chưa?* Đúng (chuỗi độ dài `0` hoặc `1` đều đối xứng -> `True`).
  2. *Ghép từ bài toán nhỏ hơn đúng chưa?* Đúng (hai đầu khác nhau trả về `False`; hai đầu bằng nhau thì tính đối xứng phụ thuộc vào phần giữa `code[1:-1]`).
  3. *Mỗi lần gọi có tiến về cơ sở không?* Đúng (`code[1:-1]` giảm độ dài đi `2`, nên chuỗi lẻ về `1`, chuỗi chẵn về `0`).

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

- `reverse_code(code)` với mã dài `k` ký tự: tổng cộng **`k + 1` lời gọi** (gồm lời gọi đầu và `k` lần gọi đệ quy đến `""`).
- `is_symmetric(code)` với mã dài `k` ký tự:
  - Tốt nhất: `1` lời gọi (hai đầu khác nhau ngay).
  - Xấu nhất (mã đối xứng): **`k // 2 + 1` lời gọi** (tức `k // 2` lần gọi đệ quy vì mỗi lần giảm 2 ký tự).
- **Nếu mã dài 5.000 ký tự:** Giới hạn độ sâu đệ quy mặc định của Python khoảng `1.000` (`sys.getrecursionlimit()`). Cả `reverse_code` (~`5.001` tầng) và `is_symmetric` khi đối xứng (~`2.501` tầng) đều vượt giới hạn này và gặp lỗi `RecursionError`. (Với quy định mã tối đa 20 ký tự thì chạy an toàn; nếu dữ liệu dài hàng nghìn ký tự cần chuyển sang vòng lặp.)

## 7. Bốn bộ dữ liệu thử cho is_symmetric

| Loại trường hợp | Dữ liệu thử | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã đối xứng độ dài lẻ | `"12321"` | `True` | `True` |
| Mã đối xứng độ dài chẵn | `"7887"` | `True` | `True` |
| Mã không đối xứng chỉ khác ở giữa | `"129821"` | `False` | `False` |
| Mã rỗng | `""` | `True` | `True` |
