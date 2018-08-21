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
* Có một cách để quản lý blockchain đó là hệ thống phân tán thay vì hệ thống tập trung. Blockchain là hệ thống mạng ngang hàng và cho phép mọi người có thể tham gia. Khi một người tham gia vào mạng thì họ sẽ lấy bản copy chain về máy. Mỗi máy tính như là một node
![](https://www.guru99.com/images/1/053018_0719_BlockchainT8.png)
* Khi có bất kỳ người dùng nào tạo ra một block thì nó sẽ push vào trong mạng. Mỗi node cần xác nhận để để khối mới này phù hợp với các block trong chain. Sau khi hoàn thành việc kiểm tra thì mỗi node sẽ block này vào chain của mình
![](https://www.guru99.com/images/1/053018_0719_BlockchainT9.png)
* Tất cả các nodes trong network thì tạo ra một sự đồng thuận. Các node mới sẽ bị từ chối nếu vi phạm luật đồng thuận
* Vì vậy để có thể giả mạo thành công thì bạn cần
  * Bạn cần giả mạo tất cả các block trên chain
  * Thực hiện lại proof-of-work
  * Kiểm soát hơn 50% trong mạng ngang hàng

## How Blockchain Transaction Works ?
![](https://www.guru99.com/images/1/053018_0719_BlockchainT10.png)
* **Step 1** - Khi có một người yêu cầu một giao dịch. Giao dịch đó có thể là: cryptocurrency, contracts, records or là bất cứ cái gì khác
* **Step 2** - Transactions đó sẽ được phát đến mạng p2p
* **Step 3** - Node sẽ validates giao dịch dựa vào các thuật toán
* **Step 4** - Một giao dịch hoàn thành thì sẽ thêm một block mới vào chain

## Why do we need Blockchain ?
> Đó là một lý do khiên công nghệ Blockchain trở lên phổ biến
* **Resilience - Khả năng phục hồi** - Blockchain có kiến trúc phân tán và luôn được mở rộng. Khi một node bị tấn công thì hệ thống vẫn có thể hoạt động được bình thương
* **Time reduction** - Trong nghành tài chính thì một giao dịch có thể nhanh chóng được xác minh mà không cần đến quá nhiều thủ tục và tất cả giao dịch được ghi lại trên blockchain
* **Raliability** - Blockchain là một bằng chứng và xác thực
* **Unchangeble transactions** - Khi một giao dịch đã thành công thì nó không thể bị thay đổi
* **Fraud prevention** - Chống gian lận
* **Security** - Bảo mật
* **Transparency** - Tính minh bạch
* **Collaboration** - Cho phép các bên giao dịch trực tiếp với nhau mà không cần thông qua bên thứ 3
* **Decentralized** - Tất cả các giao dịch đều được kiểm chứng

## Blockchain version
![](https://www.guru99.com/images/1/053018_0719_BlockchainT11.png)
### Blockchain 1.0: Currency
* Ứng dụng đầu tiên là cryptocurrrencies. Ứng dụng điển hình là Bitcoin
### Blockchain 2.0: Smart Contracts
* Chúng ta sẽ định nghĩa Smart Contracts, các chương trình sẽ thực thi bên trong blockchain. Nó như là một sự thay thế cho các hợp đông chuyền thống
### Blockchain 3.0: DApps
* DApps - Là ứng dụng phi tập chung.

## Blockchain Variants (Biến thể của Blockchain)
### Public
* Trong Blockchain thì ledgers được public trên internet. Nó cho phép mọi người có thể tham gia vào hệ thống và có thể xem các giao dịch
### Private
* Private chain thì nằm trong một tổ chức cá nhân. Chỉ những người có quyền mới có thể thêm các block và xác minh giao dịch

## Blockchain Use Case (Trường hợp sử dụng Blockchain)
> Các trường hợp sử dụng Blockchain 

## Bitcoin
> Là một ứng dụng phổ biến nhất của Blockchain
### What is Cryptocurrency ?
* Tiền điện tử nó tương tự như tiền USD nhưng nó được thiết kế để trao đổi thông tin thông qua một trình được thực hiện bởi các nguyên tắc mật mã nhất định
### What is Bitcoin ?

## Ref
* https://www.guru99.com/blockchain-tutorial.html#1