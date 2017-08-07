## 1. Mục đích:
Lưu trữ dữ liệu của 1 phiên làm việc trực tiếp lên trình duyệt người dùng.
## 2.LocalStorage và SessionStorage:
- Chỉ hỗ trợ vởi HTML5
- Không cần trung chuyển qua lại giữa client và server.

|SessionStorage|LocalStorage|
|----------------------------|
|Dữ liệu sẽ bị xóa khi người dùng đóng cửa sổ trình duyệt. |Lưu trữ dữ liệu vô thời hạn, dữ liệu sẽ được lưu trữ cho tới khi người dùng clear history.|
|Một trang web được mở trong hai thẻ của cùng một trình duyệt cũng không thể truy xuất dữ liệu lẫn nhau.|Có thể truy xuất lẫn nhau giữa các cửa sổ trình duyệt|

Bộ nhớ trong các trình duyệt  - [Source](http://dev-test.nemikor.com/web-storage/support-test/)
<img src ="http://i.imgur.com/Lz2REX8.png">
## 2. Cách sử dụng:
Các câu lệnh của localStorage và sessionStorage giống nhau, khi muốn chuyển từ local sang session hoặc ngược lại chỉ cần thay "localStorage" bằng "sessionStorage".
- Để xem Data lưu trữ trong Storage của trình duyệt thì nhấn F12 -> chọn thẻ Application -> Chọn LocalStorage hoặc SessionStorage
- Kiểm tra xem trình duyệt có hỗ trợ a hay không:
```js+php
if (typeof(Storage) !== "undefined") {
    // Có hỗ trợ local storage
} else {
    // Không hỗ trợ local storage
}```
- Để lấy ra số lượng key đã có trong localStorage.
```js+php
localStorage.length;  ```
- Thêm dữ liệu gồm key và value vào localStorage:
```js+php
localStorage.setItem('key','value'); ```
- Lấy dữ liệu theo key
```js+php
localStorage.getItem('key'); ```
'key' là tên key của localStorage mà bạn muốn lấy ra.
- Tạo 1 đối tượng gồm 2 thuộc tính có key và value:
```js+php
var Object = {'key1': 'value1', 'key2': 'value2'};   ```
- Thêm đối tượng vào mảng dùng hàm concat():
```js+php
array = ([Object]).concat(JSON.parse(array));  ```
array là 1 mảng dữ liệu ta dùng getItem() lấy ra từ localStorage
- Lấy 1 thuộc tính của 1 đối tượng thứ i trong mảng có nhiều đối tượng:
```js+php
 var name = JSON.parse(array)[i].key1;
```
- Xóa một item trong localStorage.
```js+php
localStorage.removeItem($key);  ```
- Xóa tất cả item trong localStorage
```js+php
localStorage.clear(); ```
