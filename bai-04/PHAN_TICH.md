# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance  | Gọi tiếp                       | Giá trị trả về |
|---   |---       |---                             |---
| 1    | 1.000.000|Gọi months_to_goal(1800000, ...)|Gặp lỗi TypeError (None + 1)
| 2    | 1.800.000|Gọi months_to_goal(2600000, ...)| 
| 3    | 2.600.000|Gọi months_to_goal(3400000, ...)| 
| 4    | 3.400.000|Gọi months_to_goal(4200000, ...)|Thực hiện None + 1 -> TypeError
| 5    | 4.200.000|Gọi months_to_goal(5000000, ...)|None
|6     | 5.000.000|Chạm trường hợp cơ sở (balance == goal)|
Tầng trả về None và lý do; vì sao lỗi là TypeError:
- Tầng 5 trả về None. Sau khi nhận giá trị 0 từ tầng 6, tầng 5 tính biểu thức months_to_goal(...) + 1 thành 1 nhưng lại quên từ khóa return. hàm kết thúc mà không có lệnh return sẽ mặc định trả về None.
- Khi điều khiển quay về Tầng 4, phép cộng + 1 cố gắng cộng một số nguyên với giá trị trả về của tầng 5, dẫn đến lỗi TypeError
## 2. Điều kiện balance == goal và cơ sở đúng
- Điều kiện balance == goal có bao giờ đúng không? Không bao giờ. Số dư tăng qua các tháng lần lượt là: 0 -> 300.000 -> 600.000 -> 900.000 -> 1.200.000 -> 1.500.000 ... Số dư nhảy vượt qua mốc 1.000.000 mà không bao giờ bằng chính xác 1.000.000.
- Hàm không bao giờ dừng lại ở trường hợp cơ sở, tiếp tục gọi đệ quy vô hạn cho đến khi tràn ngăn xếp và báo lỗi RecursionError.
- Cách sửa cơ sở: Đổi điều kiện dừng từ bằng (==) sang lớn hơn hoặc bằng (>=):
    if balance >= goal:
        return 0
## 3. Góp 0đ: kiểm tra cần thêm
Lời gọi đệ quy có tiến về cơ sở không? 
- Không.
- Khi monthly == 0, balance giữ nguyên không đổi qua mọi lần gọi nên không bao giờ tiến tới goal.
- Khi monthly < 0, balance ngày càng giảm, đi ngược ra xa goal.
- Cả hai trường hợp đều chạy vô hạn và gây RecursionError.
Cần kiểm tra gì, đặt ở đâu?
- Cần bổ sung điều kiện: if monthly <= 0: return None.
- Vị trí đặt: Đặt ngay sau kiểm tra if balance >= goal: return 0. Nhờ vậy, nếu người dùng đã đủ hoặc vượt mục tiêu ngay từ đầu thì hệ thống vẫn trả về 0 tháng (kể cả khi mức góp đang để 0đ); còn nếu chưa đủ tiền mà monthly <= 0 thì trả về None để nhắc tăng mức góp.
## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError
- Số tầng đệ quy cần dùng: Cần 100.000.000 / 50.000 = 2.000 bước cộng, cộng thêm 1 lời gọi cuối chạm cơ sở -> tổng cộng 2.001 tầng đệ quy.
- Vì sao vẫn báo RecursionError: Giới hạn độ sâu ngăn xếp đệ quy mặc định của Python (sys.getrecursionlimit()) là 1.000 tầng. Khi số lời gọi lồng nhau vượt quá 1.000, Python ngắt chương trình và báo RecursionError
## 5. Cách vòng lặp; so sánh bộ nhớ phụ

| Cách | Bộ nhớ phụ |
|---       |---|
| Đệ quy   |O(n) |
| Vòng lặp |O(1) |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)
- Nguy cơ sập tiến trình (Segmentation Fault / Stack Overflow): sys.setrecursionlimit() chỉ nâng ngưỡng giới hạn của trình thông dịch Python chứ không mở rộng kích thước ngăn xếp thực tế mà hệ điều hành cấp cho luồng chạy. Nếu người dùng nhập mục tiêu rất lớn , ngăn xếp C bên dưới sẽ bị tràn và làm sập toàn bộ tiến trình dịch vụ mà không thể dùng try-except để cứu vãn.
- Lãng phí tài nguyên trên hệ thống chịu tải cao: Tính năng Heo đất phục vụ đồng thời rất nhiều người dùng MoMo; việc tạo hàng chục nghìn stack frame cho mỗi lượt tính toán vừa tốn RAM vừa chậm hơn nhiều so với vòng lặp O(1).
