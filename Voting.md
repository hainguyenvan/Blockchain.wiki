## Voting
> Hướng dẫn tạo ứng dụng DAPP Smart contracts Voting

### Setup ENV

* Node Package Manager (NPM)
```
$ node --version
$ npm --version
```
* Truffle Framework
```
$ npm install -g truffle
```
* Ganache
* Metamask

### Step by step
* Tạo một thư mục với tên là **voting**
* Tạo một template smart contracts từ truffle
```
$ cd voting
$ trufle unbox pet-shop
```
* Cấu trúc của một template smart contracts gồm

![](http://www.dappuniversity.com/project_directory.png)
 * **contracts directory** - Là thư mục chứa code của smart contracts
* **migrations directory** - Là thư mục chứa code để triển khải smart contracts vào blockchain
* **node_modules directory** - Là thư mục chứa tất cả các thư viện của Node
* **src directory** - Là thư mục chứa code client của ứng dụng
* **test directory** - Là thư mục chứa code test của ứng dụng
* **truffle.js** - Là file chứa config cuả smart contracts. Nó dùng để cấu hình xem smart contracts của chúng ta sẽ deploy lên blockchain nào
* Tạo một file **Votting.sol**
```
$ touch contracts/Voting.sol
```