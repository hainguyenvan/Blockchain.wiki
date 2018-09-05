## Getting Started
* Web3.js là một thư viện của java script để có thể kết nối đến các function của hệ thống ethereum
  * **web3-eth** - Dùng cho ethereum blockchain và smart contract
  * **web3-shh** - Dùng cho giao việc giao tiếp p2p và broadcast trong mạng blockchain
  * **web3-bzz** - Kho lưu trữ phi tập trung
  * **web3-utils** - Chứa các hàm hữu ích để dùng cho phát triển ứng dụng DAPP
## Web3
* Web3 là một class, gồm các thành phần
```
var Web3 = require('web3');
> Web3.utils
> Web3.version
> Web3.givenProvider
> Web3.providers
> Web3.modules
```
### Web3.modules
* Trong Web3.modules gồm
  * Eth - Function - Dùng để  tương tác với Ethereum
  * Net - Function -  Dùng để tương tác với các thuộc tính của mạng Ethereum
  * Personal - Function -  Dùng để tương tác với các account của ethereum
  * Shh - Function - Dùng để tương tác với mạng p2p
  * Bzz - Function - Dùng để tương tác với swarm  network
### Web3 object
* Là một module mà chứa tất cả các ứng như:web3.eth, web3.shh, web3. bzz, web3.utils, web3.version

## Ref
* https://web3js.readthedocs.io/en/1.0/getting-started.html