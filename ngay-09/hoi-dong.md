# Ủy ban Quản trị AI · DriverFast v2 · chu trình 3

> Đọc `du-lieu/ho-so-hoi-dong.md`. Quyết định là `DUYET`, `TU_CHOI` hoặc `TRA_LAI`. Mã bằng chứng lấy trong `du-lieu/bang-chung.csv`, cách nhau bằng `;`.
> Chạy `python3 scripts/kiem_hoi_dong.py`.

- Quyết định: TRA_LAI
- Bằng chứng còn thiếu: EV-KD; EV-AIIA; EV-CN; EV-GS; EV-PC; EV-DPIA; EV-DS; EV-MC; EV-CB
- Lý do 1: AUC 0,81 do chính nhóm phát triển báo cáo. Datasheet chỉ có 977 hồ sơ ở Việt Nam, nên bộ hồ sơ chưa cho thấy mô hình hoạt động ra sao với ứng viên ở Ba Lan hay tỷ lệ từ chối nhầm ở ngưỡng 0,2. Kiểm định công bằng hiện mới xét giới tính, chưa xét tuổi.
- Lý do 2: v2 dự kiến tự động từ chối khoảng 18% hồ sơ mà không qua nhân viên tuyển dụng và chưa có kênh khiếu nại. Tỷ lệ đảo đề xuất 2% ở v1 không cho biết bao nhiêu hồ sơ điểm thấp bị từ chối nhầm. DPIA v1 chưa bao quát quyết định tự động và phạm vi Ba Lan. Hồ sơ cũng chưa đánh giá tác động tới cơ hội việc làm hoặc quy định ai theo dõi, sửa sai và dừng hệ thống.
- Việc phải làm hoặc điều kiện: Giữ quy trình v1 có người quyết định cuối. Chưa bật từ chối tự động hoặc mở ở Ba Lan. Trưởng phòng Tuyển dụng tài xế tổng hợp hồ sơ và trình lại trước ngày 15/02/2027 (hạn đề xuất để xét trước kế hoạch tháng 3/2027).

| Bằng chứng | Người nộp hoặc xác nhận | Nội dung cần bổ sung |
|---|---|---|
| EV-KD, EV-CB | Nhóm Kiểm định mô hình | Ký báo cáo độc lập. Đo tỷ lệ từ chối nhầm ở ngưỡng 0,2 và so sánh theo thị trường, giới tính và tuổi. Nêu giới hạn nếu dữ liệu từng nhóm chưa đủ. |
| EV-AIIA | Trưởng phòng Tuyển dụng tài xế, có phản biện của Phòng Rủi ro AI | Đánh giá việc loại nhầm ứng viên, chênh lệch cơ hội và khả năng khắc phục sau khiếu nại. |
| EV-CN, EV-GS | Trưởng phòng Tuyển dụng tài xế | Quy định người xem hồ sơ điểm thấp trước khi ra quyết định, quyền đảo quyết định, kênh khiếu nại và thời hạn xử lý. Đặt ngưỡng theo dõi lỗi và chênh lệch theo nhóm, chỉ định người có quyền dừng và quy trình quay lại v1. |
| EV-DPIA | Trưởng phòng Tuyển dụng tài xế, DPO duyệt | Cập nhật luồng dữ liệu, phạm vi Ba Lan và tác động của quyết định từ chối tự động. |
| EV-PC | Pháp chế | Xác nhận các nghĩa vụ của CaseCo khi triển khai ở Ba Lan và các yêu cầu đối với từ chối tự động, thông báo và khiếu nại. |
| EV-DS, EV-MC | Nhóm phát triển | Cập nhật datasheet để làm rõ độ bao phủ của tập dữ liệu theo thị trường. Hoàn thiện model card với phạm vi và giới hạn sử dụng, nhất là ở ngưỡng 0,2. |

Nguồn đã đối chiếu gồm [hồ sơ DriverFast v2](../du-lieu/ho-so-hoi-dong.md), [danh mục bằng chứng](../du-lieu/bang-chung.csv) và [quy tắc phân cấp](../du-lieu/quy-tac-phan-cap.md).
