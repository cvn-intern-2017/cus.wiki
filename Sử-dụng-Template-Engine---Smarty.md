# Cài đặt Smarty vào project
* Tải smarty tại trang web: http://www.smarty.net/download
* Giải nén và chỉ sử dụng folder libs (hoặc folder demo nếu cần)
* Tạo một folder 'smarty' ngang hàng với 'index.php', trong đó gồm các folder:
    - configs (trống)
    - libs (đã nhắc đến ở trên)
    - template: chứa các file tpl để xây dựng 'sườn' cho trang web (ví dụ như head, footer, navigation) đặc biệt quan tâm là file **master_layout**
    - template_c: tự sinh các file compile (hiện tại chưa cần quan tâm các file trong này)

# Xây dựng cusSmarty riêng
* tạo file [https://github.com/cvn-intern-2017/cus/blob/master/smarty/cusSmarty.php](cusSmarty.php) trong folder smarty, đây là class cấu hình đương dẫn đến các folder nêu trên trước khi sử dụng

        PATH_SMARTY: đường dẫn đến folder 'smarty' được định nghĩa trên ở file index.php

# Sử dụng Smarty ở controller
* Giờ quan tâm đến file **master_layout.tpl** trong folder template. Trong đó nó sẽ include:
    - head.tpl
    - foot.tpl
    - navigation.tpl
    - main.tpl: đây là file mà nếu ở controller gọi view nào thì file này sẽ include view đó vào kết hợp với 3 file trên tạo thành 1 page hoàn chỉnh.
* Do controller gọi view nên smarty chủ yếu sử dụng ở controller: 
* Ở file [https://github.com/cvn-intern-2017/cus/blob/master/Controllers/Base_Controller.php](Base_Controller.php):
    - Gọi file cusSmarty.php đã cấu hình trên
    - Cú pháp assign:

        assign('var', $var): parameter thứ nhất là biến của file .tpl, thứ 2 là biến của php
        ==> assign('view', PATH_VIEW.'/'.$view.'/'.$view.'.tpl'); nghĩa là gửi đường dẫn param2 thông qua biến view

    - cú pháp display();   

        $this->smarty->display("master_layout.tpl"); // gửi đến file master_layout.tpl

 