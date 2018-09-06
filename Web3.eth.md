## defaultAccount
```
web3.eth.defaultAccount
```
Defaul này được sử dụng cho mặc định **from**

### Property
**String** - 20 bytes (mặc định sẽ là **undefined**)
### Example
```
web3.eth.defaultAccount;
> undefined

// Xét default account
web3.eth.defaultAccount = '0x01121212121';
```

## defaultBlock
```
web3.eth.defaultBlock
```
### Property
Default block chứa các tham số
* Number - Index của block
* Genesis - String :  Block genesis
* Latest - String: Block cuối cùng trong Blockchain
* Pending - String: Trạng thái block đang chờ mining

Mặc định sẽ là **latest**
### Example
```
web3.eth.defaultBlock;
> "latest"

// Xét một default block
web3.eth.defaultBlock = 231;
```

## getProtocolVersion
```
web3.eth.getProtoclVersion([callback])
```
Trả về phiên bản giao thức đang được sử dụng trên các node
### Returns
Trả về một String
### Example
```
web3.eth.getProtocolVersion().then(ver => {
  console.log(ver);
})
> 63
```
## isSyncing
```
web3.eth.isSyncing([callback])
```
Kiểm nếu một node hiện tại đã đồng bộ hay chưa
### Returns
```
web3.eth.isSyncing()
.then(console.log);

> {
    startingBlock: 100,// Vị trí block bắt đầu đồng bộ
    currentBlock: 312, // Vị trí hiện tại của block
    highestBlock: 512, // Số  block ước tính cần đồng bộ
    knownStates: 234566, // Số block cần đồng bộ
    pulledStates: 123455 // Đã đồng bộ được bao nhiêu block
}
```
## getCoinbase
```
getCoinbase([callback])
```
Trả về địa chỉ của người đã tìm ra được block đó
### Example
```
web3.eth.getCoinbase().then(console.log);
> "0x01121332"
```
## isMining
```
web3.eth.isMining([callback])
```
Trả về trạng thái một node có phải là một miner hay không
### Example
```
web3.eth.isMining().then(console.log);
> true
```
## getHashrate
```
web3.eth.getHashrate([callback])
```
Trả vể một số chính là thời gian trên một giây để tìm ra được mã hash
### Example
```
web3.eth.getHashrate().then(console.log);
> 43677
```
## getGasPrice
```
web3.eth.getGasPrice().then(console.log);
```
Trả về giá gas

## getAccounts
```
web3.eth.getAccounts([callback])
```
Trả về tất cả các accounts
### Example
```
web3.eth.getAccounts().then(console.log)
> ["0x11f4d0A3c12e86B4b5F39B213F7E19D048276DAe", "0xDCc6960376d6C6dEa93647383FfB245CfCed97Cf"]
```
## getBlockNumber
```
web3.eth.getBlockNumber([callback])
```
Trả về số của block hiện tại
### Example
```
web3.eth.getBlockNumber().then(console.log)
> 2744
```

## getBalance
```
web3.eth.getBalance(address[,defaultBlock][,callback])
```
### Returns
Trả về một String là số dư của address
### Example
```
web3.eth.getBalance("0x0112133432").then(console.log);
> "1000000000000"
```
## getStorageAt
```
web3.eth.getStorageAt(address, position [,defaultBlock][,callback])
```
Trong đó
* adderrs - Địa chỉ
* position - Là vị trí lưu
### Example
```
web3.eth.getStorageAt('0x077877787', 0).then(console.log);
> "0x08989"
```
## getCode
```
web3.eth.getCode(address [,defaultBlock] [, callback]);
```
Trả về code của một địa chỉ
### Example
```
web3.eth.getCode("0x0787887").then(console.log);
> "0x00000098999"
```
## getBlock
```
web3.eth.getBlock(blockHashOrBlockNumber [, returnTransactionObjects] [, callback])
```
Trả về block

## getBlockTransactionCount
```
web3.eth.getBlockTransactionCount(blockHashOrBlockNumber [, callback])
```
Trả về sô transaction có trong block
### Example
```
web3.eth.getBlockTransactionCount("0x0112133232").then(console.log)
> 1
```
## getUncle
```
web3.eth.getUncle(blockHashOrBlockNumber, uncleIndex [, returnTransactionObjects] [,callback])
```
Trả về một block uncle ở vị trí index
### Example
```
web3.eth.getUncle(500,0).then(console.log);
```
## getTransaction
```
web3.eth.getTransaction(transactionHash [, callback]);
```
Trả về một transaction phù hợp với transaction hash
### Example
```
web3.eth.getTransaction('0x0121212121').then(console.log);
```
## getTransactionFromBlock
```
getTransactionFromBlock(hashStringOrNumber, indexNumber [,callback])
```
Trong đó
* hashStringOrNmber - Chính là hash của block
* indexNumber - Chính là vị trí transaction trong block
### Example
```
web3.eth.getTransactionFromBlock('0x00121332',0).then(console.log)
```

## getTransactionReceipt
```
web3.eth.getTransactionReceipt(hash [,callback])
```
Trả về receipt của một giao dịch

## getTransactionCount
```
web3.eth.getTransactionCount(address [, defaultBlock] [, callback])
```
Trả về số giao dịch mà được gửi từ địa chỉ address
### Example
```
web3.eth.getTransactionCount('0x0112').then(console.log);
> 1
```
## sendTransaction
```
web3.eth.sendTransaction(transactionObject [, callback])
```
Dùng để gửi các transaction trong mạng
### Example
```
// using the callback
web3.eth.sendTransaction({
    from: '0x01213323'
    data: code // deploying a contract
}, function (err, hash) {
})

// using the promise
web3.eth.sendTransaction({
  from: '0x001131331',
  to: '0x08888',
  value: '1000000000'
}).then(function(receipt) {})
```
## sendSignedTransaction
```
web3.eth.sendSignedTransaction(signedTransactionData [, callback]);
```
Gửi giao dịch đã ký
## sign
```
web3.eth.sign(dataToSign,address [,callback])
```
Sign lên dữ liệu
## signTransaction
```
web3.eth.signTransaction(transactionObject, address [, callback])
```
Sử dụng hàm này để ký lên một giao dịch
## call
```
web3.eth.call(callObject [, defaultBlock] [,callback])
```
* Một tin nhắn được gọi trong một block
## estimateGas
```
web3.eth.estimateGas(callObject [, callback])
```
Thực thi một message or transaction và trả về tổng số gas đã sử dụng
## getPastLogs
## getWork
## submitWork
```
web3.eth.submitWork(nonce, prowHash, digest, [callback])
```