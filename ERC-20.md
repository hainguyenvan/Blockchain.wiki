## ERC-20 (Ethereum Request for Comment)
> Là một kỹ thuật được sử dụng trong hệ sinh thái Ethereum, nó định nghĩa là ra một chuẩn chung trong để phục vụ cho việc giao dịch các token.
### Chuẩn ERC-20
#### Optional
1. **string public constant name** - Là tên của token
2. **string public constant symbol** - Là tên viết tắt của một token
3. **uint8 public constant decimals** - Là số chữ số phần thập phân
#### Mandatory
1. **function totalSupply() public constant returns (uint totalSupply)** - Trả về tổng số token cung cấp
2. **function balanceOf(address _owner) public view returns(uint256 balance)** - Trả về số dư tài khoản của một account
3. **function transfer(address _to, uint256 _value) public returns (bool success)** - Gửi coin đến một địa chỉ được xác định
4. **function transferFrom(address _from, address _to, uint256 _value) public returns (bool success)** - Gửi coin từ một địa chỉ from đến địa chỉ to
5. **function approve(address _spender, uint256 _value) public returns(bool success)** - Hàm nay sử dụng để đi vay coin.
6. **function allowance (address _owner, address _spender) public view returns(uint256 remaining)** - Trả về số tiền đã đi vay từ địa chỉ spender


## Ref
* https://theethereum.wiki/w/index.php/ERC20_Token_Standard
* https://cointelegraph.com/explained/erc-20-tokens-explained
* https://en.wikipedia.org/wiki/ERC-20