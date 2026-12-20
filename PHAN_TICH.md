# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code(code, max_uses)` | `code: str`, `max_uses: int` (`>= 1`) | `"Đã thêm mã <MÃ> (<n> lượt)"` | - Mã đã có (kể cả khác hoa thường): `"Mã đã tồn tại: <MÃ>"`, không ghi đè lượt<br>- `max_uses < 1` hoặc sai kiểu: `"Số lượt không hợp lệ: <n>"` |
| `use(customer, code)` | `customer: str`, `code: str` | `"Áp dụng <MÃ> cho <KHÁCH> (còn <n> lượt)"` (trừ 1 lượt và ghi nhận đã dùng) | - Không có mã: `"Mã không tồn tại: <MÃ>"`<br>- Khách đã dùng mã này: `"<KHÁCH> đã dùng mã <MÃ>"`<br>- Hết lượt: `"Mã <MÃ> đã hết lượt"` (lượt không âm) |
| `remaining(code)` | `code: str` | `int`: số lượt còn lại (`>= 0`) | Mã không tồn tại: `-1` |

## 2. Chạy tay `use` của kịch bản

Ban đầu `XANH50` có `2` lượt, tập đã dùng `= set()`:

| Lệnh | Lượt còn lại `XANH50` | Các cặp `(khách, mã)` đã dùng | Thông báo |
|---|---|---|---|
| `use("KH001", "XANH50")` | `1` | `{('KH001', 'XANH50')}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | `1` | `{('KH001', 'XANH50')}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `Mã không tồn tại: TET2026` |
| `remaining("XANH50")`, `remaining("TET2026")` | `0` | `{('KH001', 'XANH50'), ('KH002', 'XANH50')}` | `0` và `-1` |

## 3. Thiết kế dữ liệu, khóa tuple

- Lưu hai cấu trúc dùng bảng băm:
  1. `self._remaining` (`dict`): ánh xạ `mã_chuẩn_hóa -> số_lượt_còn_lại`, giúp kiểm tra tồn tại, xem lượt và trừ lượt trong `O(1)` trung bình.
  2. `self._used` (`set`): chứa các cặp `(khách_chuẩn_hóa, mã_chuẩn_hóa)`, giúp kiểm tra khách đã dùng mã hay chưa trong `O(1)` trung bình.
- **Vì sao `(khách, mã)` là `tuple`:** Phần tử của `set` bắt buộc phải **bất biến (hashable)** để tính được `hash()`. `tuple` là bất biến nên dùng làm phần tử của `set` được, còn `list` có thể thay đổi nội dung nên không hash được (`TypeError: unhashable type: 'list'`).

## 4. Thứ tự kiểm tra

- Trong `use`, thứ tự đúng là: **tồn tại mã -> khách đã dùng chưa -> còn lượt không**.
- **Ví dụ khi đổi thứ tự:** Mã `"A"` có `1` lượt; `KH1` dùng mã `"A"` (lượt còn `0`); sau đó `KH1` dùng lại `"A"`.
  - Đúng thứ tự (`đã dùng` trước `hết lượt`): báo **`KH1 đã dùng mã A`** (phản ánh đúng lý do từ chối là khách đã dùng rồi).
  - Đảo ngược (`hết lượt` trước `đã dùng`): sẽ báo nhầm là `Mã A đã hết lượt`, làm sai thống kê lý do từ chối.

## 5. Chi phí nếu dùng `list`

Nếu lưu danh sách khách đã dùng bằng `list` cho một mã có `60.000` lượt thành công và `100.000` yêu cầu:
- Trong `60.000` lượt đầu, list tăng từ `0` lên `60.000` phần tử: số phép so sánh trung bình khoảng `0 + 1 + ... + 59.999 ≈ 1,8 × 10⁹` phép.
- `40.000` yêu cầu còn lại đều phải quét hết `60.000` phần tử (`40.000 × 60.000 = 2,4 × 10⁹` phép).
- Tổng cộng tốn khoảng **`4,2 tỷ` phép so sánh** (`O(n²)`), chậm gấp hàng nghìn lần so với `set`.

## 6. Bộ dữ liệu thử và kịch bản riêng

**Kịch bản riêng** (mã `TET50` có `2` lượt, 3 khách `KH10`, `KH20`, `KH30`, xen kẽ `KH10` dùng lại):
1. `add_code("TET50", 2)` -> dự đoán: `Đã thêm mã TET50 (2 lượt)` -> thực tế: khớp.
2. `use("KH10", "TET50")` -> dự đoán: `Áp dụng TET50 cho KH10 (còn 1 lượt)` -> thực tế: khớp.
3. `use("kh10 ", "tet50")` -> dự đoán: `KH10 đã dùng mã TET50` -> thực tế: khớp.
4. `use("KH20", "TET50")` -> dự đoán: `Áp dụng TET50 cho KH20 (còn 0 lượt)` -> thực tế: khớp.
5. `use("KH30", "TET50")` -> dự đoán: `Mã TET50 đã hết lượt` -> thực tế: khớp.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `add_code("XANH50", 2)`, `add_code(" xanh50", 9)`, `add_code("SANBAY", 0)` | Thêm thành công, báo đã tồn tại, báo lượt không hợp lệ | Khớp (`test_them_ma`) |
| `use("KH001", "XANH50")` rồi `use("kh001 ", "xanh50")` | Lượt 2 báo `KH001 đã dùng mã XANH50`, không trừ lượt | Khớp (`test_moi_khach_mot_lan`) |
| `use` hết lượt cuối rồi `use("KH002", "XANH50")` | Báo `Mã XANH50 đã hết lượt`, `remaining == 0` | Khớp (`test_het_luot`) |
| `use("KH1", "C")` và cùng `KH1` dùng mã `A`, `B` | `Mã không tồn tại: C`; `KH1` dùng được cả `A` và `B` | Khớp (`test_ma_khong_ton_tai_va_khach_dung_nhieu_ma`) |
| `A` có `1` lượt, `KH1` dùng 2 lần | Lần 2 báo `KH1 đã dùng mã A` (trước hết lượt) | Khớp (`test_khach_da_dung_bao_truoc_het_luot`) |
| `100.000` yêu cầu của `80.000` khách cho mã `60.000` lượt | Xong `< 2s`, đúng `60.000` lần áp dụng, `remaining == 0` | Xong `0.08s`, đúng `60.000` lần (`test_100000_luot`) |

## 7. Độ phức tạp

Gọi `M` là số mã khuyến mãi và `U` là số lượt dùng thành công đã ghi nhận:

| Hàm | Thời gian (trung bình) | Bộ nhớ phụ |
|---|---|---|
| `add_code` | `O(1)` (tra cứu và gán vào `dict`) | `O(M)` tổng thể để lưu `M` mã |
| `use` | `O(1)` (tra `dict`, tra `set`, cập nhật `dict` và `set`) | `O(U)` tổng thể để lưu `U` cặp `(khách, mã)` |
| `remaining` | `O(1)` (tra `dict.get`) | `O(1)` |
