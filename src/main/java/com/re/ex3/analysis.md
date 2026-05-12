Phân tích: Giải thích tại sao thiếu CascadeType.ALL lại gây ra lỗi trên? 
Tại sao nên dùng FetchType.LAZY cho danh sách chi tiết thuốc?

- vì Hibernate không biết phải lưu dữ liệu con PrescriptionDetail, nó chỉ biết là hiện cần lưu
  Prescription còn detail con mặc định không được khai báo nên hibernate không biết

- Dùng LAZY giúp tối ưu hiệu năng, tránh tải thừa dữ liệu khi chỉ cần thông tin tổng quan 
của Đơn thuốc mà không cần những thông tin chi tiết. Thông tin chi tiêt nê để khi nào xem chi tiết mới load