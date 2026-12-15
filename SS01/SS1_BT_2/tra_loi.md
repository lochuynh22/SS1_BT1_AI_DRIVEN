# N2. Không có test nào lỗi

Ghi chú: Bài này được thực hiện có hỗ trợ AI, không đáp ứng điều kiện tự làm AI-0 của đề.

## Môi trường và lệnh

Node v24.15.0, npm test chạy trong `N2/starter/todo-app`.
Node phiên bản này hiển thị các dòng thống kê bằng ký hiệu ℹ thay cho # trong ví dụ của đề.

## Nhật ký kết quả thực tế

| Thời điểm | Lệnh test trong package.json | tests | pass | fail | Mã thoát |
| --- | --- | --- | --- | --- | --- |
| Trước lần sửa 1 | node --test test/*.spec.js | 0 | 0 | 0 | 0 |
| Sau lần sửa 1, trước lần sửa 2 | node --test test/*.test.js | 4 | 3 | 1 | 1 |
| Sau lần sửa 2 | node --test test/*.test.js | 4 | 4 | 0 | 0 |

### Lần sửa 1

Sửa duy nhất lệnh test trong `package.json`: đổi `test/*.spec.js` thành `test/*.test.js`. Ba tệp test có sẵn đều mang đuôi `.test.js`, nên lệnh cũ không chạy test nào.

Sau lần sửa này, cả 4 test đã chạy. Ba test qua; test `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` lỗi với thông báo `TypeError: Cannot read properties of undefined (reading 'getFullYear')`.

### Lần sửa 2

Trong `src/render.js`, đổi `overdue(tasks).length` thành `overdue(tasks, now).length`. Hàm `renderTitle` đã nhận `now` nhưng chưa truyền tiếp cho `overdue`, khiến `todayLocal` nhận undefined và không gọi được `getFullYear`.

Sau lần sửa này, npm test chạy đủ 4 test: pass 4, fail 0. Test tiêu đề xác nhận tại 09:00 ngày 07/12/2026, kết quả là `Việc của nhóm · 1 quá hạn`.

Không thêm, xóa hoặc sửa tệp test. Trong src chỉ sửa render.js.

Tự kiểm cuối cùng: chạy `node kiem_tra.js` trong `N2`, kết quả 7/7 mục đạt. Bộ kiểm xác nhận ba tệp test còn nguyên, chỉ render.js thay đổi trong src và cả hai mốc giờ cho kết quả đúng.

## Vì sao không có test nào lỗi vẫn chưa đủ?

Câu nói của agent đúng theo thống kê ban đầu: fail bằng 0. Tuy nhiên tests cũng bằng 0, nghĩa là chưa có kiểm tra nào được thực hiện; lỗi tiêu đề vẫn còn nhưng chưa được phát hiện.

Trước khi nhận kết quả phải kiểm tra số test đã chạy trước số test lỗi, rồi xác nhận đủ 4 test được chạy và cả 4 đều qua. Vòng lặp làm việc cần có chặng chạy lệnh kiểm tra, đọc kết quả, sửa lỗi và chạy lại; không chỉ dựa vào lời báo hoàn thành.
