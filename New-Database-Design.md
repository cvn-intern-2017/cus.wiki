![](http://i.imgur.com/zYp0IXb.png)
# **1. Thay đổi trong bảng URL**

Trong bảng này, ta sẽ thêm 1 field ID, field này có công dụng như field key_url trong thiết kế cũ, nó là primary key và set AUTO_INCREMENT().

**Mục đích của sự thay đổi này:**
 * Trong bản thiết kế database cũ thì khi ta cần thêm 1 url mới vào bảng, ta cần phải:
  * Lấy last key của bảng.
  * Convert key này sang dạng thập phân, `+ thêm 1` và chuyển lại sang hệ 62.
  * Sau đó ta mới insert record mới về url vào bảng `url`.

 * Khi thực hiện các thao tác như vậy, giả sử 2 user vào database cùng thời điểm, cùng lấy được last key tương tự nhau, sau đó user A insert vào database record mới trước, user B insert vào sau sẽ gây ra lỗi vì 2 giá trị của **primary key** giống nhau.

 * Với bản thiết kế mới này, ta chỉ cần 1 tác vụ insert khi thêm 1 record url mới. Khi insert, ta chỉ cần nhập vào link, còn các trường khác sẽ tự động được tính toán tại database server:
    + id: set auto_increment();
    + key_url: được tính toán bởi function định nghĩa tại database, convert từ id sang hệ 62.
    + created_time: được set mặc định là CURRENT_TIMESTAMP()

```sql
FUNCTION `convert_10_to_62` (`id_num` INT) RETURNS CHAR(6)
BEGIN 
    DECLARE key_url CHAR(6);
    DECLARE remainder INT;
    DECLARE count_i INT;
    SET key_url = '';
    SET count_i = 0;
	WHILE count_i < 6  DO
        SET remainder = id_num % 62;
    	IF id_num > 0 THEN
        	SET key_url = CONCAT(convert_one_char(remainder), key_url);
        ELSE
        	SET key_url = CONCAT('0', key_url);
        END IF;
        SET id_num = ROUND(id_num / 62 - 0.5);
        SET count_i = count_i + 1;
  	END WHILE;

    RETURN key_url;
END
```

  => Do cơ chế của auto_increment(), ta không lo việc 2 user cùng insert 1 lúc sẽ có cùng id, ngoài ra với thiết kế này, ta cũng giảm thiểu được gấp đôi số lần thao tác với database.

# **2. Thay đổi trong bảng Access**
- Trong thiết kế cũ, mỗi lần user access vào 1 link, thì ta sẽ phải thêm 1 record mới vào database để ghi nhận. Với thiết kế kiểu này, khi số lượng record quá lớn, database server có thể sẽ sập.

      Theo Featutes của mysql:https://dev.mysql.com/doc/refman/5.7/en/features.html
      chỉ có thể chứa 50 triệu record.

- Để tránh trường hợp này, ta thiết kế lại database mới. Ta record lại các lần access bằng cách ghi lại thời gian access vào cùng 1 field clicked_time. Mỗi khi 1 user access vào link đó thì ta sẽ update lại record access của link đó, thêm vào field clicked_time thời gian của lần access đó.

- Ví dụ:
 Giả sử ban đầu ta có record như sau:

![](http://i.imgur.com/Mgp0syU.png)
- Khi user access vào link này trên cùng 1 browser, ta sẽ update lại record này, thêm thời gian mới vào clicked_time.

![](http://i.imgur.com/nbYJIik.png)

# **3. Ưu điểm**
Xét trung bình mỗi url được rút gọn trung bình khoảng ~100.000 lượt truy cập. Như vậy, theo cách cũ chỉ lưu khoảng 500 URL thì đã đầy record.

![](http://vnreview.vn/image/15/27/28/1527287.jpg?t=1463543438505)

Ở phương án lưu chuỗi thời gian thì, theo thống kê sử dụng browser từ StatCounter, cứ ~100.000 truy cập thì có 60.000 dùng Chrome. Vậy kiểu dữ liệu MEDIUMTEXT (16.777.215) là hợp lý để lưu chuỗi thời gian ở field `clicked_time`
