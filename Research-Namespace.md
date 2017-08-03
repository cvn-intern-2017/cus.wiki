##1. Namespace:
##2. Ưu
## 3. Cách dùng:
Để khai báo namespace trong PHP: trên đầu file ta đặt

`namespace Name;`

Sau khi tạo 1 namespace thì các class khác không gọi nó như thông thường được nữa.
Trong class cần implpement phương thức từ 1 class khác, ta dùng:

`use Name\tên_class_muốn_gọi;`

use sẽ được đặt dưới namespace.
1 cách tổng quát:

        <?php
        namespace nguoilon;

        include 'ConNguoi.php';

        use connguoi\ConNguoi;

        class NguoiLon extends ConNguoi{
    //code
}


