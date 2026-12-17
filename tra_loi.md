Bài P3 – Tuần phim hoạt hình



1\. Bảng so sánh

|Bản|Dự đoán số vùng|Vùng đo được|Trình kiểm W3C: lỗi, cảnh báo|Hình ở 390 px so với bản B|
|-|-|-|-|-|
|A|0, vì toàn div|Chưa đo đầy đủ; div.site-header không có Role|Chưa kiểm tra|Chưa so sánh|
|B|5|Đã xác nhận banner; các vùng khác chưa đo|Chưa kiểm tra|Bản gốc để so sánh|
|C|3|Chưa đo|Chưa kiểm tra|Chưa so sánh|





2\. Giải thích



Ý 3. Vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ?



Vì vị trí lồng các thẻ HTML làm ảnh hưởng đến cây trợ năng. Ở bản B thẻ aside và footer nằm ngoài article main, nên có thể tạo riêng. Còn bản C, aside nằm trong article còn footer nằm bên trong main, nên không tạo riêng được



Vì W3C chủ yếu kiểm tra tính hợp lệ của mã HTML. Công cụ này không đánh giá đầy đủ. Vì vậy, cần kiểm tra thêm cây trợ năng trên Chrome và giao diện ở chiều rộng 390 px.

Ý 4. Chọn bản giữ lại và sửa bản C

Bản chọn giữ lại: B

Vì B rõ ràng hơn giúp người đọc hiểu rõ hơn



Hướng sửa bản C:

Di chuyển thẻ aside ra ngoài thẻ article và đặt cùng cấp với main

Di chuyển thẻ footer ra ngoài thẻ main

Giữ nguyên nội dung

Kiểm tra lại bằng Chrome Accessibility, W3C Validator và chế độ màn hình 390 px



