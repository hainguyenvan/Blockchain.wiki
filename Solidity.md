## Data location
* Dữ liệu trên Solidity thường được lưu trên memory hoặc file hệ thống

## What are the different data type ?
* Bool có 2 giá trị là true or false
* unit8, uint16, uint24,...,uint256 - Biểu diễn số nguyên không dấu 8 bits, 16 bits, 24 bits,...,256 bits.
* int8, int16, int24,.., int256 -  Dùng để biểu diễn số nguyên 8 bits, 16 bits, 24 bits,..,256 bits
* ufixedx8,... - Dùng để lưu chữ số thập phân
* address - Sử dụng 20 bytes để lưu dữ liệu dạng hexa. address có 2 kiểu: balance và send. blance sử dụng để kiểm tra một tài khoản và send.
* arrays - Mảng trong solidity có hỗ trợ 2 dạng là mảng tĩnh và mảng động và kiểu dữ liệu dạng bytes1, bytes2, bytes3
* strings
* structs - Solidity hỗ trợ kiểu structs
* enums - Solidity hỗ trợ kiểu dữ liệu enums
```
enum OS { Windows, Linux, OSX, UNIX}
```
* Mappings - Dùng để lưu dữ liệu dạng key và value
```
 contract sample {
   mapping (int => string) myMap;
   function smaple (int key, string value) {
       myMap[key] = value;
       mapping (int => string ) myMap2 = myMap;
    }
}
```
* var - Dùng để config cho các dữ liệu động mà không cố định kiểu. var không thể sử dụng với arrays và maps
* Control structures - Hỗ trợ  if, else, while, for, break, continue, return, ?
* Creating contracts using the new operator
```
contract sample1 {
  int a;
  function assign (int b) {
    a = b;
  }
}

contract sample2 {
   function sample2() {
      sample1 = new Sample1();
   }
}
```
* Exceptions
* External function call

## Features of contracts
### Visibility (Phạm vi truy cập của biến)
> Có các phạm vi truy cập biến: external, public, internal, private. Trong đó thì hàm thì mặc định là public, biến mặc định là internal.
* external - Chỉ có phạm vi trong contracts or transactions.Các sử dụng với từ khóa this.
* public - Bạn có thể truy cập ở bên ngoài đối tượng. Nó chỉ có phương thức get mà không có phức set
* internal
* private

### Function modifiers
### The fallback function
### Inheritance (Kế thừa trong solidity)
### The super keyword
>  Dùng để gọi đến phương thức của lớp cha
### Abstract contracts
### Libraries
> Viết thành file các thư viện bên trong các hợp đồng
### Returning multiple values
> Solidity hỗ trợ trả về nhiều kiểu dữ liệu khác nhau trong một hàm
```
contract sample
{
   function a() return (int a, string c) 
   { 
      return (1, "ss");
   }
   function b() {
      int A;
      string memory B;
      // A is 1 and B is "ss"
      (A, B) = a();
      // A is 1
      (A,) = a();
      // B is "ss"
      (,B) = a();
   }
}
```
### Importing other Solidity source file
> Solidity hỗ trợ chúng ta import source file
```
import "file-name"
or
import "file-name" as symbolName
```
### Globally available variables
### Block and transaction properties
* block.blockhash(uint blockNumber) returns (bytes32)
* block.coinbase (address) - Địa chỉ của minner
* block.difficulty
* block.gaslimit
* block.number
* block.timestamp
* msg.data
* msg.gas
* msg.sender
* msg.sig
* msg.value
* now
* tx.gasprice
* tx.origin

### Address type related
* Address có 2 kiểu
  * <address>.balance (uint256) - Blance of của địa chỉ
  * <address>.send (uint 256 amount) return (bool) - Gửi amount của wei đến address, trả về false nếu bị fail
### Contract related
* this - Chính là hợp đồng hiện tại
* selfdestruct (address recipient)
### Ether units
### Proof of existence, integrity, and ownership contract
### Compiling and deploying contracts




