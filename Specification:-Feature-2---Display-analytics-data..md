# 1. Specification
## 1.1 Screen name or function
* Figure 1:![](http://i.imgur.com/y7RlcIl.png)
* Figure 2:!![](http://i.imgur.com/2OfGPpx.png)
## 1.2 Summary
Analytics data can be displayed: The total number of times Shorten URL is clicked since  was created
## 1.3 Item descriptions
- Item 1
Link Shorten is clicked to access the original link.  
- Item 2
Original link.
- Item 3
The total number of times the link Shorten URL was clicked and accessed in address bar since it was created.
## 1.4 Operation
When opening the browser, add "+" sign to the end of the link to access the analysis page.
Example: ![](http://i.imgur.com/a9qegvX.png)
## 1.5 Error
- System will redirect user to page 404:
    - when shorten URL with a invalid key part is accessed in the address bar
when key part doesn't exist in Database.
- System will redirect user to page maintenance:
    - when have a database operations 's error
# 2. Internal Specification
- Insert: A new Access Record is inserted when user access Shorten Link.