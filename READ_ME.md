## 2. Mô tả bối cảnh và dữ liệu

### Bối cảnh bài toán
Mỗi khóa học trên hệ thống **Rikkei Learn** sở hữu một bảng tin thông báo:
- Thông báo mới đăng sẽ xuất hiện ở **đầu bảng** (trên cùng).
- Giảng viên có thể **ghim** một thông báo cũ lên đầu bảng (ví dụ: lịch kiểm tra).
- Cuối tuần, hệ thống thực hiện **lưu trữ** các thông báo cũ và chỉ giữ lại một số lượng thông báo mới nhất ở đầu bảng.
- Trang chủ khóa học hiển thị tổng số thông báo hiện có, yêu cầu thông số này phải được truy xuất tức thì ($O(1)$).

### Cấu trúc dữ liệu cho sẵn (`starter/bang_tin.py`)
- Lớp `Node(value, next=None)`: Biểu diễn một nút thông báo trong danh sách liên kết đơn.
- Lớp `NoticeBoard`:
  - `head`: Trỏ tới thông báo mới nhất (đầu danh sách).
  - `tail`: Trỏ tới thông báo cũ nhất (cuối danh sách).
  - `size`: Số lượng thông báo hiện có trên bảng tin.
  - Phương thức `to_text()`: Trả về chuỗi biểu diễn bảng tin theo định dạng `"TB102 -> TB101 -> None"`.
- Quy ước mã thông báo:
  - Thông báo thường: `TB` + 3 chữ số (ví dụ: `TB101`, `TB102`).
  - Thông báo kiểm tra: `KT` + số.

---

## 3. Yêu cầu chi tiết từng phần

### Phần A (`AI-0` – Khoảng 40 phút): Cài đặt 4 thao tác trên bảng tin

Cài đặt các hàm xử lý trong tệp `starter/bang_tin.py`:

| Hàm | Đầu vào | Đầu ra & Yêu cầu kỹ thuật |
| :--- | :--- | :--- |
| `post(board, notice_id)` | Bảng tin `board`, mã `notice_id` | Không trả về giá trị (`None`). Chèn `notice_id` vào **đầu bảng tin**. Độ phức tạp thời gian bắt buộc **$O(1)$** (không duyệt danh sách). |
| `latest(board, k)` | Bảng tin `board`, số nguyên $k \ge 0$ | Trả về `list` chứa mã của tối đa $k$ thông báo đầu bảng theo đúng thứ tự. **Không** làm thay đổi cấu trúc bảng tin. |
| `pin(board, notice_id)` | Bảng tin `board`, mã `notice_id` | Trả về `True` nếu tìm thấy và đã di chuyển node chứa `notice_id` đầu tiên lên đầu bảng (nếu đã ở đầu bảng thì giữ nguyên, vẫn trả về `True`); trả về `False` nếu không tồn tại. **Lưu ý:** Phải di chuyển chính node đó, không tạo node mới. |
| `archive_old(board, keep)` | Bảng tin `board`, số nguyên $keep \ge 0$ | Trả về `list` chứa mã của các thông báo bị cắt bỏ theo đúng thứ tự xuất hiện trên bảng; bảng tin chỉ giữ lại `keep` thông báo đầu tiên. Nếu $keep \ge size$, không cắt thông báo nào và trả về `[]`. |

#### Ví dụ minh họa luồng chạy nối tiếp
Giả sử bảng tin ban đầu đăng lần lượt `TB101`, `TB102`, `TB103`, `TB104` bằng hàm `post`, trạng thái hiện tại là:  
`TB104 -> TB103 -> TB102 -> TB101 -> None` (`size = 4`, `tail = TB101`).

| Lệnh thực thi nối tiếp | Kết quả trả về | `to_text()` sau lệnh | `size` | `tail` |
| :--- | :--- | :--- | :---: | :---: |
| `latest(board, 2)` | `["TB104", "TB103"]` | *(không đổi)* | `4` | `TB101` |
| `pin(board, "TB102")` | `True` | `TB102 -> TB104 -> TB103 -> TB101 -> None` | `4` | `TB101` |
| `pin(board, "TB101")` | `True` | `TB101 -> TB102 -> TB104 -> TB103 -> None` | `4` | `TB103` |
| `pin(board, "TB999")` | `False` | *(không đổi)* | `4` | `TB103` |
| `archive_old(board, 1)` | `["TB102", "TB104", "TB103"]` | `TB101 -> None` | `1` | `TB101` |
| `archive_old(board, 3)` | `[]` | *(không đổi)* | `1` | `TB101` |
| `archive_old(board, 0)` | `["TB101"]` | `None` | `0` | `None` |
| `post(board, "TB105")` | `None` | `TB105 -> None` | `1` | `TB105` |

---

### Phần B (`AI-0` – Khoảng 10 phút): Phân tích độ phức tạp Big-O

