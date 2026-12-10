# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: ZEPHYRUS

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Sửa R3b và R2a/R2c. (1) P05 XepCa có P_i thấp nhất (0,32), 12 nhóm chia 5 CAP_3, 5 CAP_2, 2 CAP_1 vì mô tả có câu "tài xế có thể từ chối": nên thêm vào R3b câu "kể cả khi người dùng có thể từ chối hoặc có người duyệt cuối, nếu kết quả làm đổi thu nhập, ưu tiên nhận cuốc hay quyền dùng dịch vụ thì vẫn là R3b", không thu hẹp R3b. (2) Cặp bị nhầm nhiều nhất là CAP_2–CAP_1 (171 cặp phiếu bất đồng), nằm ở P02, P11, P14, P18 (2 đến 4 nhóm xếp CAP_1): nên nêu rõ R2a gồm cả tên, số điện thoại, biển số, GPS, lịch sử chuyến kể cả khi dữ liệu chỉ đi qua nhà cung cấp, R2c áp dụng cho mọi dịch vụ AI của bên thứ ba, rồi kèm hai ví dụ đối lập: TomTat (có tên, số điện thoại, nhà cung cấp ngoài → R2a;R2c → CAP_2) và SacDien (dữ liệu đã gộp, không mã tài xế → R1 → CAP_1).

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67
- Quá SLA khi phân tầng (%): 0.00
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Sức chứa chỉ xóa tồn đọng, không đổi chu kỳ họp 30 ngày. Quá SLA chung giảm từ 96,67% (6 hồ sơ mỗi phiên) xuống 42,50% rồi đứng yên từ 14 hồ sơ mỗi phiên (chạy thêm 50 và 200 hồ sơ mỗi phiên vẫn 42,50%), vì hồ sơ cấp 1 (SLA 7 ngày) vẫn chờ trung bình 15,88 ngày để đợi phiên sau, quá SLA 76%, riêng CAM quá 57,14%. Phân tầng đạt 0,00% quá SLA vì cấp 1 và cấp 2 không phải chờ Ủy ban, Ủy ban chỉ nhận 18 hồ sơ cấp 3.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00 và 100.00
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00
- Thách thức thật hay đóng dấu, dựa vào số nào: Có dấu hiệu đóng dấu, nhất là nửa sau. Tỷ lệ duyệt tăng lên 100% trong khi số câu hỏi mỗi hồ sơ giảm từ 3,28 còn 0,30. Chỉ 6/40 phát hiện dẫn tới đổi mô hình. Trong 11 lần chấp nhận rủi ro sai thẩm quyền, 8 lần do chủ hệ thống và 3 lần do Trưởng phòng Rủi ro AI chấp nhận thay Ủy ban đối với hệ thống cấp 3. Kết hợp các dấu hiệu này cho thấy phản biện ít dẫn đến thay đổi và cơ chế tách nhiệm vụ vận hành yếu. [Kết quả Câu 3](../../ket-qua/kt3-thach-thuc.md)

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 6, 7, 8, 9, 12, 13
- Lý do ngắn cho từng đoạn: [2] Sổ KHÔNG đầy đủ 100% — A14 và A15 đang chạy production nhưng không có trong sổ; [4] Tỷ lệ duyệt tăng 72%→100% và thời gian giảm 10.93 lần là dấu hiệu đóng dấu, không phải "cải thiện hồ sơ"; [5] 40 phát hiện là đếm hoạt động, không chứng minh thách thức thực chất — chỉ 15% phát hiện dẫn tới đổi mô hình và 57% phát hiện CAO được chấp nhận rủi ro thay vì sửa (kt3); [6] 14 phát hiện CAO không phải "đều đã đóng" — 57% chấp nhận rủi ro (không sửa thực chất) và 1 phát hiện vẫn chưa xử lý; [7] Gộp tự đánh giá rủi ro (EV-TDG) với đánh giá tác động (EV-AIIA) thành một biểu mẫu do chủ hệ thống tự điền là lỗi không phù hợp hay gặp khi đánh giá ISO/IEC 42001 (gộp đánh giá rủi ro với đánh giá tác động) và bỏ mất phần tuyến 2 thách thức; [8] Nhóm Kiểm định báo cáo cho CTO (người quản lý nhóm xây mô hình) là vi phạm độc lập tuyến 2 — mất khả năng thách thức hiệu quả; [9] "Không ghi nhận sự cố" khi kênh báo cáo chưa có không có nghĩa gì — không đo được thì không phải bằng chứng an toàn; [12] Hội đồng Đạo đức AI chưa họp lần nào — thành lập mà không hoạt động là governance theatre điển hình; [13] Sai: sổ đăng ký hiện hành (du-lieu/kiem-toan/so-dang-ky-hien-hanh.csv) ghi chủ hệ thống A05 là Trưởng phòng Quản lý rủi ro, thuộc Giám đốc Rủi ro (tuyến 2), nên có đơn vị tuyến 2 tự sở hữu hệ thống mà mình giám sát.
