# Shortener URL 
# 1. Specification
### 1.1 Screen name or function
* Figure 1:
![](http://i.imgur.com/125ijMD.png)
* Figure 2:
![](http://i.imgur.com/3vqGZV4.png)

### 1.2 Summary 
User can input link URL in text input Figure 1.
Button can be submitted to appear figure 2.

### 1.3 Item descriptions
* Item 1: 
Text input
* Item 2: 
Guided text
* Item 3: 
Button submit link URL
* Item 4: 
Warn validate input

Table analytics data

* Item 5
Create time
* Item 6
Original link
* Item 7:
Shorten URL
* Item 8
Browser of user
* Item 9
Button Button when clicked, access to screen (2) Chart

### 1.4 Operations
Screen 1
- When user click input form, the line will change from gray to green.

- Text "Your origin URL" is hidden when user enter any characters into input form.

- When user point button, button will brighter.

- Invalid characters are entered, Red warning text will appear in the middle of the screen.


- Valid characters is entered, When button is clicked, table the analytics data is add the data line or  displayed in screen with the first access of the user.

- Item 3: Link is entered by the user, display the first 64 characters.

- Item 4: shorten URL, is clicked to access the original link.


### 1.5 Validates

- Max of string length that user input into 'Item 1': 256

- The application warn in the case:

    - The string entered only numbers.
    - Not contain host name.
    - Not contain space.
### 1.6 Error
Error occurs when url does not exist.
# 2. Internal Specification
### 2.1 Data
2.1.1 Design Database
![](http://i.imgur.com/sf6rcxU.png)
* key_link: is primary key, not duplicate, consists of 6 characters, are generated randomly by [0,9],[a,z] and [A,Z].

        Example: ley_link: "aBh4jo"
        Shorten URL: cus.dev.cybozu.xyz/aBh4jo   

* original_link: less than 256 characters.

* created_time: Save time each time the link is created.

2.1.2 Source code design Database
cus/cus.sql
# 3. Restriction

When a link is added two or more times, it is created with the new "key_link" to consume the data.

### 1.4 Operations
### 1.6 Error
An error occurred while not connecting to the database.
# 2. Internal Specification