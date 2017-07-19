# Shortener Feature Specication 
# Specification
## 1.  Screen name or function
* Figure 1: https://goo.gl/8P8SUh
* Figure 2: https://goo.gl/xsm1B8

### 1.1 Summary 
User can input link URL in text input Figure 1.
Button can be submitted to appear figure 2.
![](https://lh6.googleusercontent.com/CBk3FgdkreqEh3b98X4frZ7Evn4lmLF82cfNbr-8ntw-XcRfFyDGW3FoJCjdMFu7mYo6XSX2m8lDgJo=w1724-h888)

![](https://lh5.googleusercontent.com/UJ3_1o5bvH_rz1AUR5uybNQ8veLTCvrU1RQew6mGBGqz_jAvQFaiNkVDOnxn2XU3_t6_qmzN63TJSq0=w1724-h888)
### 1.2 Item descriptions
* Item 1: 
Text input
* Item 2: 
Guided text
* Item 3: 
Button submit link URL
* Item 4: 
Warn validate input
* Item 5: 
URL Shortened 
* Item 5: 
"X"
* Item 5: 
Button done

### 1.3 Operations
Screen 1
- When user click input form, the line will change from gray to green.

- Text "Your origin URL" is hidden when user enter any characters into input form.

- When user point button, button will brighter.

- Invalid characters are entered, Red warning text will appear in the middle of the screen.

Screen 2

- Valid characters is entered, When button is clicked, Pop up will appear and the screen will be covered with a gray mask.

- When user click link Shorten URL, Users can access the original link.

- When user point button "DONE", button will brighter.

- when "X" is clicked, Pop up is closed, screen as Figure 1 appear.

- When the user clicks out of the popup, popup is closed.

- When user point button "DONE", button will brighter.

- when Button "DONE" is clicked, Pop up is closed, screen as Figure 1 appear.

### 1.4 Validates

- Max of string length that user input into 'Item 1': 256

- The application warn in the case:

The string entered only numbers.
Not contain host name.
Not contain space.
### 1.5 Error
# Internal Specification
### 1.1 Data
1.1.1 Design Database
// hinh anh
- "key_link": is primary key, not duplicate, consists of 6 characters, are generated randomly by [0,9],[a,z] and [A,Z].
1.1.2 Source code design Database
cus/cus.sql