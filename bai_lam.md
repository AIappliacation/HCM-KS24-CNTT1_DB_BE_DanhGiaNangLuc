# Bài làm CinemaBox – Database + Backend

Họ tên: Bùi Tuấn Giang
Mã sinh viên: 101088
Lớp: HCM-KS24-CNTT1

## Pha 1 (không dùng AI)

Tự đánh dấu phần đã xong trước mốc 1 (chỉ để GV tham khảo, không thay cho kết quả chấm):

- [x] I1  - [x] I2  - [x] I3  - [x] Endpoint GET /api/rooms/{id}
- [x] F1  - [x] F2  - [x] F3  - [x] API khách hàng (tạo, xem, danh sách, validate, lỗi)

Ghi chú (nếu có): Đã hoàn thành phần SQL và API ở mục 4.1, 4.2.

## Pha 2 (được dùng AI)

### Cách bạn chống bán vượt số ghế khi nhiều người đặt cùng lúc

- Chọn **Pessimistic Locking** ở mức dòng bằng `@Lock(LockModeType.PESSIMISTIC_WRITE)` (`SELECT ... FOR UPDATE`) trên `ShowtimeRepository.findByIdForUpdate` kết hợp `@Transactional` trong `BookingService.create`.
- Khi nhiều request cùng đặt vào một suất chiếu, các giao dịch xếp hàng theo khoá dòng `showtimes` nên luôn đọc `available_seats` mới nhất, không bán vượt ghế và không từ chối nhầm khi vẫn còn ghế; hai suất chiếu khác nhau không khoá lẫn nhau.
- Đã kiểm chứng bằng chạy thử gọi API song song nhiều lần và kiểm tra số ghế còn lại khớp với tổng vé `CONFIRMED` trong H2 Console.

### Cách bạn hoàn tác khi thanh toán lỗi

- Phương thức `BookingService.create` chạy trong một `@Transactional`. Khi `paymentGateway.charge(...)` ném `PaymentFailedException` (một `RuntimeException`), Spring tự động rollback toàn bộ transaction: `available_seats` giữ nguyên và không có bản ghi `bookings` nào được lưu; `GlobalExceptionHandler` trả về `402 PAYMENT_FAILED`.

### Test bạn đã viết (tên lớp, tên test, mỗi test kiểm tra điều gì)

Lớp `BookingApiTest`:
- `datVeHopLe_khachGoldGiam20PhanTram`: kiểm tra đặt vé hợp lệ trả `201`, giảm 20% cho khách `GOLD`, trừ đúng ghế và có `paymentRef`.
- `datVe_thanhToanBiTuChoi_hoanTacDuLieu`: kiểm tra khi tổng tiền vượt hạn mức 1.000.000, API trả `402 PAYMENT_FAILED`, số ghế và số bản ghi `bookings` được hoàn tác nguyên vẹn.
- `datVe_khongDuGhe_tra409VaGiuNguyenDuLieu`: kiểm tra đặt vượt số ghế trả `409 NOT_ENOUGH_SEATS` và không đổi dữ liệu.
- `datVe_duLieuSaiVaKhongTonTai`: kiểm tra `quantity > 6` trả `400 VALIDATION_FAILED`, khách hàng không tồn tại trả `404 NOT_FOUND`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Cách chống race condition khi nhiều người đặt vé cùng một suất chiếu trong Spring Data JPA + H2. | Gợi ý dùng `@Version` (Optimistic Lock) kèm retry, hoặc `@Lock(LockModeType.PESSIMISTIC_WRITE)` (`SELECT ... FOR UPDATE`). | **Giữ** `PESSIMISTIC_WRITE`, **bỏ** `@Version` vì với `FakePaymentGateway` trễ 80ms, optimistic lock dễ gây xung đột liên tục và từ chối nhầm nếu hết số lần retry. Đã kiểm chứng bằng gọi nhiều request đặt vé và kiểm tra `available_seats` trên H2 Console. |
| 2 | Cách tính giảm giá 20% cho khách GOLD làm tròn xuống tới đồng. | Gợi ý dùng `(long) Math.floor(baseAmount * 0.8)`. | **Sửa** thành `(baseAmount * 4) / 5` dùng số nguyên để tránh sai số dấu phẩy động. Đã kiểm chứng bằng test `datVeHopLe_khachGoldGiam20PhanTram`. |
| 3 | Cách viết test JUnit 5 chứng minh thanh toán lỗi sẽ hoàn tác dữ liệu với `FakePaymentGateway`. | Gợi ý mock `PaymentGateway` bằng `@MockBean` để ném `PaymentFailedException`. | **Bỏ** `@MockBean`, **sửa** thành tạo suất chiếu giá 250.000 và đặt 5 vé (tổng 1.250.000 > 1.000.000) để test chạy trực tiếp với `FakePaymentGateway` thật và kiểm chứng rollback trong H2 (`datVe_thanhToanBiTuChoi_hoanTacDuLieu`). |
