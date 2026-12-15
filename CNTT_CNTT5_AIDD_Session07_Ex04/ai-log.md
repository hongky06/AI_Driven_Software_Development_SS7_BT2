# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | “Đọc chính xác hai file ex04/docs/team-answers.md và ex04/docs/specs/booking-window.md trong workspace. Đây là nhiệm vụ duyệt tài liệu, không viết code. Nhiệm vụ: 1) So sánh từng câu trong spec với đúng các điều đã chốt trong team-answers. 2) Liệt kê chỗ: bỏ ngỏ, tự thêm, đổi điều đã chốt, hoặc thiếu. 3) Không sửa file; chỉ trả về bảng findings có cột STT, câu trong spec, loại, chốt lại thế nào, và nêu những quyết định bạn tự chốt cho câu chưa có trong team-answers kèm lý do. 4) Không bịa, không suy đoán ngoài hai file. 5) Nhắc rõ chỗ agent có thể báo nhầm (nếu có).” | Agent đã tìm thấy: giới hạn một tháng đổi thành 14 ngày; màn quản trị phải bỏ; lịch cũ phải giữ; ngày thứ 14 tính vào; máy chủ phải từ chối; lời báo phải ghi ngày xa nhất; kiểm tra UI không thay máy chủ; tiêu chí nghiệm thu còn mơ hồ. | Đã đối chiếu từng finding với team-answers, giữ nguyên các điều đã chốt và bỏ câu đổi giờ ngoài phạm vi. |

## 2. Bảng chỗ hở tự rà trước khi hỏi agent

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | “chỉ cho đặt trong khoảng một tháng tới” | Đổi điều đã chốt | Đổi thành: được đặt xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14 |
| 2 | “Nếu muốn, thêm màn quản trị để đổi số ngày.” | Tự thêm / đổi điều đã chốt | Xóa; team-answers chốt không làm màn quản trị |
| 3 | “hạn mức theo người; duyệt ngoại lệ” trong phần Không làm | Thiếu rõ ràng điều đã chốt | Đây là hai loại trừ không trái điều đã chốt; giữ nguyên vì không mở rộng hoặc thay đổi quy tắc 14 ngày |
| 4 | “Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.” | Bỏ ngỏ / đổi điều đã chốt | Chốt: giữ nguyên; không hủy |
| 5 | “Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.” | Bỏ ngỏ | Chốt: ngày thứ 14 được tính |
| 6 | “Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.” | Tự thêm, ngoài phạm vi có câu trả lời | Xóa khỏi spec; không có trong team-answers và không liên quan trực tiếp đến cửa sổ đặt trước |
| 7 | “Giới hạn được kiểm ở màn Đặt phòng.” | Thiếu | Cần kiểm tra ở cả máy chủ và màn Đặt phòng; máy chủ là bắt buộc |
| 8 | “Đặt một ngày quá xa thì hệ thống xử lý hợp lý.” | Bỏ ngỏ / thiếu | Cần từ chối và lời báo ghi rõ ngày xa nhất còn đặt được |
| 9 | “Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối...” | Thiếu hôm nay/ngày quá khứ tách bạch | Chốt: hôm nay đặt được, ngày đã qua không được; quá xa bị từ chối |
| 10 | Tiêu chí nghiệm thu chỉ thử “ngày trong khoảng” và “ngày quá xa” | Thiếu | Cần có ít nhất: ngày thứ 14 thành công, ngày 15 bị từ chối, hôm nay thành công, hôm qua bị từ chối, lịch cũ giữ nguyên và máy chủ từ chối |

## 3. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Câu chưa có trong team-answers | Chỉ tự chốt khi có thể loại bỏ câu ngoài phạm vi hoặc dịch đúng nguyên tắc đã chốt | Không được thay/đổi điều đã chốt bằng suy đoán |
| Màn quản trị | Không làm | Điều đã chốt rõ |
| Đổi giờ lịch | Không ghi quy tắc này | Không có câu trả lời, đồng thời không thuộc cửa sổ đặt mới |
| Kiểm tra UI và máy chủ | Ghi cả hai; máy chủ từ chối là bắt buộc | team-answers đã chốt từ chối ở máy chủ; UI là phần hợp lý bổ sung |

## 4. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent tự chốt giữ quy tắc “không kiểm lại khi chỉ đổi giờ” dù team-answers không chốt điều này, và đánh giá phần đổi giờ là bổ sung hợp lệ thay vì loại khỏi phạm vi.
- Phát hiện bằng cách nào: Đọc lại bảng findings của agent và đối chiếu cột điều đã chốt; không thấy câu nào nói đổi giờ trong team-answers.
- Đã xử lý và kiểm lại ra sao: Xóa hoàn toàn “Đổi giờ một lịch...” khỏi spec thay vì tự thêm một quy tắc mới. Sau đó đọc lại phần thay đổi: không còn một tháng, không còn màn quản trị, không còn hai khả năng cho lịch cũ/ngày cuối, và tất cả câu phải thoả team-answers đều được ghi rõ.

