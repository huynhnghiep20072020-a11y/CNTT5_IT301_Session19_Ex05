# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

`routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (chỉ số `0..5`), tìm `"TD-11"`.

| Vòng | `lo` | `hi` | `mid` | `routes[mid]` | Quyết định | Độ dài đoạn (`hi - lo + 1`, sau vòng) |
|---|---|---|---|---|---|---|
| 1 | `0` | `5` | `2` | `"Q1-07"` | `"Q1-07" < "TD-11"` -> `lo = 2` | `6 -> 4` (`[2..5]`) |
| 2 | `2` | `5` | `3` | `"Q3-02"` | `"Q3-02" < "TD-11"` -> `lo = 3` | `4 -> 3` (`[3..5]`) |
| 3 | `3` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` -> `lo = 4` | `3 -> 2` (`[4..5]`) |
| 4 | `4` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` -> `lo = 4` | `2 -> 2` (**không đổi!**) |
| 5 | `4` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` -> `lo = 4` | `2 -> 2` (**vòng lặp vô hạn**) |

## 2. Câu hỏi soát lỗi trả lời "không"

- **Câu hỏi soát lỗi trả lời "không"**: **Câu hỏi 3 — "Đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không?"**
- **Từ vòng nào**: bắt đầu từ **vòng 4** (khi đoạn còn hai phần tử `lo = 4, hi = 5`, phép chia làm tròn xuống cho `mid = (4 + 5) // 2 = 4 == lo`, nên gán `lo = mid` giữ nguyên `lo = 4`).
- **Dòng lệnh gây ra**: **dòng 10 (`lo = mid`)** — cần sửa thành `lo = mid + 1`.

## 3. Lỗi thứ hai (tra AA-00)

Chỉ sửa dòng 10 thành `lo = mid + 1` (vẫn giữ dòng 12 `hi = mid`), chạy tay `find_route(routes, "AA-00")`:

| Vòng | `lo` | `hi` | `mid` | `routes[mid]` | Quyết định | Độ dài đoạn sau vòng |
|---|---|---|---|---|---|---|
| 1 | `0` | `5` | `2` | `"Q1-07"` | `"Q1-07" > "AA-00"` -> `hi = 2` | `3` (`[0..2]`) |
| 2 | `0` | `2` | `1` | `"Q1-01"` | `"Q1-01" > "AA-00"` -> `hi = 1` | `2` (`[0..1]`) |
| 3 | `0` | `1` | `0` | `"BT-02"` | `"BT-02" > "AA-00"` -> `hi = 0` | `1` (`[0..0]`) |
| 4 | `0` | `0` | `0` | `"BT-02"` | `"BT-02" > "AA-00"` -> `hi = 0` | `1` (**không đổi!**) |
| 5 | `0` | `0` | `0` | `"BT-02"` | `"BT-02" > "AA-00"` -> `hi = 0` | `1` (**vòng lặp vô hạn**) |

- **Kết luận**: hàm **vẫn không dừng** khi tra `"AA-00"`.
- **Lỗi thứ hai**: **dòng 12 (`hi = mid`)** — khi đoạn còn 1 phần tử (`lo == hi == mid`) mà `routes[mid] > route`, gán `hi = mid` làm `hi` đứng yên. Cần sửa thành `hi = mid - 1`.

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

Cả ba mã này đều có trong list và đều gặp điều kiện `routes[mid] == route` (thoát bằng `return mid`) trước khi rơi vào trạng thái kẹt biên:
- **`Q1-07` (chỉ số 2)**: vòng 1 tính `mid = (0 + 5) // 2 = 2`, khớp ngay `routes[2] == "Q1-07"` và trả về `2`, không đi qua dòng 10 hay 12.
- **`Q1-01` (chỉ số 1)**: vòng 1 `mid = 2 -> hi = 2` (đoạn giảm từ 6 xuống 3); vòng 2 `mid = (0 + 2) // 2 = 1`, khớp ngay `routes[1]` và trả về `1`.
- **`BT-02` (chỉ số 0)**: vòng 1 `mid = 2 -> hi = 2`; vòng 2 `mid = 1 -> hi = 1`; vòng 3 `mid = (0 + 1) // 2 = 0`, khớp ngay `routes[0]` và trả về `0` (trước khi `lo == hi == 0` với giá trị nhỏ hơn `BT-02`).

## 5. Vì sao hàm sau khi sửa luôn dừng

Khi vào vòng lặp `while lo <= hi:`, ta có $lo \le hi$, nên độ dài đoạn đang xét là $L = hi - lo + 1 \ge 1$ và $lo \le mid \le hi$ (với `mid = (lo + hi) // 2`).
Nếu chưa tìm thấy tại `mid`, hàm bắt buộc đi vào một trong hai nhánh:
- Nhánh `routes[mid] < route`: đặt $lo' = mid + 1 \ge lo + 1$ và giữ nguyên $hi' = hi$, nên độ dài mới là $L' = hi - mid \le hi - lo = L - 1$.
- Nhánh `routes[mid] > route`: đặt $hi' = mid - 1 \le hi - 1$ và giữ nguyên $lo' = lo$, nên độ dài mới là $L' = mid - lo \le hi - lo = L - 1$.

Do độ dài đoạn $L$ là số nguyên dương và **giảm nghiêm ngặt ít nhất 1 sau mỗi vòng lặp** (thực tế giảm ít nhất một nửa), chỉ sau hữu hạn vòng lặp ta sẽ có $lo > hi$ ($L \le 0$) và vòng `while` chắc chắn kết thúc.

## 6. Số vòng nhiều nhất với 500 tuyến

Với list `500` tuyến, số vòng lặp nhiều nhất là **`9` vòng**.
- **Giải thích**: mỗi vòng chưa tìm thấy sẽ loại bỏ phần tử `mid` và ít nhất một nửa đoạn đang xét, nên kích thước tối đa còn lại sau từng vòng là:
  `500 -> 250 -> 125 -> 62 -> 31 -> 15 -> 7 -> 3 -> 1 -> 0`.
- Hoặc theo công thức $\lfloor \log_2(500) \rfloor + 1 = 8 + 1 = 9$ (vì $2^8 = 256 \le 500 < 512 = 2^9$).

## 7. Độ phức tạp

Gọi `n` là số tuyến trong `routes`:
- **Thời gian**: **$O(\log n)$** trong trường hợp xấu nhất và trung bình (tốt nhất $O(1)$ nếu khớp ngay ở `mid` đầu tiên).
- **Bộ nhớ phụ**: **$O(1)$** (chỉ dùng ba biến nguyên `lo`, `hi`, `mid`, không tạo list phụ hay đệ quy).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `find_route([], "Q1-01")` | `None` | `None` (Đạt) |
| Một tuyến (nhỏ hơn & lớn hơn): `find_route(["Q1-01"], "AA-00")` và `find_route(["Q1-01"], "ZZ-99")` | `None` và `None` | `None` và `None` (Đạt) |
| Hai tuyến (tìm từng tuyến): `find_route(["Q1-01", "Q1-07"], "Q1-01")` và `find_route(["Q1-01", "Q1-07"], "Q1-07")` | `0` và `1` | `0` và `1` (Đạt) |
| Tuyến đầu: `find_route(ROUTES, "BT-02")` | `0` | `0` (Đạt) |
| Tuyến cuối: `find_route(ROUTES, "TD-11")` | `5` | `5` (Đạt) |
| Mã không có (ở giữa & nhỏ hơn mọi mã): `find_route(ROUTES, "Q2-04")` và `find_route(ROUTES, "AA-00")` | `None` và `None` | `None` và `None` (Đạt) |
