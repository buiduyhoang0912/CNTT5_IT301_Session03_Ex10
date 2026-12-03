# Phân tích và thiết kế: định dạng số tiền trên biên lai

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| format_money | amount (int) | Chuỗi có dấu chấm ngăn cách mỗi 3 chữ số từ phải sang (ví dụ 1234567 -> "1.234.567") | Bẫy 1 (< 1000): giữ nguyên không có dấu chấm (0 -> "0", 950 -> "950").<br>Bẫy 2 (nhóm đầu 0): giữ đủ 3 chữ số (1005 -> "1.005").<br>Bẫy 3 (âm): thêm "-" ở đầu (-999 -> "-999", -1500000 -> "-1.500.000").<br>Bẫy 4 (rất lớn): 2500000000 -> "2.500.000.000". |
| receipt_line | name (str), amount (int) | "Chuyển tiền cho <tên đã bỏ khoảng trắng thừa>: <số tiền>đ" | Bẫy 5 (tên chỉ gồm khoảng trắng hoặc rỗng): "Chuyển tiền cho Không rõ người nhận: <số tiền>đ" |

## 2. Ba câu hỏi kiểm tra cho format_money

- Trường hợp cơ sở: khi amount < 1000 (với số không âm), trả về trực tiếp str(amount) không cần dấu chấm.
- Phần ghép từ kết quả nhỏ hơn: lấy kết quả format_money(amount // 1000), nối thêm dấu "." rồi nối với chuỗi 3 chữ số cuối của amount % 1000 (đệm thêm chữ số "0" ở đầu cho đủ 3 ký tự).
- Tiến về cơ sở: mỗi lần gọi đệ quy truyền vào amount // 1000 nên số chữ số giảm đi 3, chắc chắn giảm dần về giá trị nhỏ hơn 1000.

## 3. Chạy tay format_money(1005000)

| Lời gọi | amount | Phần đầu | Ba chữ số cuối | Trả về |
|---|---|---|---|---|
| 1 | 1005000 | 1005 | "000" | "1.005.000" |
| 2 | 1005 | 1 | "005" | "1.005" |
| 3 | 1 | - | - | "1" |

Bước làm cách viết nhanh ra 1.5.0: ở lời gọi 2 và lời gọi 1, nếu lấy thẳng str(amount % 1000) mà không đệm "0" cho đủ 3 chữ số thì 1005 % 1000 = 5 thành "5" và 1005000 % 1000 = 0 thành "0", nên khi ghép lại bị ra "1.5.0".

## 4. Xử lý số âm ở đâu

Nên xử lý số âm trước khi đệ quy (if amount < 0: return "-" + format_money(-amount)). Vì nếu để vào nhánh ghép hoặc cơ sở thì phép chia lấy nguyên amount // 1000 trên số âm trong Python làm tròn xuống âm vô cực (ví dụ -1500 // 1000 = -2) và phép % ra số dương làm sai kết quả, hoặc có thể bị chèn dấu chấm giữa "-" và chữ số (như "-.999").

## 5. Số lời gọi với số có d chữ số

- Số lời gọi đệ quy cho số không âm có d chữ số là ceil(d / 3) (nếu là số âm thêm 1 lần gọi đổi dấu). Ví dụ số hàng tỷ có 10 chữ số chỉ cần 4 lời gọi.
- Không cần lo RecursionError vì giới hạn ngăn xếp mặc định của Python là 1000 lời gọi, tương ứng số có tới gần 3000 chữ số (lớn hơn rất nhiều so với mọi số tiền thực tế).
- Cách chuyển sang str(amount) rồi chèn dấu chấm từ phải sang: không cần dùng đệ quy (chỉ cần vòng lặp cắt từng cụm 3 ký tự từ cuối lên). Ưu điểm: không tốn khung ngăn xếp đệ quy và không phải tính công thức đệm "0" bằng phép chia dư. Nhược điểm: phụ thuộc thao tác cắt chuỗi, khó bám đúng yêu cầu dùng phép chia 1000 bằng đệ quy trên thiết bị rút gọn.

## 6. Bộ dữ liệu thử và độ phức tạp

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật | Bẫy kiểm tra |
|---|---|---|---|
| format_money(950) | "950" | "950" | Bẫy 1: số dưới 1.000 |
| format_money(1005) | "1.005" | "1.005" | Bẫy 2: nhóm có số 0 ở đầu |
| format_money(1000005) | "1.000.005" | "1.000.005" | Bẫy 2: nhiều nhóm chứa 0 |
| format_money(-1500000) | "-1.500.000" | "-1.500.000" | Bẫy 3: số âm nhiều nhóm |
| format_money(-999) | "-999" | "-999" | Bẫy 3: số âm dưới 1.000 |
| format_money(2500000000) | "2.500.000.000" | "2.500.000.000" | Bẫy 4: số hàng tỷ |
| receipt_line("   ", 20000) | "Chuyển tiền cho Không rõ người nhận: 20.000đ" | "Chuyển tiền cho Không rõ người nhận: 20.000đ" | Bẫy 5: tên trống |

Độ phức tạp thời gian:
- Theo số chữ số d: O(d), vì mỗi lần gọi xử lý 3 chữ số cuối và độ dài chuỗi kết quả là O(d).
- Theo giá trị số tiền n: O(log n), vì số chữ số d tỉ lệ thuận với log10(n). Hai cách ghi hoàn toàn tương đương nhau.
