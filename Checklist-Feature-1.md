## **1. Form input URL:**
- Error when invalid url: Warning input url format invalid.
- Some invalid format: 
   + Users don't input "http://" or "https://" of URLs.
   + URLs have "www.", such as ""www.facebook.com"", but users only input "facebook.com".
   + Users input a number.
   + Users input a SQL query, such as: "DROP DATABASE cus;".
   + Users input a javascript code, such as: "alert("Error")".
- Users click "Shorten URL", but input nothing in text field.
- Users click "Shorten URL" many times with the same input in text field.

## **2. Redirect New URL:**
- Users input a invalid key in URL, such as: "http://cus.dev.cybozu.xyz/@_12321a", this key (@_12321a) is invalid.
- Users input a shortened URL which hasn't been in the database, such as: "http://cus.dev.cybozu.xyz/abcdef".
- Users input a URL with a script code, as: "http://cus.dev.cybozu.xyz/index.php?q=<script%20type='text/javascript'>alert('xss');</script>".


