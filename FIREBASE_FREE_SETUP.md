# Cấu hình Firebase miễn phí cho radeTN

Tài liệu này dành cho nhánh `feature/online-exam-control`. Không thay đổi cấu hình Firebase đang chạy cho đến khi hoàn tất phần mã tương ứng.

## Nguyên tắc chi phí

- Chỉ sử dụng Firebase Spark (miễn phí).
- Không liên kết phương thức thanh toán, không nâng cấp Blaze.
- Không sử dụng Cloud Functions, máy chủ thuê hoặc dịch vụ trả phí.
- Nếu Firebase thông báo vượt hạn mức miễn phí, dừng đồng bộ và kiểm tra hạn mức; không bật thanh toán tự động.

## Trạng thái hiện tại đã kiểm tra

- Realtime Database URL: `https://radetn-default-rtdb.asia-southeast1.firebasedatabase.app/`
- Dữ liệu tại nút gốc được quan sát là `null` ở lần kiểm tra trước.
- Quy tắc hiện tại khóa toàn bộ đọc/ghi:
  ```json
  {
    "rules": {
      ".read": false,
      ".write": false
    }
  }
  ```
- Ứng dụng hiện tại chỉ nạp Firebase App và Realtime Database SDK; chưa có Firebase Authentication.
- Mã hiện tại lưu kho đề và bài nộp tại hai nhánh cũ `thpt_tin_kho_de` và `thpt_tin_submissions`. Không thể coi hai nhánh này là an toàn để học sinh truy cập: dữ liệu đề có chứa đáp án.

## Các bước cấu hình thủ công (chưa thực hiện)

1. Mở Firebase Console và chọn đúng dự án `radetn`.
2. Kiểm tra dự án vẫn ở gói Spark. Không nhấn nâng cấp Blaze và không thêm phương thức thanh toán.
3. Trong Authentication > Sign-in method, bật Email/Password cho tài khoản giáo viên. Chỉ bật Anonymous nếu phiên bản ứng dụng đã triển khai luồng học sinh ẩn danh.
4. Tạo tài khoản giáo viên trong Authentication. Không gửi mật khẩu cho học sinh và không đưa mật khẩu vào mã nguồn.
5. Ghi lại UID của tài khoản giáo viên để cấu hình quyền giáo viên trong Realtime Database Rules sau khi hoàn tất cấu trúc dữ liệu mới.

## Cấu trúc dữ liệu đích

Dữ liệu cần tách riêng thành các vùng có quyền truy cập khác nhau:

- `examRooms/{roomId}/public`: mã phòng, trạng thái phòng, thời gian và câu hỏi/đáp án lựa chọn đã loại bỏ đáp án đúng.
- `examRooms/{roomId}/private`: đáp án chuẩn và cấu hình chấm; chỉ giáo viên được phép đọc.
- `examRooms/{roomId}/participants/{uid}`: thông tin tham gia và trạng thái của từng học sinh.
- `examRooms/{roomId}/answers/{uid}`: câu trả lời thô do chính học sinh đó gửi.
- `examRooms/{roomId}/results/{uid}`: kết quả do phía giáo viên tổng hợp sau khi đối chiếu đáp án.

Không chuyển nguyên dữ liệu từ `thpt_tin_kho_de` sang vùng public vì mỗi câu hỏi hiện có trường đáp án.

## Giới hạn kỹ thuật cần hiểu rõ

GitHub Pages chỉ phục vụ mã tĩnh. Firebase Realtime Database Rules có thể giới hạn quyền đọc/ghi theo tài khoản, nhưng khi không có máy chủ tin cậy hoặc Cloud Functions thì không thể bảo đảm tuyệt đối chống sửa mã trình duyệt, giả mạo câu trả lời, hoặc gian lận thời gian. Đồng hồ trên thiết bị học sinh không phải đồng hồ thi có thể cưỡng chế tuyệt đối.

Vì vậy, thiết kế miễn phí sẽ ưu tiên:
- Không gửi đáp án đúng xuống thiết bị học sinh.
- Chỉ cho học sinh đọc thông tin phòng và đề công khai.
- Mỗi học sinh chỉ ghi dữ liệu của chính tài khoản mình.
- Chỉ giáo viên được điều khiển trạng thái phòng và đọc đáp án.
- Giáo viên chấm lại bài từ câu trả lời thô ở phía giao diện giáo viên.
- Hiển thị rõ trạng thái kết nối và cảnh báo khi không thể đồng bộ.

## Cảnh báo bảo toàn dữ liệu

Không thay thế hoặc xóa các nhánh dữ liệu cũ, không đổi Firebase Rules sang `.read: true` / `.write: true`, và không đưa ứng dụng mới vào sử dụng chính thức trước khi kiểm thử bằng hai tài khoản riêng (giáo viên và học sinh) trên hai mạng khác nhau.
