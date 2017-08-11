## **1. Transaction là gì?**
- Transaction là một tiến trình xử lý tuần tự các operation, có xác định điểm đầu, điểm cuối. Các operation được thực hiện độc lập và tuần tự. Tiến trình sẽ thành công và được commit nếu mọi operation đều thành công. Và tiến trình thất bại nếu có 1 operation bị fail. Nếu tiến trình fail thì phải roll back - tức là khôi phục lại trạng thái ban đầu của dữ liệu trước khi thực hiện tiến trình.

## **2. Isolation level trong transaction:**
- Read uncommitted: đây là mode có độ cô lập thấp nhất, các transaction có thể chạy song song, không quan tâm các transaction khác đã commit hay chưa => đây là mode gây nhiều nguy cơ làm sai lệch, mất đi tính toàn vẹn, đúng đắng của data.
[Chi tiết](http://www.sqlviet.com/blog/cac-mc-isolation-level)
- Read committed: đây là mode có độ cô lập cao hơn, các transaction có thể đọc được data nhưng không thể thay đổi, edit, xóa, update các data đang được thực hiện bởi transaction khác mà chưa commit. => Vẫn có thể gây ra thông tin nhận được là ảo, không chính xác. [Chi tiết](http://www.sqlviet.com/blog/cac-mc-isolation-level)
- Repeatable reads: Mode này có độ cô lập cao hơn read committed, tại mode này, các transaction khác không thể ghi vào data nếu transaction đầu tiên chưa commit.
- Serializable: đây là mode có độ cô lập cao nhất. Ở mode này ta không thể update/delete/insert data nếu transaction chưa được commit.

## **3. Một số lỗi làm mất đi tính chính xác và toàn vẹn của data:** [Chi tiết](https://techmaster.vn/posts/26316/transaction-la-gi)

## **4. Vấn đề trong project của chúng ta:**
- Trong project của ta xảy ra 2 vấn đề về concurrent access, nghĩa là data của cùng 1 hàng của bảng có thể bị select, thay đổi đồng thời bởi nhiều user khác nhau.
- Để giải quyết vấn đề này, ta có thể sử dụng transaction và cơ chế rollback của database.
- Cụ thể như sau:
```php
<?php
    $transaction->start();
    $transaction->setMode('SERIALIZABLE');
    // Một số tác vụ với database.
    $transaction->commit();      
``` 
- Vấn đề nảy sinh: 
  + Với serializable level thì khi 1 transaction đang được thực hiện thì nó sẽ lock bảng đang được thao tác, các thao tác từ các nguồn khác như insert/update/delete lên bảng sẽ không thực hiện được.
  + Từ đó, ta có thể tránh được concurrent access.
  + Thế nhưng với các xử lý này ta vẫn có thể gặp phải tình trạng deadlock. Deadlock là tình trạng các nguồn tranh chấp tài nguyên với nhau.
    + Ví dụ: Nguồn A1 cần tài nguyên B2 sau đó mới commit giải phóng tài nguyên B1 đang nắm giữ được. Trong khi đó, nguồn A2 đang cần tài nguyên B1 để có thể hoàn thanh công việc và giải phóng B2. Từ đó dẫn đến A1 chờ A2 và A2 phải chờ A1, 2 nguồn chờ nhau dẫn đến lock cả tài nguyên B1,B2 vô thời hạn.
 + Để giải quyết việc này, ta có thể sử dụng rollback và cho mỗi khi xảy ra deadlock thì các nguồn có thể retry thực hiện thao tác lại lần nữa. Ta implement ý tưởng này như sau:
```php
<?php
    $retry = 0;
    $notDone = true;
    while($notDone && $retry < 10) {
        try{
            $transaction->start();
            $transaction->setMode('SERIALIZABLE');
            // Một số tác vụ với database.
            $transaction->commit();
            $notDone = false;
        }
        catch (Exception $e){
            $transaction->rollBack();
            // Roll back lại môt số tác vụ không phải của database mà có liên quan.
            $retry++;
        }
    }
    if($retry >= 10){
        throw new PDOException();
    }
```