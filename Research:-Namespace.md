## 1. Namespace:
Đặt tên cho 1 class, phương thức trong class để gọi từ file khác mà không cần include hay require nhiều lần.
## 2. Ưu
Giải quyết tình trạng tên các Class trùng nhau khi nhiều người làm 1 dự án.
## 3. Cách dùng:
Để khai báo namespace trong PHP: trên đầu file ta đặt

`namespace Name;`

Sau khi tạo 1 namespace thì các class khác không gọi nó như thông thường được nữa.
Trong class cần implpement phương thức từ 1 class khác, ta dùng:

`use Name\tên_class_muốn_gọi;`

use sẽ được đặt dưới namespace. Có thể đặt định danh cho namespace bằng "as".

### Cách dùng:
file: BaseService.php
```php
<?php
  namespace base;

  class BaseService{
}
```
file: Service.php
```php
<?php
  namespace Service;

  use base\BaseService as MyService;

  class Service extends MyService{
}
```
