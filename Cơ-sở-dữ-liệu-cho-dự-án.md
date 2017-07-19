# Bao gồm 2 table
1. ## url: for feature 1 (Shorten URL)	
* key_link: char(6) - đây sẽ là primary key của table

        Ví dụ: URL: cus.dev.cybozu.xyz/aBh4jo
    
        https://github.com/cvn-intern-2017/cus/wiki/_new#  => Field này sẽ lưu chuỗi "aBh4jo"

* Lộc đã build 1 template MVC và up lên github.
2. ## access: for feature 2,3 (Data, Chart) 
* Về tác vụ sinh 1 chuỗi 6 kí tự random thì Lộc cũng tìm hiểu được một cách: <br>
![code random string 1](http://imgur.com/ww97N6T.png)
* Ngoài ra, anh Nam cũng recommend một solution sử dụng hàm str_shuffle: <br>
![code random string 2](http://imgur.com/Q2DPNWl.png)

