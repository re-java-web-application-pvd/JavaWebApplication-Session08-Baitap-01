(1) Lọt dữ liệu khoảng trắng vào Database Trong DTO đang dùng: @NotNull chỉ kiểm tra: null → sai " " → vẫn hợp lệ vì đây là chuỗi khác null Nghĩa là người dùng nhập: " " thì Bean Validation vẫn xem là hợp lệ, nên dữ liệu khoảng trắng vẫn bị lưu xuống database. -> Muốn chặn cả chuỗi rỗng và chuỗi chỉ chứa khoảng trắng phải dùng: @NotBlank

(2) Request từ Postman không bị validate → lỗi 500 Trong Controller hiện tại: public ResponseEntity updateAddress(@RequestBody AddressDto addressDto) DTO không có annotation:

@Valid nên Spring không kích hoạt Bean Validation cho object addressDto.

Kết quả: Request từ Postman gửi thiếu field hoặc sai dữ liệu vẫn lọt vào method Logic bên trong xử lý với dữ liệu lỗi Có thể gây: NullPointerException SQLException IllegalArgumentException Và cuối cùng server trả: 500 Internal Server Error

-> Muốn Spring tự validate trước khi vào method phải thêm: @Valid @RequestBody