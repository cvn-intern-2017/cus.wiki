## 1. Kết quả in ra màn hình
![](http://i.imgur.com/1yTj3w5.png)

Các mốc dữ liệu tự động thay đổi tùy vào data hiển thị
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
                // truyền data vào

                ['Browser', 'Clicked Time'],

                ['Firefox', 8],

                ['Chrome', 37],

                ['Safari', 26],

                ['Opera', 20]

            ]);
    - Customize chart theo ý: tham khảo [here](https://developers.google.com/chart/interactive/docs/gallery/barchart)

          var options = {
                title: 'Analytic Browser',
                colors: ['#2ECCFA'],
                chartArea: {width: '30%'},
                hAxis: {
                    title: '',
                    minValue: 0
                },
                vAxis: {
                    title: ''
                }
            };
    -  nơi muốn hiển thị lên html - ở đây là 1 div có id = "chart_div".

        `var chart = new google.visualization.BarChart(document.getElementById('chart_div'));`

- Cuối dùng thực hiện vẽ chart

        `chart.draw(data, options);`
        