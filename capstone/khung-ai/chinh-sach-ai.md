# Chính sách AI của CaseCo · bản phác thảo

> Một đến hai trang. Thay mọi "…" bằng nội dung của nhóm, mỗi mục vài gạch đầu dòng. Khung và câu hỏi của từng mục: `du-lieu/khung-chinh-sach-ai.md`.
> Bắt đầu từ ba mục cấm nhóm viết ở chu trình 2. Chạy `python3 scripts/kiem_so_dang_ky.py`.

## 1. Mục đích và phạm vi

- Chính sách áp dụng cho mọi hệ thống AI mà CaseCo tự xây, mua hoặc thuê của bên thứ ba, kể cả công cụ AI nhân viên dùng trong công việc hàng ngày.
- "Hệ thống AI" là hệ thống suy luận từ dữ liệu để tạo ra kết quả ảnh hưởng đến quyết định về người, theo định nghĩa tại EU AI Act Điều 3 và Luật 134/2025.
- Chính sách không áp dụng cho phần mềm quy tắc thuần túy (không học từ dữ liệu) và các công cụ hỗ trợ cá nhân không tạo ra kết quả ảnh hưởng đến người khác.

## 2. Nguyên tắc

- Minh bạch: người bị ảnh hưởng bởi quyết định AI phải có thể biết quyết định đó dựa trên gì và có kênh khiếu nại.
- Trách nhiệm giải trình: mỗi hệ thống AI có một chủ sở hữu nghiệp vụ chịu trách nhiệm về kết quả, không phải nhóm kỹ thuật.
- Không phân biệt đối xử: mô hình được kiểm định công bằng theo nhóm người trước khi triển khai và định kỳ sau đó.
- Giám sát của con người: hệ thống cấp 2 và cấp 3 phải có người xem lại trước khi quyết định có tác động lớn đến một cá nhân được thực thi.

## 3. Vai trò

- Tuyến 1 — Chủ hệ thống (giám đốc nghiệp vụ dùng kết quả): sở hữu rủi ro, đề xuất và duy trì hệ thống.
- Tuyến 2 — Phòng Rủi ro AI, Nhóm Kiểm định mô hình, DPO: thách thức và giám sát Tuyến 1; Nhóm Kiểm định không phê duyệt và không báo cáo cho người xây mô hình.
- Tuyến 3 — Kiểm toán nội bộ: đảm bảo độc lập, báo cáo Ủy ban Kiểm toán thuộc HĐQT.
- Ủy ban Quản trị AI (Chủ tịch: Giám đốc Rủi ro): phê duyệt hệ thống cấp 3 và chính sách AI.

## 4. Phân cấp rủi ro

- Cấp 1 (thấp): không xử lý dữ liệu cá nhân, không tác động trực tiếp đến thu nhập hay quyền dùng dịch vụ, không dùng bên thứ ba.
- Cấp 2 (trung bình): xử lý dữ liệu cá nhân, hoặc tương tác trực tiếp với khách hàng/tài xế, hoặc dùng mô hình bên thứ ba.
- Cấp 3 (cao): ra quyết định về việc làm, thu nhập, khóa tài khoản hay quyền dùng dịch vụ của một người cụ thể; hoặc xử lý dữ liệu sinh trắc học; hoặc thuộc bậc rủi ro cao theo EU AI Act.
- Bị cấm: khớp một trong các mục tại mục 6 — từ chối ngay, không phân cấp tiếp.

## 5. Phê duyệt và bằng chứng

- Cấp 1: chủ hệ thống tự phê duyệt; bằng chứng tối thiểu: phiếu tiếp nhận và tự đánh giá rủi ro.
- Cấp 2: Trưởng phòng Rủi ro AI phê duyệt; thêm DPO nếu có dữ liệu cá nhân; bằng chứng thêm: DPIA, đánh giá nhà cung cấp nếu dùng bên thứ ba.
- Cấp 3: Ủy ban Quản trị AI phê duyệt sau khi có báo cáo kiểm định độc lập; thêm DPO; bằng chứng bắt buộc: kiểm định độc lập, đánh giá tác động AI, kế hoạch giám sát, ý kiến Pháp chế.

## 6. Sử dụng bị cấm

- Không dùng AI để suy luận cảm xúc, thái độ, mức hài lòng của tài xế hay nhân viên từ khuôn mặt hay giọng nói để ra quyết định ảnh hưởng đến thu nhập hoặc phân phối công việc. Vì sao: suy luận cảm xúc từ sinh trắc học là quyết định không minh bạch, không khiếu nại được. Kiểm: Phòng Rủi ro AI gắn cờ tự động mọi phiếu tiếp nhận có trường dữ liệu sinh trắc và mục đích chấm thái độ.
- Không dùng dân tộc, tôn giáo, quốc tịch hay biến thay thế cho chúng (quê quán, họ) trong bất kỳ mô hình nào ra quyết định về tài xế hay khách hàng. Vì sao: bài học từ vụ trợ cấp chăm sóc trẻ ở Hà Lan cho thấy biến thay thế cũng gây phân biệt đối xử hàng loạt. Kiểm: Nhóm Kiểm định xem danh sách đặc trưng trước khi ký báo cáo kiểm định.
- Không dùng dữ liệu hành vi của tài xế ngoài nền tảng CaseCo (mạng xã hội, danh bạ, lịch sử tìm kiếm) để xây hoặc cải thiện mô hình ảnh hưởng đến thu nhập hay tuyển dụng. Vì sao: tài xế không biết dữ liệu này được thu thập và không thể kiểm soát. Kiểm: datasheet của mọi mô hình phải ghi nguồn dữ liệu; Phòng Rủi ro AI từ chối phiếu có nguồn ngoài nền tảng CaseCo.

## 7. Sổ đăng ký và tiếp nhận

- Mọi hệ thống AI phải được đăng ký vào sổ đăng ký AI trước khi đưa vào sử dụng; mọi thay đổi mục đích cũng phải đăng ký lại.
- Trường bắt buộc: mã, tên, mục đích, chủ sở hữu, cấp nội bộ, người phê duyệt, trạng thái, lịch thẩm định lại.
- Phòng Rủi ro AI giữ sổ; sổ được cập nhật mỗi khi có hệ thống mới hoặc thay đổi trạng thái.

## 8. Giám sát, thẩm định lại, ngoại lệ

- Cấp 3: thẩm định lại tối đa 12 tháng sau khi chạy hoặc khi đổi mục đích.
- Cấp 2: thẩm định lại tối đa 24 tháng hoặc khi đổi mục đích.
- Cấp 1: thẩm định lại khi đổi mục đích.
- Ngoại lệ: Ủy ban Quản trị AI có thể cấp ngoại lệ cho thời hạn thẩm định lại, nhưng phải ghi rõ lý do và hạn mới vào sổ đăng ký.

## 9. Chủ sở hữu chính sách

- Chủ sở hữu: Giám đốc Rủi ro (CRO).
- Phê duyệt: Ủy ban Quản trị AI.
- Ngày rà soát tiếp theo: 2027-06, hoặc khi có thay đổi pháp lý quan trọng.
