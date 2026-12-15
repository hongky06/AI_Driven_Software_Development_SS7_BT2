# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: cho đặt từ hôm nay đến ngày xa nhất là 14 ngày kể từ hôm nay, tính cả ngày thứ 14; từ chối ở máy chủ và hiện lời báo khi vượt giới hạn.
- Không làm: hạn mức theo người, duyệt ngoại lệ và màn quản trị.

## Hành vi
- Hôm nay được phép đặt.
- Ngày đã qua không được phép đặt.
- Ngày thứ 14 kể từ hôm nay được phép đặt.
- Ngày thứ 15 trở đi không được phép đặt.
- Máy chủ phải thực hiện kiểm tra và từ chối yêu cầu không hợp lệ; kiểm tra trên giao diện không thay thế kiểm tra ở máy chủ.
- Lời báo cho yêu cầu không hợp lệ phải ghi rõ ngày xa nhất còn được phép đặt.
- Lịch đã đặt từ trước giữ nguyên, kể cả khi ngày của lịch xa hơn 14 ngày.

## Trường hợp biên
- Ngày xa nhất được tính trọn trong khoảng cho phép.
- Không có quy tắc đặc biệt cho lượt đặt đã tồn tại; các lịch cũ không bị hủy hoặc đổi khi giới hạn mới được áp dụng.

## Tiêu chí nghiệm thu
1. Đặt hôm nay thành công.
2. Đặt một ngày đã qua bị từ chối.
3. Đặt đúng ngày thứ 14 thành công.
4. Đặt ngày thứ 15 hoặc xa hơn bị từ chối bởi máy chủ.
5. Lời báo từ chối ghi rõ ngày xa nhất còn được phép đặt.
6. Lịch đã đặt từ trước mà vượt giới hạn vẫn được giữ nguyên.
