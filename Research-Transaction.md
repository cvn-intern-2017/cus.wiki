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
```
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
                throw new PDOExpception();
            }
``` 
- Giải thích: khi 2 user cùng vào thực hiện tác vụ với database cùng 1 thời điểm. Với 2 thao tác select và insert:
  - Giả sử user A thực hiện select, nếu user A thực hiện select xong trước thì sẽ chạy sang insert.
  - Tại query này, do user B chưa commit và bảng vẫn bị khóa, nên user A sẽ bị quăng lỗi exception và bị rollback lại, tiếp tục chạy lại transaction.
  - Trong lúc A bị rollback, user B đã thực hiện xong tác vụ insert và commit.
  - Lúc này user A đã có thể thực hiện transaction mà không sợ bị khóa bảng bởi user B.