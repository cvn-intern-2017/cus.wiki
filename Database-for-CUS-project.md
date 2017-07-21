# Bao gồm 2 table
![](http://i.imgur.com/sf6rcxU.png)
## 1. url: for feature 1 (Shorten URL)	
* **key_link**: char(6) - lưu chuỗi chính xác 6 kí tự.

        Ví dụ: URL: cus.dev.cybozu.xyz/aBh4jo
    
        => Field này sẽ lưu chuỗi "aBh4jo"

* original_link: varchar(256) - link gốc, tối đa 256 kí tự
* created_time: timestamp - lưu thời gian mỗi khi thêm 1 record
## 2. access: for feature 2,3 (Data, Chart) 
* **id**: int(11) - auto increament
* **key_short_link**: char(6) - reference từ "url" table
* browser: varchar(50) - lưu chuỗi nhận biết user click từ browser nào
* created_time: timestamp - lưu thời gian mỗi khi thêm 1 record

