## **1. Tổng quan**
Ajax là kĩ thuật trong Javascript. Giúp chúng ta tạo ra các ứng dụng Web Không đồng bộ (Asynchronous).
Ngắn gọn là "load dữ liệu không cần load lại trang”, giúp website linh hoạt, nhanh chóng và thân thiện với người dùng hơn.
## **2. Demo:**
Load dữ liệu trong database khi nhấn submit nhưng không load trang

Tạo 2 file php: index.php và load.php

- index.php: file chứa html quy định cách hiển thị dữ liệu và gọi đến load.php.

  - phần HTML

```HTML
<body>

<center>
    <div id="content">
        <div id="result_para">
            <input type="hidden" id="result_no" value="2">
            <input type="submit" id="load" value="Load More Results">
        </div>
    </div>
</center>
Giải thích:
</body>
```

  - Phần xử lí ajax đặt trong header của HTML

```js
<script type="text/javascript" src="jquery-3.2.1.min.js"></script>
<script type="text/javascript">
       $(document).ready(function(){
           $("#load").click(function(){
               loadmore();
           });
       });
       function loadmore()
       {
         // lấy giá trị của thẻ có id "result_no"
           var val = document.getElementById("result_no").value;
           $.ajax({
               type: 'post',
               url: 'load.php',
               // thực hiện xử lí ở load.php và giá trị trả về được đưa vào data
               data: {
                   getresult:val
               },
               success: function (response) {
                 // giá trị trả về được load lên thẻ có id result_para

                   var content = document.getElementById("result_para");
                   content.innerHTML = content.innerHTML+response;
                   document.getElementById("result_no").value = Number(val)+2;
               }
           });
       }
   </script>
```
Giải thích:
+ $(document).ready(function(): hàm tự động load khi toàn bộ giao diện được load.
+ $("#load").click(function(): button có id "load" khi được click thì sẽ thực hiện

- load.php: lấy dữ liệu trong Database.

```php
<?php
$con=mysqli_connect("localhost","root","","");
mysqli_select_db($con,"cus");
$no = $_POST['getresult'];
$select = mysqli_query($con,"select key_url from url");
while($row = mysqli_fetch_array($select,MYSQLI_ASSOC))
{
    echo "<p class='result'>".$row['key_url']."<br>"."</p>";
}
?> 
```
Giải thích: file này thực hiện kết nối và thực thi các câu query truy vấn dữ liệu để gửi về index.php
