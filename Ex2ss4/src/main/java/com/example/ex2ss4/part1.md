| Tiêu chí              | POST                            | PUT                                                       |
| --------------------- | ------------------------------- | --------------------------------------------------------- |
| Mục đích              | Tạo mới tài nguyên              | Tạo mới hoặc cập nhật toàn bộ tài nguyên tại URI xác định |
| URI                   | Server quyết định ID tài nguyên | Client thường biết trước ID                               |
| Idempotent            | Không idempotent                | Có idempotent                                             |
| Gọi lặp lại nhiều lần | Có thể tạo nhiều dữ liệu mới    | Kết quả vẫn như nhau                                      |
| Khi nào dùng          | Tạo mới dữ liệu                 | Update hoặc replace dữ liệu                               |


Đồng nghiệp B đúng.

Vì nghiệp vụ hiện tại là:

tạo mới đơn hàng
server tự sinh orderId
client không biết trước ID