Phần A - Báo cáo Thiết kế Kiến trúc
1. Thiết kế CSDL (ERD)
   Bạn cần ít nhất 3 bảng chính:

User

id (PK)

username

email

status

Voucher

id (PK)

code (unique)

description

status (ACTIVE/INACTIVE)

expiry_date

total_quantity (tổng số lượt sử dụng cho phép)

remaining_quantity (số lượt còn lại)

User_Voucher (bảng trung gian)

id (PK)

user_id (FK → User)

voucher_id (FK → Voucher)

applied_at (timestamp)

status (SUCCESS/FAILED)

Bảng User_Voucher giúp:

Ngăn chặn việc một user dùng cùng một voucher nhiều lần.

Ghi nhận lịch sử sử dụng để phục vụ kiểm tra gian lận.

2. Phân tích Race Condition
   Nguyên nhân lỗi vượt quá số lượng:

Khi nhiều request đồng thời đọc remaining_quantity = 1, tất cả đều nghĩ rằng còn lượt.

Sau đó, mỗi request đều cố gắng giảm remaining_quantity xuống 0, dẫn đến nhiều người cùng được áp dụng thành công.

3. Chiến lược xử lý Concurrency trong Spring Data JPA
   Có 2 hướng chính:

 Optimistic Locking (@Version)
Thêm trường version vào bảng Voucher.

Khi update remaining_quantity, JPA sẽ kiểm tra version.

Nếu có nhiều transaction cùng lúc, chỉ transaction đầu tiên thành công, các transaction sau sẽ bị OptimisticLockException.

Ưu điểm: hiệu năng cao, ít lock DB.

Nhược điểm: khi lượng request đồng thời quá lớn, số lần retry nhiều → gây trải nghiệm không mượt.

Pessimistic Locking (@Lock(LockModeType.PESSIMISTIC_WRITE))
Khi một transaction đọc voucher, nó sẽ lock row trong DB.

Các transaction khác phải chờ cho đến khi lock được giải phóng.

Ưu điểm: đảm bảo tuyệt đối không vượt quá số lượng.

Nhược điểm: có thể gây nghẽn nếu số lượng request cực lớn.

 Đề xuất:

Với bài toán Flash Sale (tính chất cực kỳ nhạy cảm, số lượng giới hạn), nên dùng Pessimistic Locking để đảm bảo chắc chắn không vượt quá số lượng.

Kết hợp với Optimistic Locking ở bảng User_Voucher để tránh việc một user spam nhiều lần.

4. Xử lý Bẫy dữ liệu & UX
   Check voucher status: Trước khi áp dụng, kiểm tra status và expiry_date. Nếu INACTIVE hoặc Expired → trả về thông báo lỗi thân thiện.

Check user đã dùng chưa: Truy vấn bảng User_Voucher, nếu đã tồn tại record SUCCESS → từ chối.

Thông báo UX: Khi xảy ra lỗi (OptimisticLockException hoặc PessimisticLock timeout), hệ thống không crash mà trả về view: "Mã giảm giá đã hết lượt sử dụng".