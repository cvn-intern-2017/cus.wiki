## **1. Giới thiệu:**
 - Sử dụng mod_rewrite và .htaccess có thể giúp ta xử lý được những request URL, cụ thể trong ứng dụng này, ta sẽ sử dụng khả năng redirect mọi request tới thư mục root (thư mục /cus/) tới file index.php.

## **2. Cách sử dụng:**
 - B1: Đầu tiên, ta phải thiết lập file httpd.conf dể enable mod_rewrite trên server Apache.
    + Tìm trong folder server file httpd.conf.
    + Tìm trong file httpd.conf dòng "LoadModule rewrite_module modules/mod\_rewrite.so", và xóa dấu # đằng trước nếu có.
    + Tìm tất cả các dòng có "AllowOverride" và set thành "AllowOverride All", nếu có dấu # phía trước thì xóa nó.
    + Save lại file.
 - B2: Tạo file .htaccess trong thư mục cus, copy đoạn code sau và save lại:

       RewriteEngine On

       RewriteCond %{REQUEST_FILENAME} !-d  

       RewriteCond %{REQUEST_FILENAME} !-f  

       RewriteRule ^ index.php [L]
     
 - Giải thích:
    + `RewriteEngine On`: là enable chức năng rewrite.
    + `RewriteCond`: là lệnh kiểm tra request, đường dẫn url.
      + `%{REQUEST_FILENAME}` là tên file/thư mục được request đến.
      + Các option !-d/!-f là để check xem request gửi đến có là thư mục hay file đã tồn tại không.
      + Ý nghĩa của 2 dòng này là để kiểm tra đường dẫn request đến có là folder hay file đã tồn tại không. Nếu không tồn tại thì thực hiện `RewriteRule` bên dưới. 
    + `RewriteRule ^ index.php [L]` là thực hiện chuyển hướng request đến file index.php xử lý. Flag [L] nhằm khai báo rằng đây là Rule cuối của file .htaccess, thực thi rule này sẽ chấm dứt không thực thi nữa.