# Feature 2: Display analytics data and charts
# 1. Specification
## 1.1 Screen name or function
* Figure 1:![](http://i.imgur.com/u7KBmp5.png)
* Figure 2:![](http://i.imgur.com/QWAmv3d.png)
* Figure 3:![](http://i.imgur.com/lbG7ywz.png)
* Figure 4:![](http://i.imgur.com/H8SsTZt.png)
## 1.2 Operation
When opening the browser, add "+" sign to the end of the link to access the analysis page.
## 1.3 Summary
Analytics data can be displayed on charts: Total Click, Browsers.
User can specify a timeframe to display the analytics data on the chart. e.g 2 hours, day, month, year, all time.

## 1.4 Item descriptions
- Item 1
Show information about analytics data
Link (Blue text) is clicked to access the original link.  
- Item 2
The total number of times the link URL was clicked and accessed in address bar since it was created.
- Item 3:
Text "all time" will gray background when user point.
When click "all time" will show option elements. 
Timeframe: To statistics the number of clicks: all time, two hours, day, week month.
- Item 4:
Statistics by chart columns, link is clicked by browsers like: chrome, coccoc, firefox, IE, opera.

## 1.5 Error
An error occurred while not connecting to the database.
When the user enters key_link does not exist on the browser, the site will be redirected to the page 404.
# 2. Internal Specification
- Schema: [Access](https://github.com/cvn-intern-2017/cus/wiki/Database-for-CUS-project)
- Insert: when user click on Shorten Link