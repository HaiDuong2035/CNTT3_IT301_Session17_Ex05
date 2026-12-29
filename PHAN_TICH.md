# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

Ký hiệu `A` là vé ứng dụng, `Q` là vé quầy. Mỗi dòng thể hiện trạng thái sau khi vòng `while` thực hiện xong một lượt.

| Vòng | app còn lại | counter còn lại | Cặp so sánh | result |
|---|---|---|---|---|
| Ban đầu | V512(07:05), V430(07:20), V601(08:00) | V108(07:05), V220(07:40), V305(09:10) | — | [] |
| 1 | V512(07:05), V430(07:20), V601(08:00) | V220(07:40), V305(09:10) | (07:05, V512) <= (07:05, V108) → sai; lấy V108 | [V108] |
| 2 | V430(07:20), V601(08:00) | V220(07:40), V305(09:10) | (07:05, V512) <= (07:40, V220) → đúng; lấy V512 | [V108, V512] |
| 3 | V601(08:00) | V220(07:40), V305(09:10) | (07:20, V430) <= (07:40, V220) → đúng; lấy V430 | [V108, V512, V430] |
| 4 | V601(08:00) | V305(09:10) | (08:00, V601) <= (07:40, V220) → sai; lấy V220 | [V108, V512, V430, V220] |
| 5 | [] | V305(09:10) | (08:00, V601) <= (09:10, V305) → đúng; lấy V601 | [V108, V512, V430, V220, V601] |

Hai vòng `for` cuối:

- `for time, code in app`: `app` đã rỗng nên không thêm gì.
- `for time, code in app`: vẫn duyệt `app` đã rỗng nên không thêm gì.
- `counter` còn `V305` nhưng không có vòng nào duyệt `counter`, vì vậy V305 bị bỏ sót.

## 2. Lỗi cùng giờ đặt

`app[0] <= counter[0]` so sánh **toàn bộ hai tuple**, không chỉ giờ đặt.

- Python so phần tử đầu tiên trước: giờ đặt.
- Nếu giờ bằng nhau, Python so tiếp phần tử thứ hai: mã vé.
- Vì `"V512" > "V108"` theo thứ tự từ điển nên tuple ứng dụng không nhỏ hơn tuple quầy; nhánh `else` lấy V108 trước.
- Sửa điều kiện thành `app[i][0] <= counter[j][0]` để chỉ so giờ đặt. Dấu `<=` bảo đảm ứng dụng được ưu tiên khi giờ bằng nhau.

## 3. Lỗi bỏ sót khách

- Vòng `for` thứ hai bị viết nhầm duyệt `app`; đúng ra phải duyệt `counter`.
- Khi `app` hết trước, vé còn lại của `counter` không được nối vào kết quả. Trong kịch bản, vé đó là V305.
- Nếu `counter` hết trước, `app` vẫn còn phần tử: vòng `for` thứ nhất thêm phần còn lại của `app`, nhưng vòng `for` thứ hai lại thêm chính phần đó lần nữa. Khi ấy lỗi biểu hiện thành **khách bị gọi trùng**, không phải vé quầy bị bỏ sót.

## 4. Lỗi sửa list vào và cách dùng chỉ số

- `app.pop(0)` và `counter.pop(0)` xóa phần tử đầu khỏi list gốc, nên làm thay đổi dữ liệu đối soát.
- Sau vòng lặp, `app` rỗng; `counter` còn đúng V305. Vì vậy dòng in cuối báo ứng dụng 0 vé và quầy 1 vé.
- Thay `pop(0)` bằng hai chỉ số `i`, `j`. Mỗi lần chọn vé chỉ đọc `app[i]` hoặc `counter[j]`, thêm mã vé vào `result`, rồi tăng chỉ số tương ứng.
- `pop(0)` trên list dài n cần dời các phần tử phía sau sang trái, tối đa n−1 bước, tức O(n) cho một lần gọi. Lặp nhiều lần có thể khiến thao tác trộn tốn O((m+n)^2). Dùng chỉ số giúp mỗi vé được xử lý một lần, tổng O(m+n).

## 5. Lỗi ứng với bước nào

Theo quy trình trộn B1–B5:

- **B1 – Khởi tạo:** tạo `result` và hai chỉ số `i = 0`, `j = 0`. Mã cũ có tạo `result`, nhưng chưa dùng chỉ số.
- **B2 – So sánh:** phải so giờ đặt; mã cũ so cả tuple nên sai quy tắc ưu tiên khi bằng giờ.
- **B3 – Lấy phần tử nhỏ hơn:** mã cũ dùng `pop(0)`, làm thay đổi list đầu vào; cần đọc phần tử bằng chỉ số.
- **B4 – Cập nhật:** cần tăng `i` hoặc `j` tương ứng; mã cũ xóa đầu list thay cho cập nhật chỉ số.
- **B5 – Nối phần còn lại:** vòng thứ hai duyệt nhầm `app`; phải nối phần còn lại của cả `app` và `counter`.

## 6. Số phép so sánh và độ phức tạp

Với dữ liệu đề bài, các lần so sánh giờ đặt là:

1. 07:05 với 07:05
2. 07:20 với 07:05
3. 07:20 với 07:40
4. 08:00 với 07:40
5. 08:00 với 09:10

Tổng cộng **5 phép so sánh giờ đặt**. Sau đó `app` hết, nên chỉ cần nối vé còn lại của quầy.

Với m vé ứng dụng và n vé quầy:

- Thời gian: **O(m+n)** vì mỗi vòng lấy một vé và mỗi vé chỉ được thêm một lần.
- Bộ nhớ phụ: **O(m+n)** cho list kết quả.

## 7. Nếu đổi quy định cùng giờ

Đổi đúng một ký tự trong điều kiện: `<=` thành `<`.

Khi giờ bằng nhau, điều kiện `<` sai nên nhánh `else` lấy vé quầy trước.

## 8. Bộ dữ liệu thử

Các bộ dưới đây được chạy với hàm đã sửa:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Một nguồn rỗng: `app=[]`, `counter=[("06:00","Q1")]` | `["Q1"]` | `["Q1"]` |
| Cùng giờ ở đầu: `app=[("06:00","A1")]`, `counter=[("06:00","Q1")]` | `["A1","Q1"]` | `["A1","Q1"]` |
| Quầy còn nhiều khi ứng dụng hết: `app=[("05:00","A1")]`, `counter=[("06:00","Q1"),("07:00","Q2")]` | `["A1","Q1","Q2"]` | `["A1","Q1","Q2"]` |
| Ứng dụng còn nhiều khi quầy hết: `app=[("05:00","A1"),("07:00","A2")]`, `counter=[("06:00","Q1")]` | `["A1","Q1","A2"]` | `["A1","Q1","A2"]` |

Kết quả chạy kiểm thử tự động: **6 passed**.
