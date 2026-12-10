# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ "chưa dùng được" và "dùng được" trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: dùng dữ liệu vị trí GPS của tài xế thu được khi tài xế đang ngoại tuyến (ngoài giờ trực tuyến trên app) làm biến đầu vào cho bất kỳ mô hình nào ra quyết định về thưởng, kỷ luật hay tuyển tài xế, như SafeScore, DriverFast hay hệ thống thưởng.
- Vì sao: dữ liệu này được thu cho mục đích an toàn và định vị cuốc xe, không phải để chấm điểm đời sống riêng của tài xế ngoài giờ làm; tài xế không biết và không giải thích được vì sao mình bị trừ điểm, nên không khiếu nại được. Đây là lựa chọn riêng của CaseCo, đi xa hơn mức luật yêu cầu; chỗ nào liên quan đến căn cứ pháp lý về mục đích xử lý dữ liệu cá nhân thì ghi thành câu hỏi cho Pháp chế và DPO.
- Kiểm bằng cách: phiếu tiếp nhận (`EV-HS`) phải ghi nguồn dữ liệu và khoảng thời gian thu; Nhóm Kiểm định đối chiếu danh sách biến của mô hình trong datasheet (`EV-DS`) với danh sách nguồn dữ liệu được phép và ghi kết quả vào báo cáo kiểm định (`EV-KD`); Kiểm toán nội bộ lấy mẫu nhật ký truy vấn của pipeline dữ liệu, so dấu thời gian với trạng thái trực tuyến của tài xế.

## Cấm 2

- Không được: dùng điểm của mô hình, như SafeScore hay mô hình phát hiện cuốc xe gian lận, để tự động trừ thu nhập, hủy tiền thưởng hay giữ lại tiền thanh toán của tài xế khi tài xế chưa được thông báo lý do và chưa có kênh khiếu nại do người thật xem lại.
- Vì sao: thu nhập là sinh kế của tài xế; mô hình gian lận luôn có báo động nhầm, và nếu tiền bị giữ tự động thì tài xế chịu thiệt trước khi ai kịp phát hiện lỗi. Vụ trợ cấp chăm sóc trẻ ở Hà Lan cho thấy hậu quả khi người bị gắn cờ sai không có cách nào kêu.
- Kiểm bằng cách: ở bước tiếp nhận, Phòng Rủi ro AI đọc phiếu (`EV-HS`) xem điểm mô hình có nối thẳng vào hệ thống thanh toán không, và đòi thiết kế giám sát của con người (`EV-CN`) ghi rõ ai xem lại, trong bao lâu; Nhóm Kiểm định kiểm tra luồng xử lý thật sự có bước người xem lại và thông báo cho tài xế, ghi vào `EV-KD`; Kiểm toán nội bộ đối chiếu nhật ký thanh toán bị giữ hay bị trừ với nhật ký khiếu nại và người đã duyệt.

## Cấm 3

- Không được: để chatbot hỗ trợ khách hay một mô hình ngôn ngữ lớn của nhà cung cấp bên ngoài tự kết luận và đóng một khiếu nại về an toàn (tai nạn, quấy rối, hành hung) của khách hàng hay tài xế, hoặc tự từ chối bồi thường cho vụ đó, mà không chuyển cho nhân viên.
- Vì sao: khiếu nại an toàn có thể liên quan đến thương tích hay tội phạm, cần người chịu trách nhiệm phán đoán và lưu bằng chứng; mô hình ngôn ngữ có thể hiểu sai hay trả lời sai, và người bị hại không được bỏ lại với một câu trả lời tự động.
- Kiểm bằng cách: phiếu tiếp nhận (`EV-HS`) và thiết kế giám sát của con người (`EV-CN`) của mọi hệ thống chatbot phải mô tả quy tắc chuyển vụ an toàn cho nhân viên; trước khi phát hành, Nhóm Kiểm định chạy bộ kịch bản thử có khiếu nại an toàn và kiểm tra tỷ lệ chuyển cho người; kế hoạch giám sát sau triển khai (`EV-GS`) quy định hằng quý Phòng Rủi ro AI rà soát mẫu nhật ký hội thoại được gắn nhãn an toàn.
