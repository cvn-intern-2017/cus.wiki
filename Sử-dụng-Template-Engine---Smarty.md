# Cài đặt Smarty vào project
* Tải smarty tại trang web: http://www.smarty.net/download
* Giải nén và chỉ sử dụng folder libs (hoặc folder demo nếu cần)
* Tạo một folder 'smarty' ngang hàng với 'index.php', trong đó gồm các folder:
    - configs (trống)
    - libs (đã nhắc đến ở trên)
    - template: chứa các file tpl để xây dựng 'sườn' cho trang web (ví dụ như head, footer, navigation) đặc biệt quan tâm là file **master_layout**
    - template_c: tự sinh các file compile (hiện tại chưa cần quan tâm các file trong này)

# Xây dựng cusSmarty riêng
* tạo file cusSmarty trong folder smarty, đây là class cấu hình trước khi sử dụng 
`<?php
 require_once 'libs/Smarty.class.php';

 class cusSmarty extends Smarty{
   public $_index = '';

   function __construct(){
     parent::__construct();
     $this->debugging = false;
     //$smarty->caching= false;
     //$smarty->cache_lifetime = 60;
     $this->setCompileDir(PATH_SMARTY.'\templates_c/');
     $this->setConfigDir(PATH_SMARTY.'\configs/');
     $this->setCacheDir(PATH_SMARTY.'\cache/');
     $this->setTemplateDir(PATH_SMARTY.'\templates/');
   }
 }` 
 