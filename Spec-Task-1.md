# Feature 1
# 1. Specification
## 1.1 Screen name or function
- Figure 1:![](http://i.imgur.com/125ijMD.png)
- Figure 2:![](http://i.imgur.com/3vqGZV4.png)

## 1.2 Summary 
User can input link URL in text input figure 1.
Button can be submitted to appear figure 2.

## 1.3 Item descriptions
* Item 1: text input
* Item 2: placeholder text
* Item 3: button submit to shorten URL
    - Submitted: display figure 2, include item 4,5,6,7,8,9 
    - Error: [Error can be occurred](https://github.com/cvn-intern-2017/cus/wiki/Spec-Task-1#16-error)
* Item 4: label for item 5,6,7,8
* Item 5: display created time that 
* Item 6: display original link user shorten URL by clicking 'item 2'
* Item 7: display shorten URL that user can directly click to access original link 
* Item 8: This is browser name that user use to shorten this URL in 'item 1'
* Item 9: click on this item, access to screen 2 (Chart - Analytics Data)

## 1.4 Operations
- When user click input form, the line will change from gray to green.
- Text "Your origin URL" is hidden when user enter any characters into input form.
- When user point button, button will brighter.
- Invalid characters are entered, Red warning text will appear in the middle of the screen.
- Valid characters is entered, When button is clicked, table the analytics data is add the data line or  displayed in screen with the first access of the user.
- Item 3: Link is entered by the user, display the first 64 characters.
- Item 4: shorten URL, is clicked to access the original link.

## 1.5 Validates
- Max of string length that user input into 'Item 1': 256
- The application warn in the case:
    - The string entered only numbers.
    - Not contain HyperText Transfer Protocol
    - Not contain space.
## 1.6 Error
Error occurs when url does not exist.
# 2. Internal Specification
## 2.1 Data
### 2.1.1 Design Database
![](http://i.imgur.com/sf6rcxU.png)
* key_link: is primary key, not duplicate, consists of 6 characters, are generated randomly by [0,9],[a,z] and [A,Z].

        Example: ley_link: "aBh4jo"
        Shorten URL: cus.dev.cybozu.xyz/aBh4jo   

* original_link: less than 256 characters.
* created_time: Save time each time the link is created.

### 2.1.2 Source code design Database
        cus/cus.sql
# 3. Restriction

When a link is added two or more times, it is created with the new "key_link" to consume the data.

