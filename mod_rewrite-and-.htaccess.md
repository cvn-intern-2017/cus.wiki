## **1. Giới thiệu:**
 - Sử dụng mod_rewrite và .htaccess có thể giúp ta xử lý được những request URL, cụ thể trong ứng dụng này, ta sẽ sử dụng khả năng redirect mọi request tới thư mục root (thư mục /cus/) tới file index.php.

## **2. Cách sử dụng:**
 - B1: Đầu tiên, ta phải thiết lập file httpd.conf dể enable mod_rewrite trên server Apache.
    + Tìm trong folder server file httpd.conf.
    + Tìm trong file httpd.conf dòng "LoadModule rewrite_module modules/mod\_rewrite.so", và xóa dấu # đằng trước nếu có.
    + Tìm tất cả các dòng có "AllowOverride" và set thành "AllowOverride All", nếu có dấu # phía trước thì xóa nó.
    + Save lại file.
 - B2: Tạo file .htaccess trong thư mục cus, copy đoạn code sau và save lại: <br>
    `RewriteEngine on 
     RewriteRule .* index.php 
    `
 - Giải thích:
    + Với mod_rewrite, ta có thể định nghĩa các Regular Expression(RexEp) - một biểu thức hình thức để định nghĩa 1 chuỗi string có "hình thức" đúng theo rules của biểu thức định nghĩa.
    + Cụ thể trong ứng dụng này, ta cần điều hướng mọi request tới file index.php, vì tất cả các request ta đều xử lý bằng file index.php, nên ta định nghĩa biểu thức RexEp đơn giản như sau: `.*` 
    + `RewriteEngine on ` : enable RewriteEngine cho thư mục.
    + Trong RewriteEngine có lệnh:  `RewriteRule original_rules result_rules`
      * original_rules là 1 biểu thức RexEp để định nghĩa 1 request gửi tới thư mục root.
      * result_rules: là 1 biểu thức RexEp để định nghĩa 1 request được gọi tới thật sự.