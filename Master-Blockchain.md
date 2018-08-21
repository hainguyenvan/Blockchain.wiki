## What is Blockchain ?
Blockchain là một chuỗi (chain) chứa để chứa các block, mỗi một block thì có chứa các thông tin bên trong. Kỹ thuật này cho phép một block khi được tao ra thì không thể sửa đổi được nó tạo được sự minh bạch. Blockchain là một giao thức phần nên bắt buộc nên cần có mạng để có thể giao tiếp được với nhau nó bao gồm nhiều phần như: database, software ứng dụng, kết nối đến máy tính.

## What Blockchain is NOT !
![](https://www.guru99.com/images/1/053018_0719_BlockchainT1.png)

* Blockchain không phải là Bitcoin, nhưng nó là một kỹ thuật đứng đắng sau sự thành công của Bitcoin
* Bitcoin là tiền thuật toán và Blockchain là cuốn sổ cái để ghi lại các giao dịch để biết được ai đang sở hữu nó.
* Chúng ta không thể có bitcoin mà không cần đến blockchain. Nhưng chúng ta có thể có blockchain mà không cần có  bitcoin

## Blockchain Architecture
> Chúng ta sẽ tìm hiểu về kiến trúc của blockchain và các thành phần của nó
### What is a Block ?
![](https://www.guru99.com/images/1/053018_0719_BlockchainT2.png)
* Một Blockchain là một chain chứa các block và bên trong mỗi một block thì chứa các thông tin. Dữ liệu được lưu trữ bên trong một block
* Example: Một block của bitcoin thì có chứa: Sender, Receiver, number of bitcoins của giao dịch
![](https://www.guru99.com/images/1/053018_0719_BlockchainT3.png)
* Trong Blockchain thì block ban đầu được gọi là **Genesis block**. Giữa các block trong chain thì có thể linked đến các block trước nó.

### Understanding SHA256-Hash
* Một block có chứa một hash. Một hash nó như là định danh cho một chữ ký của một block. Nó rất hữu dụng để phát hiện khi có sự thay đổi về mặt dữ liệu. Hash được tạo ra từ các dữ liệu bên trong một block
![](https://www.guru99.com/images/1/053018_0719_BlockchainT4.png)
* Cấu tạo của một block
  * Data: Dữ liệu bên trong block.
  * Hash: Định danh cho một block
  * Hash of the previous block: Trỏ đến hash của block ngay trước nó
* Example: Chúng ta có một chuỗi chain và block1 là genesis block, block2 chứa hash của block1, block3 chứa hash của block2
![](https://www.guru99.com/images/1/053018_0719_BlockchainT5.png)
* Giải sử một attacker có thể thay đổi dữ liệu trong Block2. Tương ứng hash thay đổi. Nhưng Block3 lại chứa hash lần trước của Block2. Điều này làm cho tất cả các block trước đó là không hợp lệ. Vì vậy, thay đổi một block làm cho tất cả các block trong chain là không hợp lệ
![](https://www.guru99.com/images/1/053018_0719_BlockchainT6.png)

### Proof of Work
* Ngày nay máy tính có tốc độ xử lý rất cao và có thể tạo ra hàng nghìn hash trên 1s. Vì vậy những kẻ attacker có thể tạo ra một block mới và sau đó tính toán lại các block và biến nó thành chain hợp lệ.
* Để chánh vấn đề này thì blockchain sử dụng một định một thuật toán được gọi là Proof-of-Work. Nó là một thuật toán để làm chậm lại của việc tạo ra một block mới.
* Một Proof-of-Work là một bằng chứng cho sự lỗ lực công việc. Nhưng nó yêu cầu thời gian để tìm ra kết quả. Trong bitcoin thì nó mất gần 10 phút cho việc tạo ra một block mới.
![](https://www.guru99.com/images/1/053018_0719_BlockchainT7.png)
* Loại cơ chế này làm cho việc giả mạo trở lên khó khăn hơn và nếu bạn giả mạo một block thì bạn phải tính toán lại toàn bộ proof-of-work

### Distributed P2P Network


