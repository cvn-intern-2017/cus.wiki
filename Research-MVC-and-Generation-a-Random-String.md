# Kết quả Research Build MVC Template và Random 6-char String.
1. ## Build MVC Template:	
* Mô hình MVC truyền thống thường sử dụng URL để truyền tham số controller và action để thực hiện tác vụ.
* Ví dụ: URL: cus.dev.cybozu.xyz?c=main&a=index 
 	Sẽ gọi controller main và action index. <br>
  => Project của mình chỉ sử dụng 1 action cơ bản và hạn chế trong việc sử dụng URL (URL càng gọn, càng tốt)  nên Lộc sẽ rút gọn bớt class Controller sao cho phù hợp với yêu cầu.
* Lộc đã build 1 template MVC và up lên github.
2. ## Random 6-char String
* Về tác vụ sinh 1 chuỗi 6 kí tự random thì Lộc cũng tìm hiểu được một cách: <br>
![code random string 1](http://imgur.com/ww97N6T.png)
* Ngoài ra, anh Nam cũng recommend một solution sử dụng hàm str_shuffle: <br>
![code random string 2](http://imgur.com/Q2DPNWl.png)

