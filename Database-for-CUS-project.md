# Includes 2 tables
![](http://i.imgur.com/sf6rcxU.png)
## 1. url: for feature 1 (Shorten URL)	
* **key_link**: char(6) - Save string exactly 6 characters.

        Example: URL: cus.dev.cybozu.xyz/aBh4jo
    
        => Field save: "aBh4jo"

* original_link: varchar(256) - original link, Maximum of 256 characters.
* created_time: timestamp - Save time each time you add a record.
## 2. access: for feature 2,3 (Data, Chart) 
* **id**: int(11) - auto increament
* **key_short_link**: char(6) - reference from "url" table
* browser: varchar(50) - Save the string to identify the user accessing the link from the browser.
* created_time: timestamp - The record time is created.

