## 1. Namespace:
Đặt tên cho 1 lớp, 1 hằng hoặc 1 hàm để gọi từ file khác.
## 2. Ưu điểm
Giải quyết tình trạng tên các Class trùng nhau khi nhiều người làm 1 dự án.
## 3. Cách dùng:
Để khai báo namespace trong PHP: trên đầu file ta đặt

`namespace Name;`

Sau khi tạo 1 namespace thì các class khác không gọi nó như thông thường được nữa.

Trong class cần implpement phương thức từ 1 class khác, ta dùng:

`use Name\tên_class_muốn_gọi;`

use sẽ được đặt dưới namespace. Nếu tên định danh quá dài, có thể dùng từ khóa **AS** để định danh chúng.
`use MyFolder\MyNameSpaceOfApplication AS Base ;`

### Cách dùng:
file: Test1.php 
```php
<?php 
namespace Sysout; 
class demo{ 
    public function __construct(){ 
        echo "hello"; 
    } 
} 
const HELLO="XIN Chao";
```
file: Test2.php
```php
<?php 
namespace MyApplication; 
require 'Test1.php'; 
use Sysout; 
class testing{ 
    public function call(){ 
        $a= new Sysout/demo; 
    } 
} 
$a= new testing; 
$a->call();
```
**Giải thích:**
Test1.php được đặt namespace là: Sysout

Test2.php được đặt namespace là: MyApplication

Tại Test2.php muốn gọi tới hàm demo() trong Test1.php thì cần:

- require 'Test1'.php;
- use Sysout: gọi namespace của Test1.php
- gọi hàm demo bằng cách: 
        `$a= new Sysout/demo;`


