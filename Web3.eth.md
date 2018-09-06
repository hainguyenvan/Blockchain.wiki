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
