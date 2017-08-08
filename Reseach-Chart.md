## 1. Kết quả in ra màn hình
![](http://i.imgur.com/1yTj3w5.png)

Các mốc dữ liệu tự động thay đổi tùy vào data hiển thị.
## 2. Demo
- Add thư viện:
        
        <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
- viết hàm hiển thị: tên tùy ý bên trong <script></script>

        google.charts.load('current', {packages: ['corechart', 'bar']});

        google.charts.setOnLoadCallback(showChart);

        function showChart() {}
- trong hàm showChart(): ta cần 3 biến
    - dữ liệu truyền vào

            var data = google.visualization.arrayToDataTable([

                ['Browser', 'Clicked Time'], // trong biểu đồ có bao nhiêu loại cột thì set ở đây (line a)

                ['Firefox', 8], // giá trị theo từng trường ở line a

                ['Chrome', 37],

                ['Safari', 26],

                ['Opera', 20]

            ]);
    - Customize chart theo ý: stroke-color, stroke-width, fill color,... tham khảo [here](https://developers.google.com/chart/interactive/docs/gallery/barchart)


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

      Nếu muốn custumize theo từng dòng cụ thể thì có thể khai báo như sau:

        `['Browser', 'Clicked Time', { role: 'style' } ],`

        Và các cột của biểu đồ sẽ set giá trị style như sau:

        `['Opera', 14, 'color: #76A7FA']`

        OR with more properties

       ` ['Chrome', 22, 'stroke-color: #703593; stroke-width: 4; fill-color: #C5A5CF']`

        ![](http://i.imgur.com/YVzxID7.png)

    -  nơi muốn hiển thị lên html - ở đây là 1 div có id = "chart_div".

        `var chart = new google.visualization.BarChart(document.getElementById('chart_div'));`

- Cuối dùng thực hiện vẽ chart

        `chart.draw(data, options);`
        