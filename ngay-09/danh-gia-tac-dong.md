# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi "…" bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: BonusFit dự báo độ nhạy của từng tài xế với tiền thưởng và tự động đặt mục tiêu số chuyến cùng mức thưởng tuần riêng cho từng người. Mỗi thứ Hai, app tài xế hiển thị mục tiêu và mức thưởng tương ứng mà không có nhân viên nào duyệt từng mức.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng gửi thẳng vào app tài xế; không có người duyệt từng quyết định cá nhân. Giám đốc Vận hành tài xế duyệt khung chính sách tổng, không duyệt mức của từng tài xế.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế tại Việt Nam và tài xế tại Ba Lan khi mở dịch vụ; ảnh hưởng trực tiếp đến thu nhập hàng tuần.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Luồng dữ liệu lịch sử chuyến và thu nhập tuần đã được xác định; cơ sở pháp lý dùng hợp đồng lao động (thực hiện hợp đồng); biện pháp bảo vệ gồm mã hóa và hạn chế truy cập đã ghi trong DPIA.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA không xét tác hại từ mô hình ra quyết định về thu nhập — đặc biệt là mô hình sai theo nhóm tài xế, thiếu kênh khiếu nại, và tác động tích lũy khi tài xế chạy quá giờ an toàn để đạt mục tiêu hệ thống đặt ra.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Mục tiêu cá nhân hóa thúc đẩy tài xế lái quá giờ an toàn để đạt thưởng | Tài xế, hành khách | 3 | 2 | MOT_PHAN |
| Mô hình định giá khác nhau cho tài xế tương tự gây phân biệt thu nhập không minh bạch | Tài xế | 2 | 2 | CO |
| Tài xế không biết mục tiêu được tính thế nào và không có cách khiếu nại mức thưởng sai | Tài xế | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Quyền không bị phân biệt đối xử trong phân phối thu nhập: mô hình có thể tạo chênh lệch hệ thống giữa các nhóm tài xế.
- Quyền được giải thích và khiếu nại: hiện tại tài xế không nhận được giải thích về mức thưởng và không có kênh phản hồi chính thức.
- An toàn cá nhân: mục tiêu được cá nhân hóa theo lịch sử hành vi có thể vô tình khuyến khích làm việc quá mức.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Lái quá giờ an toàn | Gắn giới hạn cứng: hệ thống không gửi mục tiêu khi tài xế đã vượt 10 tiếng lái trong ngày; theo dõi chỉ số làm thêm giờ hàng tuần | Giám đốc Vận hành tài xế |
| Phân biệt thu nhập | Nhóm Kiểm định chạy kiểm định công bằng theo nhóm tài xế (giới tính, khu vực) trước khi triển khai và 6 tháng một lần sau đó | Nhóm Kiểm định mô hình |
| Không có kênh khiếu nại | Thêm mục "Hỏi về mục tiêu tuần" trong app tài xế; nhân viên Vận hành xem xét trong 3 ngày làm việc | Giám đốc Vận hành tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Giới hạn cứng giờ lái giảm rủi ro an toàn nhưng không loại bỏ hoàn toàn; kiểm định công bằng có thể không phát hiện phân biệt đối xử tinh tế theo các biến ẩn chưa xét đến.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN — triển khai thí điểm 500 tài xế tại một thành phố trước khi mở rộng toàn quốc; Nhóm Kiểm định đánh giá kết quả thí điểm sau 60 ngày.
- Điều kiện hoặc lý do: Quy mô 42.000 tài xế và tác động trực tiếp đến thu nhập khiến việc sửa sai sau triển khai toàn diện tốn kém hơn nhiều so với thí điểm kiểm soát trước.
