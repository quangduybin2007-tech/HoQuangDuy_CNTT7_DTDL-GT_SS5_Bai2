# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Hai chuỗi `str`; tiền gửi là số nguyên từ 1.000.000 đến 10.000.000.000 đồng; lãi suất từ 0 đến 20%/năm, tối đa 2 chữ số thập phân, chuyển thành số nguyên điểm cơ bản | `Đã lưu: gửi 100.000.000đ, lãi 6.50%/năm.` | `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân`. Dữ liệu đã lưu trước đó không bị thay đổi nếu lần nhập mới sai. |
| 2. Số dư sau n tháng | Số tháng (`int`) từ 1 đến 600; tiền gửi và lãi suất đã lưu | `Sau 12 tháng: 106.697.178đ` | `Lỗi: Số tháng phải là số nguyên từ 1 đến 600`. Nếu lãi bằng 0, số dư giữ nguyên. |
| 3. Số tháng để đạt mục tiêu | Mục tiêu (`int`) được đọc bằng `parse_money`; tiền gửi và lãi suất đã lưu | `Cần 34 tháng để đạt 120.000.000đ.`; nếu đã đạt thì in 0 tháng | `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`; `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`. |
| 4. Bảng số dư cuối mỗi năm | Số năm (`int`) từ 1 đến 50; tiền gửi và lãi suất đã lưu | Mỗi năm một dòng, ví dụ `Năm 1: 106.697.178đ` | `Lỗi: Số năm phải là số nguyên từ 1 đến 50`. Nếu lãi bằng 0, số dư mỗi năm đều bằng tiền gửi ban đầu. |
| 5. Thoát | Lựa chọn `5` (chuỗi) | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` | Không có. |
| Menu chính; chức năng 2–4 khi chưa lưu dữ liệu | Lựa chọn (`str`) | Thực hiện chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; `Chưa nhập tiền gửi và lãi suất (chức năng 1).` |

Các hàm nghiệp vụ nhận số nguyên và trả về dữ liệu, không nhập hay in trực tiếp:

- `balance_after(principal, rate_bp, months)` trả về số dư (`int`); 0 tháng trả về tiền gửi ban đầu.
- `months_to_reach(principal, rate_bp, target, months=0)` trả về số tháng ít nhất (`int`), hoặc phát sinh `ValueError` khi không thể đạt mục tiêu trong điều kiện quy định.
- `yearly_table(principal, rate_bp, years)` trả về `list[int]` gồm số dư cuối từng năm; 0 năm trả về `[]`.

## 2. Luồng chương trình

```text
Bắt đầu
    principal = None, rate_bp = None
    Lặp:
        In menu chính và đọc lựa chọn
        Nếu chọn 5:
            In lời cảm ơn và thoát
        Nếu lựa chọn không hợp lệ:
            In thông báo lỗi và quay lại menu
        Nếu chọn 1:
            Đọc tiền gửi bằng parse_money
            Đọc lãi suất bằng parse_rate
            Chỉ lưu thông tin mới khi cả hai đều hợp lệ
            In thông tin đã lưu
        Nếu chọn 2, 3 hoặc 4:
            Nếu chưa có thông tin tiền gửi:
                In thông báo chưa nhập và quay lại menu
            Nếu chọn 2:
                Đọc số tháng trong [1, 600]
                Gọi balance_after và in số dư
            Nếu chọn 3:
                Đọc mục tiêu bằng parse_money
                Gọi months_to_reach và in số tháng
            Nếu chọn 4:
                Đọc số năm trong [1, 50]
                Gọi yearly_table và in từng năm
        Nếu phát sinh ValueError:
            In "Lỗi: " kèm nội dung lỗi
            Quay lại menu
Kết thúc
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | `months == 0`: trả về `principal` | Tính `interest = principal * rate_bp // 120000`, gọi lại với số dư `principal + interest` và `months - 1` | Số tháng giảm 1 sau mỗi lần gọi, luôn về 0 với dữ liệu hợp lệ. Dù lãi bằng 0, số tháng vẫn giảm. |
| months_to_reach | Nếu `principal >= target`: trả về `months`. Nếu lãi bằng 0 khi chưa đạt: báo lỗi. Nếu `months >= 600` khi chưa đạt: báo lỗi. | Tính lãi một tháng rồi gọi lại với `principal + interest`, giữ nguyên mục tiêu và tăng `months` thêm 1 | Khi lãi dương, số dư tăng. Nếu lãi bằng 0 thì dừng ngay. Bộ đếm tăng đến tối đa 600 nên không thể đệ quy vô hạn. |
| yearly_table | `years == 0`: trả về danh sách rỗng | Gọi `yearly_table` với `years - 1`, lấy số dư cuối năm trước (hoặc tiền gửi ban đầu), gọi `balance_after` thêm 12 tháng và thêm kết quả vào danh sách | Số năm giảm 1 mỗi lần gọi; hàm tính 12 tháng cũng có trường hợp cơ sở. Lãi bằng 0 không làm thay đổi điều kiện dừng. |

