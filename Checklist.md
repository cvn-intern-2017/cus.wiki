## **1. Form input original url:**
- Success:
   * Input valid url in the text input area, and click "Shorten URL" button.
   * Input vaild shortened url in the address bar to redirect to original link.
   * Input valid analystics data url in the address bar to redirect to analystics data link of shortend link.
- Fail:
   * Input a invalid url in the text input area.
   * Input a SQL query in the text input area, in order to try to attack SQL injection.
   * Try to make a XSS attack.
   * Click "Shorten URL" button, but nothing in the text input area.
   * User use a full original link in the text input area, but click "Shorten URL" button many times.
## **2. Redirect New URL:**
- Success:
   * Input a valid url in the address bar.
- Fail:
   * Input a url with invalid key.
   * Input a invalid url.
   * Try to make a XSS attack.
## **5. Run on Browsers, Plaforms:**
- Run application on Browsers which is supported: 
  * Chrome 35+
  * Firefox 31+
  * Safari 7+ 
  * Opera
  * Edge
  * IE 10+