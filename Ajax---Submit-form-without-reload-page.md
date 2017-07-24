## **1. Mục đích**
khi input vào một form và hiển thị kết quả ra tại màn hình đó mà không cần load lại trang.
## **2. Demo:**
3 file php:
- insert.php : chứa hàm insert đối tượng vào Database.
- load.php: lấy các đối tượng cần show ra view.
- index.php: file chứa html quy định cách hiển thị dữ liệu và gọi đến insert.php và load.php function loadmore()
 `<script type="text/javascript">
        var loading = false;
        function  showData() {
            insert();
            loadmore()

        }

        function insert() {
            $.ajax({
                type: 'post',
                url: 'insert.php',
                data: {
                }
            });
        }

        function loadmore()
        {
            if (loading) {
                return ;
            }
            loading = true;
            var val = document.getElementById("input_here").value;// lay gia tri nhap vao
            $.ajax({
                type: 'post',
                url: 'fetch.php',
                data: {
                },
                success: function (response) {
                    var content = document.getElementById("div_content");// hien thi du lieu trong div_content
                    content.innerHTML = content.innerHTML+response;

                }
            });
        }
        </script>`


