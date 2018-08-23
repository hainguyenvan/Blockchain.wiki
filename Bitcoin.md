## What is Bitcoin ?
> Phân biệt tiền mã hóa và tiền ảo
### Tiền mã hóa
* Thường không có tổ chức phát hành
* Việc phát hành tiền dựa vào thuật toán mã hóa
EX: Bitcoin thì không có tổ chức nào phát hành thêm được bitcoin. Bitcoin được sinh ra dựa trên thuật toán mã hóa thông qua quá trình gọi là **đào**
### Tiền ảo
* Có tổ chức đứng ra phát hành
* Thích phát bao nhiêu cũng được
EX: Zing xu do VNG phát hành để dùng trong các sản phẩm game

### Bitcoin
* Bitcoin là hệ thống tiền điện tử ngang hàng cho phép người dùng gửi qua mạng internet một các trực tiếp (không thông qua một bên trung gian tài chính nào) bằng cách sử dụng một **proof-of-work blockchain**
* Tổng số tiền mà bitcoin sinh ra là 21 triệu
* 10 phút sẽ sinh gia thêm một block mới
* Mỗi một block được sinh ra thì sẽ sinh ra được 50Btc (Số tiền thưởng này sẽ giảm đi một nửa sau mỗi 4 năm)
### Các loại ví trong bitcoin
* **Fullnode wallet** - Tải toàn bộ blockchain về
* **SPV wallet** - Chỉ tải phần blockchain (Thường thì tải block head)
* **Light wallet** - Không tải blockchain mà sử dụng dịch vụ của bên thứ 3
### Các tạo một transaction trong bitcoin
* Khi người dùng tạo một transaction thì nó sẽ gửi đến một con full node nào đó, còn này nó sẽ broadcast cái transaction này lên mạng của bitcoin, và một khi cái transaction đã được broadcast nên mạng bitcoin thì không có cách nào hủy được nó. Các transaction này được gọi là unconfirm transaction (vì nó chưa được gắn vào một block cụ thể nào cả).
* Trong mạng block sẽ có các miner sẽ làm nhiệm vụ xác nhận các transaction của chúng ta. Nếu transaction hợp lệ nó sẽ đưa vào một block.
```
Kích thước block: 1MB
Kích thước tx: khoảng 250 bytes
Phí được tính dựa trên kích thước của transaction
```
* Sau khi transaction đã được bỏ vào block thì sẽ đếm xem đằng sau block đó có bao nhiêu block khác sau đó công thêm 1. Những block được gọi là an toàn thì nó thường sẽ có 6 người confirm (đằng sau nó có 6 block)
* Trong hệ thống bitcoin thì nó sẽ không lưu số dư tài khoản. Để có thể tính ra được số dư tài khoản thì sẽ phải thống kê qua các transaction

## Mining
> Đã bao giờ bạn tự hỏi là quá trình mining trên blockchain được hoạt động như thế nào. Dưới đây là các mà tạo ra một block mới

![](https://cdn-images-1.medium.com/max/800/1*S9Mv3bEQ7BcX12mX6LI_pQ.png)
* Khi một block được thêm vào blockchain thì tất cả các miner sẽ bắt đầu lại việc tìm ra block mới (tất cả các miner cùng nhau miner một block)
* Khi một transaction được tạo ra thì nó sẽ đưa lên mạng và được lưu trữ tạm thời và transaction đó gọi là **unconfirm**. Trước khi transaction được broadcast nên mạng blockchain thì nó sẽ kiểm tra xem giao dịch này có hợp lệ không thì mới broadcast. Sau khi transaction được broadcast lên mạng thì các miner sẽ thực hiện việc đào (Đó là thực thi thuật toán PoW or PoS).Sau khi đào được block thì sẽ broadcast nó nên mạng blockchain và sẽ nhận được một số lượng coin

## Ref
* https://www.youtube.com/watch?v=rCP8UHqMRyQ
* https://bitcoin.org/bitcoin.pdf
* https://bitcoin.stackexchange.com/questions/32237/how-are-transactions-broadcast-to-the-rest-of-the-network
* https://medium.com/coinmonks/how-a-miner-adds-transactions-to-the-blockchain-in-seven-steps-856053271476