Điền kết quả phân tích độ phức tạp thời gian vào bảng `ANSWERS` ở cuối tệp `starter/bang_tin.py` (với $n$ là số lượng thông báo hiện có trên bảng tin):
1. Độ phức tạp thời gian của hàm `post`.
2. Độ phức tạp thời gian của hàm `pin` trong trường hợp xấu nhất (*worst-case*).
3. Độ phức tạp thời gian của hàm `archive_old` trong trường hợp xấu nhất (*worst-case*).
4. Độ phức tạp thời gian khi đăng một thông báo mới vào đầu bảng tin nếu lưu trữ bảng tin bằng `list` của Python và sử dụng phương thức `insert(0, notice_id)`.

> **Định dạng quy định:** Ghi dưới dạng chuỗi `"O(1)"`, `"O(n)"`, `"O(n²)"` (hoặc `"O(n^2)"`).

---

### Phần C (`AI-2` – Khoảng 30 phút): Phản biện mã nguồn do AI viết

Tệp `starter/ai_bang_tin.py` chứa 3 hàm do trợ lý AI sinh ra (hiện tại chạy `python -m pytest -q test_ai_bang_tin.py` cho kết quả `4 passed`):
- `remove_all(board, notice_id)`: Xóa tất cả các thông báo có mã trùng với `notice_id` và trả về số lượng thông báo đã xóa.
- `count_with_prefix(board, prefix)`: Đếm số lượng thông báo có mã bắt đầu bằng chuỗi `prefix`.
- `oldest(board)`: Trả về mã của thông báo cũ nhất trên bảng tin (trả về `None` nếu bảng tin rỗng).

#### Quy trình thực hiện phản biện
1. **Phân tích trường hợp biên (Edge cases):** Với từng hàm, kiểm tra kỹ các tình huống:
   - Bảng tin rỗng (`size == 0`).
   - Phần tử khớp nằm ở đầu danh sách (`head`).
   - Phần tử khớp nằm ở cuối danh sách (`tail`).
   - Nhiều phần tử khớp nằm liền kề nhau.
   - Tất cả phần tử trong bảng tin đều khớp điều kiện.
2. **Viết test chứng minh lỗi:**
   - Với mỗi trường hợp AI xử lý sai, viết hàm kiểm thử mới có tên bắt đầu bằng `test_em_` vào cuối tệp `starter/test_ai_bang_tin.py`.
   - Chạy `pytest` để xác nhận các test mới này bị lỗi (*failed/red*) trên mã gốc của AI.
   - Đảm bảo kiểm tra toàn diện cả thuộc tính `tail` và `size` sau thao tác xóa, không chỉ kiểm tra chuỗi `to_text()`.
3. **Sửa lỗi & Kiểm thử lại:**
   - Đưa ra quyết định **Giữ**, **Sửa**, hoặc **Loại bỏ** đối với từng hàm.
   - Chỉnh sửa trực tiếp mã nguồn trong `starter/ai_bang_tin.py` và chạy lại `pytest` cho đến khi toàn bộ bộ test đều vượt qua (*passed/green*).
4. **Ghi nhật ký phản biện:**
   - Hoàn thiện báo cáo đánh giá vào tệp `starter/nhat_ky_phan_bien.md`.
   - Nếu có sử dụng AI hỗ trợ trong Phần C, bắt buộc ghi lại câu lệnh (*prompt*) đã gửi và những điểm không đồng ý với AI vào cuối tệp nhật ký.

---

## 4. Quy định kỹ thuật & Hướng dẫn chạy kiểm thử

### Quy định bắt buộc
- **Môi trường:** Python 3.10 trở lên, thư viện `pytest`. Thực thi các lệnh kiểm thử bên trong thư mục `starter/`.
- **Ràng buộc cấu trúc dữ liệu:**
  - Không chỉnh sửa định nghĩa lớp `Node`, `NoticeBoard`, cũng như tên hàm và danh sách tham số có sẵn.
  - **Không** sử dụng `list` của Python để lưu trữ nội bộ bảng tin (`list` chỉ được phép dùng làm kiểu dữ liệu trả về cho `latest` và `archive_old`).
  - **Không** sử dụng thư viện `collections`.
- **Ràng buộc hiệu năng & toàn vẹn dữ liệu:**
  - Hàm `post` tuyệt đối không được duyệt danh sách liên kết.
  - Sau khi thực thi bất kỳ hàm nào, thuộc tính `size` phải khớp chính xác với số lượng node thực tế, và `tail` phải trỏ đúng tới node cuối cùng (hoặc `None` nếu bảng tin rỗng).

### Lệnh chạy kiểm thử
Di chuyển vào thư mục `starter/` và chạy các lệnh sau:

```bash
# Kiểm thử Phần A và Phần B (ban đầu chưa làm gì sẽ báo 8 failed)
python -m pytest -q test_bang_tin.py

# Kiểm thử Phần C (bao gồm test có sẵn và các test_em_ tự viết)
python -m pytest -q test_ai_bang_tin.py
```

---
