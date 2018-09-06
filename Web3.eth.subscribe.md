> web3.eth.subscribe dùng để lắng nghe các event trong blockchain
## subscribe
```
web3.eth.subscribe(type [,options] [,callback])
```
Dùng để lắng nghe các event của blockchain của blockchain

## clearSubscriptions
```
web3.eth.clearSubscriptions()
```
Xóa subscriptions

## subscribe("pendingTransactions")
```
web3.eth.subscribe('pendingTransactions' [,callback])
```
Đăng ký nghe sự kiện các transaction pending
## subscribe("newBlockHeaders")
```
web3.eth.subscribe('newBlockHeaders' [, callback])
```
Lắng nghe sự kiện khi có một block mới được thêm vào
## subscribe("syncing")
```
web3.eth.subscribe('syncing' [,callback]);
```
Lắng nghe sự kiện đồng bộ block