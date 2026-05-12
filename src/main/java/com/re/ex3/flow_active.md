[ Người dùng ]
|
| 1. Gọi: session.save(prescription)
v
[ Hibernate Session ]
|
+-- [ Kiểm tra trạng thái ]
|     - prescription là Transient? -> CÓ
|     - prescription có danh sách details? -> CÓ (2 items)
|
+-- [ Xử lý Cascade (CascadeType.ALL) ]
|     Vì có Cascade, Hibernate sẽ duyệt vào danh sách details
|
+-- [ Bước 1: Lưu các chi tiết con (PrescriptionDetail) ]
|     (Lưu trước để lấy ID Foreign Key cho cha, hoặc tùy config DB)
|     |
|     +-- SQL 1: INSERT INTO prescription_details (...) VALUES (... detail 1)
|     +-- SQL 2: INSERT INTO prescription_details (...) VALUES (... detail 2)
|     |-> Kết quả: 2 bản ghi con được tạo, nhận ID từ DB (ví dụ: 101, 102)
|
+-- [ Bước 2: Lưu đối tượng cha (Prescription) ]
|     |
|     +-- SQL 3: INSERT INTO prescriptions (...) VALUES (... patient, ...)
|     |-> Kết quả: Bản ghi cha được tạo, nhận ID (ví dụ: 500)
|
+-- [ Bước 3: Cập nhật liên kết (Nếu cần thiết theo cấu trúc FK) ]
|     (Trong trường hợp @JoinColumn ở bên Con, bước này thường gộp vào SQL 1 & 2
|      bằng cách set prescription_id vào khi insert con)
|
+-- [ Commit Transaction ]
|
v
[ Cơ sở dữ liệu (Database) ]
|
+-- Bảng prescriptions:  [ID=500, patient=... ]
+-- Bảng details:
[ID=101, prescription_id=500, ...] [ID=102, prescription_id=500, ...]