![](http://i.imgur.com/zYp0IXb.png)
 ## **1. Thay đổi trong bảng URL:**
- Trong bảng này, ta sẽ thêm 1 field ID, field này có công dụng như field key_url trong thiết kế cũ, nó là primary key và set AUTO_INCREMENT(). 
- **Mục đích của sự thay đổi này:**
  - Trong bản thiết kế database cũ thì khi ta cần thêm 1 url mới vào bảng, ta cần phải:
    + Lấy last key của bảng.
    + Convert key này sang dạng thập phân, + thêm 1 và chuyển lại sang hệ 62.
    + Sau đó ta mới insert record mới về url được thêm vào bảng.
  - Khi thực hiện các thao tác như vậy, giả sử 2 user vào database cùng thời điểm, cùng lấy được last key tương tự nhau, sau đó user A insert vào database record mới trước, user B insert vào sau sẽ gây ra lỗi. 
  - Với bản thiết kế mới này, ta chỉ cần 1 tác vụ insert khi thêm 1 record url mới. Khi insert, t chỉ cần nhập vào link, còn các trường khác sẽ tự động được tính toán tại database server:
    + id: set auto_increment();
    + key_url: được tính toán bởi function định nghĩa tại database, convert từ id sang hệ 62.
    + created_time: được set mặc định là CURRENT_TIMESTAMP();
  => Do cơ chế của auto_increment(), ta không lo việc 2 user cùng insert 1 lúc sẽ có cùng id, ngoài ra với thiết kế này, ta cũng giảm thiểu được gấp đôi số lần thao tác với database.
 ## **2. Thay đổi trong bảng Access:**
- Trong thiết kế cũ, mỗi lần user access vào 1 link, thì ta sẽ phải thêm 1 record mới vào database để ghi nhận. Với thiết kế kiểu này, khi số lượng record quá lớn, database server có thể sẽ sập.
- Để tránh trường hợp này, ta thiết kế lại database mới. Ta record lại các lần access bằng cách ghi lại thời gian access vào cùng 1 field clicked_time. Mỗi khi 1 user access vào link đó thì ta sẽ update lại record access của link đó, thêm vào field clicked_time thời gian của lần access đó.
- Ví dụ:
 Giả sử ban đầu ta có record như sau: 

![](http://i.imgur.com/Mgp0syU.png)
- Khi user access vào link này trên cùng 1 browser, ta sẽ update lại record này, thêm thời gian mới vào clicked_time.

![](http://i.imgur.com/nbYJIik.png)