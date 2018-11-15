## 1. Introduction

* Ethereum là một nền tảng để xây dựng các ứng dụng phi tập trung. Giống như Bitcoin thì Ethereum cũng không có một tổ chức nào đứng ra quản lý và sở hữu, nhưng ethereum có tính mở rộng và dùng để phát triển các ứng dụng phi tập trung
* Blockchain là một hệ thống phân tán, nó gom nhóm các giao dịch và gom các giao dịch vào một block, tại một thời điểm thì chỉ có một block được tạo ra
* Bên trong một block thì có
  -> Bằng chứng cho việc tìm ra block
  -> Có chứa hash liên kết đến block trước đó

#### Ethereum Vitual Machine (EVN)

* EVN là máy ảo Etherum dùng để thực thi các smart contracts

#### How does Ethereum work ?

* Trong ethereum có tồn tại 2 loại account là
  * Externally Owned Accounts (EOAs) thì có một private key
  * Contract Account: account dùng cho smart contracts

## 2. Ethereum Clients
* Có một số tools như
  * go-ethereum (go)
  * parity (rust)
  * cpp-ethereum (c++)
  * pyethapp (python)
  * ethereumj-lib (javascript)
  * Ethereum(J) (java)
  * ruby-ethereum (Ruby)
  * ethereumH (Haskell)

## 3. Connecting to Ethereum Clients

* Có một tools giúp chung ta có thể kết nối với hệ thống Ethereum
  * web3.js (JavaScript)
  * web3j (Java)
  * Nethereum (C#.Net)
  * ethereum-ruby

## 4. Account Management

#### Accounts

* Có 2 loại account đó là
  * Externally owned accounts (EOAs): thì sẽ tập chung vào accounts
  * Contract accounts thì sẽ tập chung vào contracts
* Accounts sử dụng public key để ký nên các transaction

#### Keyfiles

* Một account thì thường được định nghĩa bởi một public key và private key. Accounts thì có chứa một địa chỉ có độ dài là 20 bytes. Private key/address sẽ được mã hóa vào **keyfile**. Keyfile là một file text có định dạng JSON và bạn có thể sửa nội dung của nó

#### Creating an account

* Khi bạn gửi transactions từ một account thì sẽ bao gồm: ether, keyfile, password

## 5. Ether

#### What is ether ?

* Ether là một tiền thuật toán dùng để trả phí cho máy EVN khi thực một smart contracts

#### Donominations

* Ethereum sử dụng một đơn vị là ether. Đơn vị nhỏ nhất của ether là wei (1 ether = 10^18 wei)

## 6. The Ethereum network
#### Connecting to the Network
* Public, private, and consortium blockchains
  * **Public blockchians**
  * **Consortium blockchain**: Là một dạng blockchain mà quá trình đồng thuận sẽ được chỉ định cho các nodes được yêu cầu