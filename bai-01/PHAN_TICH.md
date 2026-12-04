# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem lịch sử & điểm) | Không cần nhập thêm | Từng hóa đơn kèm STT (`1. 45.000đ`) và `Điểm: <p> - Hạng: <hạng>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| 2 (Thêm hóa đơn) | `amount_text: str` | `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | - Hóa đơn dưới `10.000đ` (trong `1.000..9.999`): được `0` điểm; `10.000đ`: `1` điểm<br>- Ngoài `1.000..5.000.000` hoặc không phải số nguyên (`500`, `5000001`, `12.5`, `-1000`, `abc`, rỗng): `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`, lịch sử giữ nguyên |
| 3 (Đếm hóa đơn lớn) | `raw: str` (ngưỡng đồng) | `Có <k> hóa đơn từ <ngưỡng> trở lên.` (bằng ngưỡng cũng tính) | - Lịch sử rỗng: `Có 0 hóa đơn từ <ngưỡng> trở lên.`<br>- Ngưỡng không phải số nguyên dương (`0`, `-1`, `abc`, rỗng): `Lỗi: Ngưỡng phải là số nguyên dương` |
| 4 (Hóa đơn lớn nhất) | Không cần nhập thêm | `Hóa đơn lớn nhất: <tiền>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| Menu | `choice: str` (`"1"`–`"5"`) | Chạy chức năng tương ứng; `"5"` in `Cảm ơn quý khách. Hẹn gặp lại!` và thoát | Nhập ngoài `"1"`–`"5"`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
KHỞI TẠO bills = make_bills()
LẶP VÔ HẠN:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    NẾU choice == "1":
        Gọi show_history(bills) (rỗng in "Chưa có hóa đơn nào.", ngược lại in từng hóa đơn, điểm và hạng)
    NGƯỢC LẠI NẾU choice == "2":
        Nhập amount_text -> gọi add_bill(bills, amount_text) trong try/except ValueError
    NGƯỢC LẠI NẾU choice == "3":
        Gọi count_menu(bills) (kiểm tra ngưỡng nguyên dương, gọi count_big và in kết quả)
    NGƯỢC LẠI NẾU choice == "4":
        Gọi best = largest(bills) -> None thì in "Chưa có hóa đơn nào.", ngược lại in số tiền
    NGƯỢC LẠI NẾU choice == "5":
        In "Cảm ơn quý khách. Hẹn gặp lại!" và thoát vòng lặp
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points(bills)` | `bills == []` → trả về `0` | `(bills[0] // 10000) + total_points(bills[1:])` | Mỗi lần gọi cắt bỏ phần tử đầu nên độ dài list giảm `1`, chắc chắn về `[]`. |
| `count_big(bills, threshold)` | `bills == []` → trả về `0` | `(1 nếu bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Mỗi lần gọi độ dài list giảm `1`, chắc chắn về `[]`. |
| `largest(bills)` | `bills == []` → `None`; `len(bills) == 1` → `bills[0]` | `rest = largest(bills[1:])`, trả về số lớn hơn giữa `bills[0]` và `rest` | Mỗi lần gọi độ dài list giảm `1`, chắc chắn đạt độ dài `1` (hoặc `0` nếu rỗng ban đầu). |

**Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:**
```text
total_points([45000, 120000, 59000])
  -> 4 + total_points([120000, 59000])
       -> 12 + total_points([59000])
             -> 5 + total_points([])
                  -> 0
Quay lên: 5 + 0 = 5 -> 12 + 5 = 17 -> 4 + 17 = 21
```

## 4. Hội viên có 5.000 hóa đơn

- **Chuyện gì xảy ra:** Chương trình sẽ bị dừng đột ngột và báo lỗi **`RecursionError: maximum recursion depth exceeded`**.
- **Vì sao:** Python giới hạn độ sâu ngăn xếp đệ quy mặc định là `1.000` tầng. Cả ba hàm đều gọi đệ quy sâu bằng đúng độ dài danh sách (`5.000` tầng > `1.000` tầng) nên vượt quá giới hạn ngăn xếp (đồng thời việc cắt `bills[1:]` ở mỗi tầng cũng sao chép $O(n^2)$ phần tử). Với dữ liệu lớn như vậy trong thực tế nên chuyển sang dùng vòng lặp $O(n)$ thời gian, $O(1)$ bộ nhớ ngăn xếp.
