# Ghi chép Lab 9

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng ví dụ từ `ngay-09/tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`.

## Ba câu

- Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết: BonusFit (T1) là đề xuất gây tranh luận nhất — một số thành viên ban đầu xếp CAP_2 vì chỉ thấy dữ liệu cá nhân (R2a) và tương tác tài xế (R2b). Quy tắc R3b giải quyết: hệ thống ra quyết định về thu nhập hàng tuần của từng tài xế cụ thể, nên phải lên CAP_3 bất kể thị trường. TomTat (T2) cũng được thảo luận — nhân viên tự quyết sau khi đọc tóm tắt nên không khớp R3b, giữ ở CAP_2.

- Nếu Ủy ban Quản trị AI chỉ có 30 phút mỗi tháng, sổ đăng ký và quy tắc phân cấp giúp Ủy ban thế nào: Quy tắc phân cấp lọc trước — SacDien (T3, CAP_1) và TomTat (CAP_2) không lên Ủy ban, chỉ BonusFit (CAP_3) mới cần 30 phút đó. Sổ đăng ký cho Ủy ban thấy ngay có đủ bằng chứng chưa (EV-KD, EV-AIIA, EV-PC) thay vì đọc lại hồ sơ từ đầu — tương tự cách Ủy ban xử lý DriverFast v2 khi trả lại vì thiếu kiểm định độc lập và ý kiến Pháp chế.

- Với BonusFit, bằng chứng nào khó có nhất, và vì sao: EV-KD (báo cáo kiểm định độc lập) khó có nhất vì Nhóm Kiểm định phải xem xét một mô hình cá nhân hóa trên 42.000 tài xế — họ cần đủ dữ liệu kiểm định đại diện cho cả Việt Nam và Ba Lan, trong khi hiện chưa có dữ liệu tài xế Ba Lan. Nếu kiểm định chỉ trên dữ liệu Việt Nam rồi triển khai Ba Lan, báo cáo kiểm định sẽ không phủ được phạm vi thực tế, và Ủy ban sẽ phải trả lại như đã làm với DriverFast v2.

## Nguồn đã kiểm lại

- Chu trình 1 (`ngay-09/ba-tuyen.csv`): bản nháp do trợ lý AI (Claude) soạn, @thanhnt-da đọc lại và duyệt trước khi commit. Đã đối chiếu: tuyến của từng vai với bảng ba tuyến trong `du-lieu/tom-tat-bo-may-va-mrm.md` (mục 1); việc từng vai làm với `du-lieu/vai-tro.csv`; mã `bao_cao_cho` với `du-lieu/to-chuc.csv`. `scripts/kiem_ba_tuyen.py` không còn lỗi. Chỗ là phán đoán của nhóm: V6 báo cáo cho `UB_KT` vì `to-chuc.csv` không ghi trực tiếp người quản lý Kiểm toán nội bộ, chỉ ghi Ủy ban Kiểm toán "giám sát kiểm toán nội bộ".
- Chu trình 2 (`ngay-09/cam-su-dung.md`): ba mục cấm do trợ lý AI (Claude) soạn nháp, @thanhnt-da đọc lại và duyệt; sau đó so với bản của @aialphaproduct, nhóm giữ bản này và thêm mã bằng chứng vào phần "Kiểm bằng cách". Đã đối chiếu: cách viết mục cấm với `du-lieu/khung-chinh-sach-ai.md`; các mục không trùng CM1–CM5 trong `du-lieu/quy-tac-phan-cap.md`; mã EV-HS, EV-DS, EV-KD, EV-CN, EV-GS với `du-lieu/bang-chung.csv`; hệ thống SafeScore, DriverFast với `capstone/khung-ai/danh-muc-ai.csv`. `scripts/kiem_cam.py` không còn lỗi. Câu hỏi về căn cứ pháp lý của việc dùng dữ liệu vị trí để cho Pháp chế và DPO, không tự kết luận.
- Chu trình 3 (`ngay-09/hoi-dong.md`): quyết định TRA_LAI do @aialphaproduct viết; trợ lý AI (Claude) gợi ý thêm EV-CB (chưa xét theo tuổi), EV-DS (chưa có hồ sơ Ba Lan), EV-DPIA (viết cho v1) và điều kiện (5), @thanhnt-da duyệt. Đã đối chiếu từng mã với bảng bằng chứng trong `du-lieu/ho-so-hoi-dong.md`. `scripts/kiem_hoi_dong.py` không còn lỗi.
- `du-lieu/quy-tac-phan-cap.md`: Bước 2 phân cấp, quy tắc R3b, R2a, R2b, R2c, R1, R0
- `du-lieu/bang-chung.csv`: Mã bằng chứng EV-HS, EV-KD, EV-AIIA, EV-PC, EV-DPIA, EV-NCC
- `du-lieu/nguoi-phe-duyet.csv`: Mã UB_AI, DPO, RR_AI, CHU_HT
- `du-lieu/ho-so-hoi-dong.md`: Hồ sơ DriverFast v2 và bằng chứng còn thiếu
