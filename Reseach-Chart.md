# 1. Kết quả in ra màn hình
![](http://i.imgur.com/1yTj3w5.png)

Các mốc dữ liệu tự động thay đổi tùy vào data hiển thị.
* Chiều dọc liệt kê những browser.
* Chiều ngang hiển thị, dánh đấu cột mốc số lượt click

# 2. Demo
Add thư viện:
```html      
<script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
```

viết hàm hiển thị: tên tùy ý bên trong <script></script>
```js
  google.charts.load('current', {packages: ['corechart', 'bar']});

  google.charts.setOnLoadCallback(showChart);

  function showChart() {}
```

trong hàm showChart(): ta cần khai báo 3 biến
## 2.1 Dữ liệu truyền vào
```js
var data = google.visualization.arrayToDataTable([
    ['Browser', 'Clicked Time'], // trong biểu đồ có bao nhiêu loại cột thì set ở đây (line a)
    ['Firefox', 8], // giá trị theo từng trường ở line a
    ['Chrome', 37],
    ['Safari', 26],
    ['Opera', 20]
]);
```

## 2.2 Customize chart theo (stroke-color, stroke-width, fill color,...)
Tham khảo thêm:
 [here](https://developers.google.com/chart/interactive/docs/gallery/barchart)

```js
var options = {
    title: 'Analytic Browser',
    colors: ['#2ECCFA'],
    chartArea: {width: '30%'},
    hAxis: {
        title: 'The text describes the horizontal column of the chart',
        minValue: 0
    },
    vAxis: {
        title: 'The text describes the vertical column of the chart'
    }
};
```
Nếu muốn customize theo từng dòng cụ thể thì có thể khai báo như sau:

`['Browser', 'Clicked Time', { role: 'style' } ],`

Và các cột của biểu đồ sẽ set giá trị style như sau:

`['Opera', 14, 'color: #76A7FA']`

hoặc có thể nhiều thuộc tính hơn

` ['Chrome', 22, 'stroke-color: #703593; stroke-width: 4; fill-color: #C5A5CF']`

![](http://i.imgur.com/YVzxID7.png)

Chọn nơi muốn hiển thị lên html - ở đây là 1 div có id = "chart_div"

```js
var chart = new google.visualization.BarChart(document.getElementById('chart_div'));
chart.draw(data, options);
```

# 3. Trong project, file **analytic.tpl**

Điều kiện cần là phải có data từ controller gửi qua để vẽ. Ý tưởng chính là chuyển mảng `$data` qua file .tpl, từ đó **json_encode** mảng đó thành đối tượng json cho việc chuyển qua js được tiện lợi; giảm thiểu được phần code smarty nằm trong script tag

Chuyển biến `$data` về kiểu json bằng lệnh trong smarty

```js
var dataAllTimeObj = {$data.alltime|@json_encode};
```
Lúc bấy giờ biến `dataAllTimeObj` là biến javascript và là đối tượng json, có thể truyển tự do trong js

```js
sendDataToJs(dataAllTimeObj,'all');
// và khai báo
var arrDataAllTime = [['Browser', 'Clicked Time']];
var arrDataTwoHours = [['Browser', 'Clicked Time']];
var arrDataDay = [['Browser', 'Clicked Time']];
var arrDataMonth = [['Browser', 'Clicked Time']];
var arrDataYear = [['Browser', 'Clicked Time']];

```
* Param1: biến js, kiểu json Object
* Param2: cho biết biến nào ứng với timeFrame nào sẽ gắn với dữ liệu mà smarty gửi qua

Hàm `sendDataToJs` sẽ đọc json object và push vào những biến `arr*` được khai báo ở trên, ví dụ:

```js
function sendDataToJs(objDataTimeFrame,timeFrame){
  var values = Object.values(objDataTimeFrame);
  var keys = Object.keys(objDataTimeFrame);

  switch (timeFrame) {
    case 'all':
      for (var i = 0; i < values.length; i++) {
        arrDataAllTime.push([keys[i],values[i]]);
      }
      break;
  }
}
```


Thực hiện đóng gói hàm vẽ ở `drawchart.js` có 2 tham số là timeframe và mảng dữ liệu để thống kê
```js
function draw(timeFrame,array){
  google.charts.load('current', {
    packages: ['corechart', 'bar']
  });
  google.charts.setOnLoadCallback(drawchart);
  function drawchart(){
    var data = google.visualization.arrayToDataTable(array);
    var options = {
      title: 'Analytic Browser ' + timeFrame,
      colors: ['#29b6f6'],
      chartArea: {
        width: '50%'
      },
      hAxis: {
        title: '',
        minValue: 0
      },
      bar: {
        groupWidth: "70%",
      }
    };
    var chart = new google.visualization.BarChart(document.getElementById('chart_'+timeFrame));
    chart.draw(data, options);
  }
}
```
