# 1. Specification
## 1.1 Screen name or function
Figure 1:
![](http://i.imgur.com/z5z2k08.png)
Figure 2:

![](http://i.imgur.com/MoYB7Dg.png)

## 1.2 Summary
User can input link URL in text input Figure 1. Button can be submitted to appear Figure 2.

## 1.3 Item descriptions
* Item 1: placeholder text
  * Display "Input your link here" string
  * When user begin to input, it hides
* Item 2: text input
* Item 3: button submit to shorten URL. Submitted: display figure 2
* Item 4: label for item 5,6,7
* Item 5: Link is entered by the user, display the first 64 characters.
* Item 6: display shorten URL that user can directly click to access original link
* Item 7: click on this item, access to screen 2 (Chart - Analytics Data)

## 1.4 Operations
* When user click Item 2, the line color changes from gray to green
* Text in item 1 is hidden when user enter any characters into input form
* Click on "Shorten URL":
  * Invalid characters are entered. Display warning:
    * "Please input your link": When the user has not entered any characters but press Item 3.
       ![](http://i.imgur.com/UUv4Djt.png)
    * "Make sure the URL is less than 65234 characters": When a user enters Link that is longer than 65234 characters.

       ![](http://i.imgur.com/5ArsRsH.png)
    * "Invalid URL": When a user enters a URL that is not in the correct format.

       ![](http://i.imgur.com/cxb7yio.png)
        - Example of a valid link:

            ``https://github.com/cvn-intern-2017/cus/wiki/``

  * Valid characters is entered, load page again and Figure 2 is displayed below
  * Each link url has only one shortened link.
  * If the user enters a shortened url, a new shorten url will be generated and the program is still running properly.

Example: ![](http://i.imgur.com/MTTvegB.png) 
* Click Item 6: user can directly click to access original link
* Click Item 7: user can access to screen 2 (Chart - Analytics Data)

## 1.5 Validates in Item 2
The application warn when click Item 3 in case: 
* No characters are entered
* Only numbers
* Not contain Hyper Text Transfer Protocol
* Contain space
* Longer than 65234 characters

## 1.6 Error
* Validates in Item 2: Warning when URL in Item 2 is invalid
* System will redirect user to page 404:
  * when shorten URL with a invalid key part is accessed in the address bar
  * when key part doesn't exist in Database.
* System will redirect user to page maintenance:
  * when have a database operations 's error 

# 2. Internal Specification

## 2.1 Database

![](http://i.imgur.com/fcQ5QjL.png)

## 2.2 How to generate the key of URL  
* key of URL: consists of 6 characters `[a-zA-Z0-9]`. It contains 62 letters
* Base on the auto-incremented id of a MySQL table, system generates unique key by use base 62

Mapping table:

Letter | Base 10
--- | ---
0 | 0
1 | 1    
... | ...   
9 | 9    
a | 10    
b | 11
... | ...      
z | 35    
A | 36
... | ...
Z | 61

Example: convert 126<sub>10</sub> to X<sub>62<sub>

* 126<sub>10</sub> = 2×62<sup>1</sup> + 2×62<sup>0</sup> = [2,2]

      ==> 2 -> 2
      ==> key of URL is 22; full shorten URL: http://cus.dev.cybozu.xyz/000022

Example: convert 164949835<sub>10</sub> to Y<sub>62<sub>

* 164949835<sub>10</sub> = 0x62<sup>5</sup> + 11x62<sup>4</sup> + 10x62<sup>3</sup> + 6x62<sup>2</sup> + 61x62<sup>1</sup> + 13x62<sup>0</sup>

      ==> 0 -> 0
      ==> 11 -> b
      ==> 10 -> a
      ==> 6 -> 6
      ==> 61 -> Z
      ==> 13 -> d
      ==> key of URL is 0ba6Zd; full shorten URL: http://cus.dev.cybozu.xyz/0ba6Zd

When access `http://cus.dev.cybozu.xyz/0ba6Zd` on browser address bar, it will find your database-record with `WHERE id = 164949835` and do the redirect
