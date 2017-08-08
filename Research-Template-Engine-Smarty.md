# 1.Cài đặt Smarty vào project
Tải smarty tại trang web: http://www.smarty.net/download hoặc còn một cách hay hơn là dùng composer. (Có thể xem thêm ở bài viết Research Composer)

Trong folder **vendor/smarty**: sử dụng folder libs (hoặc folder demo nếu cần)

# 2.Xây dựng class CusSmarty riêng

Tạo file **Cus_Smarty.php** trong folder `lib` được koi là thư viện của project, đây là class cấu hình đường dẫn đến các folder có chức năng cụ thể trong smarty
```php
<?php
$this->setCompileDir(PATH_VIEW . '/templates_c/');
$this->setConfigDir(PATH_CONFIG);
$this->setCacheDir(PATH_SMARTY . '/cache/');
$this->setTemplateDir(PATH_VIEW . '/common/');
```
    PATH_SMARTY,PATH_VIEW,PATH_CONFIG,PATH_VIEW được định nghĩa trên ở file index.php

# 3.Sử dụng Smarty ở controller

Trước tiên, chúng ta cần quan tâm đến file `master_layout.tpl` trong folder `common`. Trong đó nó sẽ include:
* head.tpl
* foot.tpl
* navigation.tpl
* main.tpl: đây là file mà nếu ở controller gọi view nào thì file này sẽ include đường dẫn view đó vào kết hợp với 3 file trên tạo thành 1 page hoàn chỉnh.

Ở file **Base_Controller.php**:
* Gọi file cusSmarty.php đã cấu hình trên: `$this->smarty = new Cus_Smarty();`
* Cú pháp `assign`, `display`:
```php
<?php    
//parameter thứ nhất là biến của file .tpl, thứ 2 là biến của php     
assign('var', $var);
//nghĩa là gửi đường dẫn param2 thông qua biến view
assign('view', PATH_VIEW.'/'.$view.'/'.$view.'.tpl');
// gửi đến file master_layout.tpl
$this->smarty->display("master_layout.tpl");
```
