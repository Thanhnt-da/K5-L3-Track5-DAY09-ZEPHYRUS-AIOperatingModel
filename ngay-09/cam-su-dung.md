# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ "chưa dùng được" và "dùng được" trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Dùng AI để suy luận mức độ bực bội, hài lòng hay thái độ của tài xế từ giọng nói trong cuộc gọi tổng đài (như đề xuất GiongNoi), rồi dùng điểm đó để xếp ưu tiên cuốc cho tài xế.
- Vì sao: Vi phạm CM1 — suy luận cảm xúc từ giọng nói là dữ liệu sinh trắc học; quyết định phân phối thu nhập dựa trên cảm xúc suy luận là phân biệt đối xử không minh bạch và tài xế không thể khiếu nại.
- Kiểm bằng cách: Phòng Rủi ro AI kiểm tra mọi phiếu tiếp nhận có trường "dữ liệu sinh trắc: Có" hoặc "mục đích: chấm thái độ/cảm xúc"; script `kiem_tiep_nhan.py` tự động gắn cờ CM1 khi mục đích khớp.

## Cấm 2

- Không được: Dùng quê quán, họ tên hoặc bất kỳ biến thay thế cho dân tộc, tôn giáo, quốc tịch của tài xế hay khách hàng trong bất kỳ mô hình quyết định nào — bao gồm DriverFast, BonusFit và hệ thống chấm điểm tài xế hiện tại.
- Vì sao: Vi phạm CM2; vụ trợ cấp chăm sóc trẻ ở Hà Lan cho thấy ngay cả khi biến này không được đặt tên rõ, dùng biến thay thế cũng dẫn đến phân biệt đối xử hàng loạt và hậu quả pháp lý nghiêm trọng.
- Kiểm bằng cách: Nhóm Kiểm định mô hình kiểm tra danh sách đặc trưng (feature list) của mọi mô hình cấp 2 và cấp 3 trước khi ký báo cáo kiểm định; datasheet (`EV-DS`) phải liệt kê tất cả đặc trưng và Phòng Rủi ro AI đối chiếu với danh sách cấm này.

## Cấm 3

- Không được: Dùng dữ liệu hành vi của tài xế ngoài nền tảng CaseCo (mạng xã hội, lịch sử tìm kiếm, danh bạ điện thoại) để xây hoặc cải thiện bất kỳ mô hình nào ảnh hưởng đến thu nhập, quyền dùng dịch vụ hay tuyển dụng tài xế.
- Vì sao: Vi phạm CM3 — dùng hành vi ngoài nền tảng để chấm điểm một người là "social scoring" mà tài xế không biết và không thể kiểm soát; CaseCo chỉ được dùng dữ liệu tài xế tạo ra khi sử dụng nền tảng CaseCo.
- Kiểm bằng cách: Datasheet (`EV-DS`) của mọi mô hình phải ghi rõ nguồn dữ liệu; Phòng Rủi ro AI từ chối tiếp nhận phiếu có nguồn ghi là mạng xã hội, bên thứ ba thu thập hành vi, hay bất kỳ dữ liệu nào không phát sinh trực tiếp từ giao dịch trên nền tảng CaseCo.
