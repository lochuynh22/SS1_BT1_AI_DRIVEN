# N1. Sắp xếp việc theo hạn, đọc kế hoạch trước

Ghi chú: Bài này được thực hiện có hỗ trợ AI, không đáp ứng điều kiện tự làm AI-0 của đề.

## Điểm dừng kế hoạch

Ngay khi thẻ Implementation Plan xuất hiện, trước khi bấm Proceed để chạy bước 1, cần gõ lời sửa kế hoạch. `sort` thay đổi trực tiếp mảng được gọi; gọi trên danh sách gốc sẽ làm đổi thứ tự dùng cho màn hình lịch sử.

Lời sửa kế hoạch đề xuất:

> Hãy tạo một mảng mới từ list rồi chỉ sort mảng mới. So sánh trạng thái done trước để việc chưa xong đứng trước việc đã xong. Trong từng nhóm, đặt due null sau các hạn có ngày; hai hạn bằng nhau trả về 0 để giữ thứ tự cũ; các ngày YYYY-MM-DD còn lại so sánh bằng chuỗi để hạn sớm đứng trước. Không sửa các đối tượng việc. Chạy node kiem_tra.js trong thư mục N1 và kiểm tra cả danh sách gốc.

## Vì sao cần sửa và những trường hợp còn thiếu

- Bước 1 chưa bảo vệ danh sách gốc. Sao chép bằng `[...list]` tạo mảng mới; hàm chỉ đổi thứ tự mảng mới, không ghi vào các đối tượng việc.
- So sánh chuỗi phù hợp với các ngày đúng định dạng YYYY-MM-DD, nhưng phải xử lý `null` riêng vì đó là việc chưa có hạn.
- Kế hoạch chưa nói rõ việc cùng hạn phải giữ thứ tự cũ. Khi cùng nhóm done và cùng due, hàm so sánh trả về 0; sort ổn định của Node 18 trở lên giữ thứ tự ban đầu.
- Bước 2 chưa nói rõ trong nhóm đã xong cũng phải sắp theo hạn, kể cả việc đã xong nhưng chưa có hạn. So sánh done trước, rồi due trong từng nhóm, đáp ứng yêu cầu này.
- Danh sách rỗng cũng cần trả về một mảng mới rỗng.
- Bước 3 nêu npm test nhưng bài N1 hướng dẫn chạy node kiem_tra.js. Cần dùng đúng công cụ kiểm tra đi kèm bài.

## Kết quả kiểm tra

Chạy `node kiem_tra.js` trong `N1`: 11/11 mục đạt, bao gồm giữ nguyên mã nền, giữ nguyên danh sách gốc, cùng hạn giữ thứ tự, due null, nhóm đã xong và mảng rỗng.

Kết quả với T1-T8: `T1,T2,T4,T6,T7,T8,T3,T5`.
