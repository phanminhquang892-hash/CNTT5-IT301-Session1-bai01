# Phân tích và thiết kế: định dạng số tiền trên biên lai

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `format_money` | amount (int) | Chuỗi tiền có dấu chấm | Số nhỏ giữ nguyên, nhóm sau đủ 3 chữ số, số âm có dấu trừ, số lớn vẫn chia nhóm |
| `receipt_line` | name (str), amount (int) | Chuỗi biên lai có tên và số tiền kèm đ | Bỏ khoảng trắng thừa, tên trống ghi Không rõ người nhận |

## 2. Ba câu hỏi kiểm tra cho format_money

- Cơ sở: số không âm nhỏ hơn 1000 thì trả về chuỗi của số đó
- Phần ghép: kết quả của phần đầu + dấu chấm + ba chữ số cuối, thêm số 0 bằng zfill(3)
- Tiến về cơ sở: mỗi lần gọi chia nguyên cho 1000 nên số nhỏ dần

## 3. Chạy tay format_money(1005000)

| Lời gọi | amount | Phần đầu | Ba chữ số cuối | Trả về |
|---|---:|---:|---|---|
| 1 | 1005000 | 1005 | 000 | 1.005.000 |
| 2 | 1005 | 1 | 005 | 1.005 |
| 3 | 1 | Không có | Không có | 1 |

Cách viết nhanh ra 1.5.0 vì str(5) và str(0) không giữ đủ ba chữ số ở lời gọi 2 và 1

## 4. Xử lý số âm ở đâu

Xử lý trước khi chia nhóm bằng cách đổi sang số dương, gọi lại hàm rồi thêm dấu trừ ở đầu để tránh chia dư sai nhóm

## 5. Số lời gọi với số có d chữ số

- Số không âm có ceil(d/3) lời gọi tính cả lời gọi đầu tiên, số âm thêm một lời gọi
- Số 0 có một lời gọi
- Với số tiền thông thường không cần lo RecursionError vì mỗi lần bỏ ba chữ số, nhưng số cực lớn vẫn có thể vượt giới hạn đệ quy

## 6. Độ phức tạp

- Số lần gọi là O(d), tương đương O(log n) vì d = floor(log10(n)) + 1 với n > 0 là độ lớn số tiền
- Nếu tính cả chi phí nối chuỗi Python, thời gian là O(d²), tương đương O(log² n), do mỗi lần quay lên phải sao chép chuỗi dài dần
- Ngăn xếp có O(d) lời gọi

## 7. Cách chèn dấu chấm vào chuỗi

- Không cần đệ quy, có thể dùng vòng lặp duyệt chuỗi từ phải sang
- Ưu điểm: không tốn ngăn xếp đệ quy
- Nhược điểm: phải tự quản lý vị trí chèn dấu chấm

## 8. Bộ dữ liệu thử

| Đầu vào | Mong đợi | Kết quả chạy thật |
|---|---|---|
| 0 | 0 | 0 |
| 950 | 950 | 950 |
| 1005 | 1.005 | 1.005 |
| 1000005 | 1.000.005 | 1.000.005 |
| -1500000 | -1.500.000 | -1.500.000 |
| -999 | -999 | -999 |
| 2500000000 | 2.500.000.000 | 2.500.000.000 |
| receipt_line("   ", 20000) | Chuyển tiền cho Không rõ người nhận: 20.000đ | Chuyển tiền cho Không rõ người nhận: 20.000đ |
| receipt_line("  Nguyễn   Văn An ", 1005000) | Chuyển tiền cho Nguyễn Văn An: 1.005.000đ | Chuyển tiền cho Nguyễn Văn An: 1.005.000đ |

Kết quả kiểm tra: 6/6 mục đạt
