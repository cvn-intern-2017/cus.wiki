1. Autoload là gì?
- Autoload là cơ chế tự động load các class, file php mà không cần phải include tại mỗi lần gọi.
- Mỗi khi ta gọi 1 class chưa được định nghĩa trong php, thì core sẽ tự động gọi tới hàm __autoload() để kiểm tra.
- Vậy nên để implement cơ chế autoload này, ta sẽ viết 1 hàm __autoload() để có thể tự động include các class cần thiết.
2. Các thực hiện:
- Lộc đã tạo 1 hàm __autoload() nằm trong file lib/Utils.php của project.
```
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