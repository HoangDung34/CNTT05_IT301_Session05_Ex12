# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | `orders`: `list[tuple[str, str]]` | `int`: số đơn đã xóa | Trả về `0` nếu không có đơn hủy; trả về `n` nếu hủy hết (list thành `[]`). |
| `keep_last` | `orders`: `list[tuple[str, str]]`, `k`: `int` | `int`: số đơn cũ đã bỏ | Nếu `k <= 0`: dọn sạch list thành `[]`, trả về `n`. Nếu `k >= len(orders)`: giữ nguyên list, trả về `0`. |
| `cleanup_message` | `orders`: `list`, `k`: `int` | `str`: chuỗi thông báo kết quả | Xử lý đúng định dạng thông báo cả khi số đơn hủy/bỏ bằng `0` hoặc bằng tổng số đơn. |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

- Bỏ sót phần tử: Khi xóa một phần tử, các phần tử phía sau dịch sang trái. Vòng lặp vẫn tăng i nên bỏ qua phần tử kế tiếp
- Độ phức tạp: Mỗi lần xóa có thể phải dịch chuyển nhiều phần tử. Trường hợp xấu nhất, tổng số lần dịch chuyển là O(n²)

## 3. Cách dọn một lượt; chạy tay ví dụ

Sử dụng kỹ thuật Two Pointers (Hai con trỏ):
`read_idx`: duyệt từ 0 đến n-1
`write_idx`: chỉ số để ghi lại đơn hợp lệ (bắt đầu từ 0).
Quy trình: Duyệt `read_idx`, nếu đơn không bị hủy thì gán `orders[write_idx] = orders[read_idx]` rồi `write_idx += 1`.
Cắt đuôi: Cắt bỏ phần thừa từ `write_idx` đến cuối bằng `del orders[write_idx:]`.

### Chạy tay ví dụ: `[('GF1', 'DONE'), ('GF2', 'CANCELLED'), ('GF3', 'CANCELLED'), ('GF4', 'DONE')]`

| Bước | Chỉ số đọc (`read_idx`) | Chỉ số ghi (`write_idx`) | Trạng thái List |
|---|---|---|---|
| 1 | 0 (`GF1`, DONE) | 0 -> 1 | `[('GF1', 'DONE'), ...]` |
| 2 | 1 (`GF2`, CANCELLED) | 1 (giữ nguyên) | Bỏ qua |
| 3 | 2 (`GF3`, CANCELLED) | 1 (giữ nguyên) | Bỏ qua |
| 4 | 3 (`GF4`, DONE) | 1 -> 2 | `[('GF1', 'DONE'), ('GF4', 'DONE'), ...]` |
| Cắt đuôi | `del orders[2:]` | - | `[('GF1', 'DONE'), ('GF4', 'DONE')]` |

## 4. Giải đáp các câu hỏi thiết kế

-`keep_last` có bị ghi đè không?** Không. Vì chỉ giữ k đơn cuối nên khoảng dời là dịch sang trái (`write_idx < read_idx`), các đơn chưa được dời luôn nằm ở chỉ số lớn hơn chỉ số sắp ghi.
-Đề xuất `orders = [o for ...]` có sửa tại chỗ không? Không. Phép gán `orders = [...]` tạo một đối tượng list mới trong bộ nhớ và trỏ biến cục bộ sang list mới. List ban đầu không thay đổi, kiểm tra `list_moi is list_cu` sẽ trả về `False`.
-Thao tác cắt đuôi `del orders[write_idx:]` tốn bao nhiêu chi phí? Tốn O(m) với m là số phần tử bị cắt. Thao tác này giải phóng vùng nhớ thừa ở đuôi trong 1 bước giải phóng cấp phát động, không làm thay đổi Big-O O(n) của cả hàm.

## 5. Bộ dữ liệu thử

| Dữ liệu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1: `[('GF1', 'CANCELLED'), ('GF2', 'CANCELLED')]`, `k=1` | `remove_cancelled`: 2, list = `[]` | Đúng |
| Bẫy 2a: `[('GF1', 'DONE'), ('GF2', 'DONE')]`, `k=2` | `remove_cancelled`: 0, list giữ nguyên | Đúng |
| Bẫy 2b: `[('GF1', 'CANCELLED')]`, `k=1` | `remove_cancelled`: 1, list = `[]` | Đúng |
| Bẫy 3a: `[('GF1', 'DONE'), ('GF2', 'DONE')]`, `k=5` | `keep_last`: 0, list giữ nguyên | Đúng |
| Bẫy 3b: `[('GF1', 'DONE'), ('GF2', 'DONE')]`, `k=0` | `keep_last`: 2, list = `[]` | Đúng |
| Bẫy 4 & 5: 200.000 đơn mẫu, k=1000 | Chạy < 1s, giữ nguyên tham chiếu `is` | Đúng |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ (dùng `remove`/`pop`) | O(n^2) | O(1) |
| `remove_cancelled` | O(n) | O(1) |
| `keep_last` | O(n) | O(1) |