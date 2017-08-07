# 1. Composer là gì?
* Là công cụ quản lý thư viện trong php.
* Tự động tải code của các thư viện về thông qua một server nào đó.
* Cần khai báo tên và version của các thư viện mà bạn có sử dụng ở trong file cấu hình **composer.json** mà không cần phải tự tay chép code của nó vào project

# 2. Cài đặt Composer (window)
* tải về Composer-Setup.exe tại https://getcomposer.org/ sau đó cài như một phần mềm bình thường
* trong quá trình cài đặt có trỏ đến file php.exe đã cài sẵn trên máy tính
      nếu trong xampp: vào thư mục xampp/php/php.exe
* Kiểm tra đã cài đặt thành công hay chưa: mở CMD và dùng câu lệnh sau: `composer -v`

![](http://i.imgur.com/jSJFXYt.png)
# 3. Sử dụng

Trong thư mục gốc chúng ta tạo file `composer.json`:

```js
{
    "description": "Research Composer",
    "require": {
        "smarty/smarty": "~3.1.30"
    }
}
```
Trong đó:
* description: mô tả tên dự án
* **require**: phần này chứa danh sách các gói thư viện cần cho dự án, nó sẽ lấy từ server về, có 2 phần:
 * Trước dấu `:`:tên vendor/tên thư viện, ví dụ: `smarty/smarty`
 * Sau dấu `:`: phiên bản của thư viên, ví dụ: `~3.1.30`, có thể xem thêm **Chỉ định version cho các Package**

# 4.Chỉ định version cho các Package
 Thông thường, chúng ta ghi trực tiếp chính xác phiên bản cần sử dụng `3.3.20` hay `7.2.3` tuy nhiên nếu muốn thay đổi phiên bản khác, composer sẽ tải phiên bản mới nhất thỏa 1 số chuỗi trong các cách sau:
 * `>7.1` bất kì version lớn hơn 7.1 || `>7.2 <=7.5` chấp nhận lớn hơn 7.2 và 7.5 trở lại (bao gồm 7.5)
 * `2.3.*` sẽ bao gồm 2.3.0 đến < 2.4
 * `dev-master` sẽ tải phiên bản mới nhất, ko cụ thể con số, điều này có nguy cơ gặp bugs do ko tương thích version mới

**==> Đến đây,** chạy lên `composer install` ngay trong folder project của bạn.
Nó sẽ đưa tất cả dependencies của dự án vào thư mục mang tên **vendor** và thực hiện các công việc cần thiết khác. Cùng lúc đó nó sẽ tạo ra file **composer.lock** để biết là composer đã được thiết lặp tại folder mình và kiểm tra thử thư mục **vendor** xem sẽ thấy các thư viện đã được tải về và một file **autoload.php**

# 5.File composer.lock làm gì?
Công việc của nó là khóa lại các versions của các components đã sử dụng, điều này chắc chắn rằng mọi người làm việc với các versions giống nhau của các files. Ví dụ:

* Trong Project, người A sửa dụng phiên bản smarty `3.1.*`
* Lúc bấy giờ `3.1.11` là phiên bản mới nhất
* Tất nhiên version `3.1.11` đã được cài đặt và nó đưa vào trong lock file.
* Thời gian sau, người B khác tham gia cho dù cấu hình phiên `3.1.*`
* Version hiện tại của thư viện `3.1.30`
* Nhấn `composer install` nó vẫn tải về version `3.1.11` như lock file đã lưu hồi trước

Ngoài ra, ta cũng có thể sử dụng `composer update` để lấy các version mới nhất và ghi chúng vào file lock

     Chú ý: cần thận trọng trong việc dùng lệnh `conposer update` trực tiếp trong môi trường project sản phẩm.

# 6.Kết hợp autoload để dùng thư viện Smarty

```js
function __autoload($className){
    if(preg_match('/(_Model)$/',$className)) {
        $pathFile =  PATH_MODEL . $className . '.php';
    }
    else if(preg_match("/(_Controller)$/",$className)) {
        $pathFile =  PATH_CONTROLLER . $className . '.php';

    }
    else if($className === 'Browser'){
        $pathFile = PATH_LIB . 'Browser.php';
    }
    else if($className === 'Cus_Smarty') {
        $pathFile = PATH_LIB . 'Cus_Smarty.php';
    }
    else {
        $pathFile = "";
    }
    if(file_exists($pathFile)){
        include_once $pathFile;
    }
}
```
Cấu hình `PATH_LIB` đường dẫn đến folder `**vendor**/smarty/smarty/`
