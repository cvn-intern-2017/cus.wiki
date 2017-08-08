## **1. Tổng quan**
Ajax là kĩ thuật trong Javascript. Giúp chúng ta tạo ra các ứng dụng Web Không đồng bộ (Asynchronous).
Ngắn gọn là "load dữ liệu không cần load lại trang”, giúp website linh hoạt, nhanh chóng và thân thiện với người dùng hơn.
## **2. Demo:**
3 file php:
- load.php: lấy các đối tượng cần show ra view.

```js
<?php
$con=mysqli_connect("localhost","root","","");
mysqli_select_db($con,"cus");

$no = $_POST['getresult'];
$select = mysqli_query($con,"select key_url from url");
while($row = mysqli_fetch_array($select,MYSQLI_ASSOC))
{
    echo "<p class='result'>".$row['key_url']."<br>"."</p>";
}
?>```
- index.php: file chứa html quy định cách hiển thị dữ liệu và gọi đến load.php.
        - phần HTML 

```js
<body>

<center>
    <div id="content">
        <div id="result_para">
            <input type="text" id="input" placeholder="Input your name">
            <input type="hidden" id="result_no" value="2">
            <input type="button" id="load" value="Load More Results">
        </div>
    </div>
</center>

</body>```

        - Phần xử lí ajax đặt trong thẻ <script> </script>

```js

function loadmore(){
  if (loading) {
    return ;
  }
  loading = true;
  // lay du lieu nhap vao tu form
  var val = document.getElementById("input_here").value;
  $.ajax({
    type: 'post',
    url: 'fetch.php',
    data: {
    },
    success: function (response) {
      // hien thi du lieu trong div_content
      var content = document.getElementById("div_content");
      content.innerHTML = content.innerHTML+response;
    }
  });
}```
