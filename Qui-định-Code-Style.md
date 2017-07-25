### **1. Indenting code:**
- Code PHP thụt vào 2 tabs.
- Code HTML, CSS, Javascript thì thụt vào 1 tab.

### **2. Naming Variable, Function:**
- M.n tham khảo link này của anh Tài gửi: http://wiki.dev.cybozu.co.jp/display/study/Chapter+2+Packing+Information+into+Names
- Với biến, hàm php thì ta đặt tên kiểu viết thường word đầu tiên và hoa word thứ 2 trở đi. Ví dụ: $getBack,...
- Với các thuộc tính private trong php, ta đặt tên có dấu underscore đằng trước, ví dụ: $_getBack,...
- Các thuộc tính public, protected trong php, ta đặt tên như các biến bình thường khác.
- Với các thuộc tính static trong php, ta gọi bằng cách sử dụng `self::` thay vì `$this->`. Ví dụ: self::$getBack;
- Với biến, tham số trong sql, html, css, javascript ta đặt tên kiểu có underscore, Ví dụ: get_back,...
- Mọi người cố gắng đặt tên hàm, biến sao cho giải thích được tác dụng, thao tác của nó.

