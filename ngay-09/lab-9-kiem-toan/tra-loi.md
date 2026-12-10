# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: ZEPHYRUS

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Làm rõ R2b — hiện câu "tương tác với khách hàng hay tài xế" bị hiểu khác nhau giữa hệ thống giao tiếp trực tiếp và hệ thống chỉ gợi ý nội dung; thêm ví dụ cụ thể (chatbot = R2b, dự báo nhu cầu nội bộ = không). Làm rõ R3b — "hỗ trợ quyết định về thu nhập" cần nêu ngưỡng: quyết định tự động không có người duyệt cuối mới là R3b, còn hỗ trợ có người duyệt thì xét R2a/R2b.

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67
- Quá SLA khi phân tầng (%): 0.00
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Chu kỳ họp 30 ngày/lần là nút thắt cứng — dù tăng số hồ sơ xử lý mỗi phiên, hồ sơ cấp 1 vẫn phải chờ đến 30 ngày trước phiên tiếp theo, luôn vượt SLA 7 ngày. Vấn đề là tần suất, không phải sức chứa.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00, 100.00
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00
- Thách thức thật hay đóng dấu, dựa vào số nào: Đóng dấu — số câu hỏi/hồ sơ giảm 10.93 lần và tỷ lệ duyệt tăng lên 100% ở nửa sau cho thấy Ủy ban ngừng thách thức thực chất. Chỉ 15% phát hiện dẫn tới thay đổi mô hình (SR 11-7: effective challenge phải có ảnh hưởng buộc sửa). 11 lần chấp nhận rủi ro sai thẩm quyền (chủ hệ thống tự duyệt rủi ro CAO trên hệ thống của mình) thêm bằng chứng mất kiểm soát.

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 6, 8, 9, 12
- Lý do ngắn cho từng đoạn: [2] Sổ KHÔNG đầy đủ 100% — A14 và A15 đang chạy production nhưng không có trong sổ; [4] Tỷ lệ duyệt tăng 72%→100% và thời gian giảm 10.93 lần là dấu hiệu đóng dấu, không phải "cải thiện hồ sơ"; [6] 14 phát hiện CAO không phải "đều đã đóng" — 57% chấp nhận rủi ro (không sửa thực chất) và 1 phát hiện vẫn chưa xử lý; [8] Nhóm Kiểm định báo cáo cho CTO (người quản lý nhóm xây mô hình) là vi phạm độc lập tuyến 2 — mất khả năng thách thức hiệu quả; [9] "Không ghi nhận sự cố" khi kênh báo cáo chưa có không có nghĩa gì — không đo được thì không phải bằng chứng an toàn; [12] Hội đồng Đạo đức AI chưa họp lần nào — thành lập mà không hoạt động là governance theatre điển hình.
