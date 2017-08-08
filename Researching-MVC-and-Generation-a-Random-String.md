# Kết quả Research Build MVC Template và Random 6-char String.
1. ## Build MVC Template:	
* Mô hình MVC truyền thống thường sử dụng URL để truyền tham số controller và action để thực hiện tác vụ.
* Ví dụ: URL: cus.dev.cybozu.xyz?c=main&a=index 
 	Sẽ gọi controller main và action index. <br>
  => Project của mình chỉ sử dụng 1 action cơ bản và hạn chế trong việc sử dụng URL (URL càng gọn, càng tốt)  nên Lộc sẽ rút gọn bớt class Controller sao cho phù hợp với yêu cầu.
* Lộc đã build 1 template MVC và up lên github.
* **Cơ chế:**
  - Mỗi request đến server đều được file index.php xử lý, nếu có 1 request đến 1 file khác không được public thì sẽ bị báo lỗi 404 hoặc 403.
  - Trong file index.php sẽ tùy vào request mà gọi đến các action của các controller để xử lý:
```
    if($_SERVER['REQUEST_URI'] === '/' || $_SERVER['REQUEST_URI'] === '/index.php') {
    	if(isset($_POST['submit'])){
    	    $controllerObject = new URL_Controller();
            $controllerObject->inputAction();
    	}
    	else{
    	    $controllerObject = new URL_Controller();
            $controllerObject->indexAction();
        }
    }
    else{
      	$controllerObject = new Access_Controller();
      	$controllerObject->indexAction();
    }
```
  - Khi URI chỉ là `/index.php` hoặc `/` thì sẽ gọi URL_Controller xử lý. Nếu user nhập đằng sau dấu `/` kí tự nào đó thì sẽ được xử lý bởi Access_Controller.
  - URL_Controller có chức năng xử lý các tác vụ như tạo link rút gọn và load trang chính của project.
  - Access_Controller có chức năng xử lý các tác vụ kiểm tra URI, nếu URI là key thì sẽ redirect tới trang web gốc, nếu URI là key và dấu + thì sẽ chuyển tới trang phân tích data.
2. ## Random 6-char String
* Về tác vụ sinh 1 chuỗi 6 kí tự random thì Lộc cũng tìm hiểu được một cách: <br>
![code random string 1](http://imgur.com/ww97N6T.png)
* Ngoài ra, anh Nam cũng recommend một solution sử dụng hàm str_shuffle: <br>
![code random string 2](http://imgur.com/Q2DPNWl.png)