Ví dụ tính số dư sau 2 tháng với 100.000.000 đồng, lãi suất 650 điểm cơ bản:

```text
balance_after(100000000, 650, 2)
    Lãi tháng 1 = 541666
    balance_after(100541666, 650, 1)
        Lãi tháng 2 = 544600
        balance_after(101086266, 650, 0)
            return 101086266
        return 101086266
    return 101086266
```

Tất cả phép tính tiền lãi dùng phép chia nguyên `//`, không chuyển số dư sang số thực. Bảng theo năm tái sử dụng kết quả của năm trước, không tính lại từ tháng đầu mỗi năm.

## 4. Độ sâu đệ quy và giới hạn 600 tháng

Với `months_to_reach(principal, rate_bp, target)` bắt đầu từ `months = 0`, tối đa có **601 lời gọi đang hoạt động** của chính hàm này (từ tháng 0 đến tháng 600). Nếu đạt mục tiêu đúng tháng 600, hàm trả về 600; nếu vẫn chưa đạt, hàm báo lỗi thay vì gọi tháng 601. Nếu mục tiêu đã đạt lúc đầu, hàm chỉ cần 1 lời gọi; nếu chưa đạt mà lãi bằng 0, hàm cũng dừng ngay ở lời gọi đầu tiên.

```text
months_to_reach(..., months=0)
    months_to_reach(..., months=1)
        ...
            months_to_reach(..., months=599)
                months_to_reach(..., months=600)
                    Trả về 600 hoặc báo lỗi nếu chưa đạt
```

Giới hạn đệ quy mặc định của Python trong môi trường kiểm thử là 1.000 (`sys.getrecursionlimit()`). 601 tầng cộng với các lời gọi bên ngoài trong CLI vẫn nằm dưới giới hạn đó. Đây không phải bảo đảm tuyệt đối với mọi cấu hình Python hoặc chương trình gọi từ một stack đã rất sâu. Không cần thay đổi giới hạn đệ quy cho bài này.

Độ phức tạp (tính mỗi phép toán số nguyên là một bước):

| Hàm | Thời gian | Bộ nhớ phụ (kể cả call stack) |
|---|---|---|
| balance_after | O(m), m là số tháng | O(m), tối đa 601 tầng khi m = 600 |
| months_to_reach | O(t), t là số tháng cần xét; tối đa 600 bước tính lãi | O(t), tối đa 601 tầng |
| yearly_table | O(y), y là số năm; 12 phép tính lãi mỗi năm | O(y) cho stack và danh sách kết quả; tối đa y + 12 tầng của hai hàm kết hợp khi y >= 1 |

Kiểm thử tham khảo trên Python 3.13.5:

| Dữ liệu | Kết quả mong đợi | Kết quả chạy |
|---|---|---|
| 100.000.000 đồng, 650 điểm cơ bản, 12 tháng | 106.697.178 đồng | 106.697.178 đồng |
| 100.000.000 đồng, 650 điểm cơ bản, mục tiêu 120.000.000 | 34 tháng | 34 tháng |
| Mục tiêu bằng tiền gửi | 0 tháng | 0 tháng |
| 1.000.000 đồng, lãi 0%, mục tiêu 2.000.000 | Báo số dư không tăng | Đúng |
| 100.000 đồng, 1 điểm cơ bản, mục tiêu 200.000 | Báo số dư không tăng do lãi làm tròn về 0 | Đúng |
| 1.000.000 đồng, 650 điểm cơ bản, mục tiêu 10.000.000.000 | Báo cần hơn 600 tháng | Đúng |
| 1.000.000 đồng, 650 điểm cơ bản, mục tiêu 25.562.833 | 600 tháng | 600 tháng |
| 100.000.000 đồng, 650 điểm cơ bản, 3 năm | [106697178, 113842881, 121467143] | [106697178, 113842881, 121467143] |

Đã kiểm thử độc lập theo các điều kiện của 6 mục trên GitHub; chưa chạy trực tiếp tệp `kiem_tra.py` gốc vì môi trường không tải được tệp đó. Đây là tài liệu tham khảo; đề yêu cầu AI-0 nên người học cần tự triển khai và kiểm tra lại theo quy định.
