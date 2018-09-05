## Note
* 101 Solidity
```
// Phiên bản sẽ dùng để compiler code solidity
pragma solidity  ^0.4.19;

contract SimpleBank {
  // "private" các hợp đồng khác không thể truy cập được biến này
  mapping (address => uint) private balances;
  
  // "public" các hợp đồng khác cũng có thể truy cập được biến này
  address public owner;

  // "Events" phát ra cho client
  event LogDepositMade(address accountAddress, uint amount);

  // constructor - Sẽ thực thi khi hợp đồng được triển khai
  constructor () public {
      owner = msg.sender;
  }

  // Khi một hàm muốn nhận ether từ một smart contracts khác thì cần định nghĩa hàm là payable
  function deposit() public payable returns (uint) {
     // Kiểm tra đầu vào với hàm require
     require((balances[msg.sender] + msg.value) >= balances[msg.sender]);

     balances[msg.sender] += msg.value;
     
     emit LogDepositMade(msg.sender, msg.value);
     return balances[msg.sender];
  }
}

```
* Now, the basics of Solidity
```
1. DATA TYPES AND ASSOCIATED METHODS

uint x; // Là kiểu dữ liệu số nguyên không dấu
int constant a = 8; // Định nghĩa một hằng số
int256 consstant a = 8; // Định nghĩa là một hằng số và có sử dụng 256 bits
uint constant VERSION_ID = 0x123A1; // Định nghĩa một hằng số hex
int256 public a = 8; // Định nghĩa một biến public có thể truy cập ở bên ngoài hợp đồng

assert (c >= a); // Dùng để check input
string n = "Hello"; // Kiểu dữ liệu dạng chuỗi
var a = true; // Phù hợp với bất kỳ kiểu dữ liệu nào

2. DATA STRUCTURES
// Arrays
bytes32[5] nicknames; // static array
bytes32[] names; // dynamic array
names.length; // Lấy về độ dài của mảng
names.length = 1;// Xét độ dài của mảng bằng 1
uint x[][5]; // khai báo một mảng gồm có 5 phần tử và 5 mảng này là mảng động

// Kiểu dữ liệu dạng từ điển
mapping (string => uint) public balances;
balances["charles"] = 1;

// Chúng ta có thể khai báo các mapping lồng nhau
mapping (address => mapping (address => uint)) public custodians;

// To delete
delete balances["John"];
delete balances; // Xóa hết các phân tử trong mảng

// Structs
struct Bank {
  address owner;
  uint balance;
}
Bank b = Bank ({owner: msg.sender, balance: 5});
// or
Bank b = Bank(msg.sender,5);
c.balance = 5; // Xét lại giá trị balance
delete b; // Xóa b

// Enums
enum State {CREATED, LOCKED, INACTIVE}
// memory - Dữ liệu chỉ lưu trữ tạm thời, khi thoát khơi function thì không còn dữ liệu nữa
// storage - Dữ liệu vẫn được lưu trữ khi hợp đồng được thực thi
// Mặc định là storage

3. Simple operators
// Các toán  tử với bit

4. Global Variables of note
// **this**
this; // Địa chỉ của contract
this.balance;
this.someFunction();// Gọi function

// ** msg - Nhận tin nhắn hiện tại từ hợp đồng **
msg.sender; // Địa chỉ của người gửi
msg.value; // Số ethe đã gửi, đơn vị tính là wei(1eth = 10^18 wei)
msg.data; // Dữ liệu trong msg
msg.gas; // gas con lại

// ** tx - This transaction **
tx.origin; // Địa chỉ của người gửi transaction
tx.gasprice; // Gas price of transaction

// ** block - Thông tin của block hiện tại **
now; // Thông tin thời gian của block

block.number; // Vị trí của block hiện tại trong chains
block.difficulty; // Hằng số difficulty
block.blockhash(1); // Trả về hash của block hiện tại
block.gasLimit();

5. FUNCTIONS AND MORE
A. Functions
* Tất cả các function mà nhận eth thì bắt buộc phải được định là payable
B. Event
C. Modifier

6. BRANCHING AND LOOPS

7. OBJECTS/CONTRACTS
A. Calling external contract
contract InfoFeed {
  funtion info() returns (uint ret) {return 42;}
}
contract Consumer {
  InfoFeed feed;
}

B. Inheritance (Kế thừa)
contract MyContract is abc {
  // Ghi đè function
  function z() {
    // do some thing !
  }
}
C. Import
import "filename";
import "github.com/ethereum/test.sol";

8. OTHER KEYWORDS
A. Selfdestruct
selfdestruct(SOME_ADDRESS);

9. CONTRACT DESIGN NOTES

10. OTHER NATIVE FUNCTIONS

11. SECURITY

12. LOW LEVEL FUNCTIONS

13. STYLE NOTES

14. NATSPEC COMMENTS
```

## Ref
* https://learnxinyminutes.com/docs/solidity/
* https://medium.com/@robbertvermeulen/learn-solidity-the-ethereum-smart-contract-programming-language-7f106fc26d6
* https://solidity.readthedocs.io/en/v0.4.24/index.html