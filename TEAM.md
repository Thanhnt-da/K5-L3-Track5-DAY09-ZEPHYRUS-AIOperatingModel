# TEAM · Track 5 · Day 09

- **Tên nhóm**: ZEPHYRUS
- **Lớp**: E305
- **Nhóm đọc chéo sổ đăng ký AI của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 9 và capstone vào cột Phân công.

| STT | Tên GitHub           | Họ và tên           | MSSV        | Phân công |
| --: | -------------------- | ------------------- | ----------- | --------- |
|   1 | thanhnt-da           | Nguyễn Trường Thành | 2A202603512 | Trưởng nhóm, tích hợp và nộp bài (#1). Lab 9: chu trình 1 ba tuyến (`ba-tuyen.csv`), ghi chép `lab-9.md`, chạy `labkit`. Capstone: mục "Bộ máy quản trị AI" trong Charter. Phần B: câu 5 governance theatre, câu 6 commit và push |
|   2 | aialphaproduct       | Lưu Thanh Mỹ        | 2A202603532 | Chính sách và sàng lọc cấm (#2). Lab 9: chu trình 2 sử dụng bị cấm (`cam-su-dung.md`), bước 1 cột `cam`. Capstone: `chinh-sach-ai.md`. Phần B: câu 4 sổ và production (`kt4`) |
|   3 | hann1holic           | Lê Huy Anh          | 2A202603786 | Ủy ban và đánh giá tác động (#3). Lab 9: chu trình 3 hồ sơ DriverFast v2 (`hoi-dong.md`), bước 5 đánh giá tác động BonusFit. Capstone: `danh-gia-tac-dong.md` cho hệ thống rủi ro cao nhất. Phần B: câu 3 thách thức (`kt3`) |
|   4 | dungtran16042003-afk | Nguyễn Tấn Dũng     | 2A202603734 | Phân cấp và sổ đăng ký (#4). Lab 9: bước 2–4 (`cap`, `quy_tac`, người phê duyệt, bằng chứng, chủ sở hữu, thẩm định lại). Capstone: `so-dang-ky-ai.csv`. Phần B: câu 1 đồng thuận (`kt1`), câu 2 hàng chờ (`kt2`) |

## Vai trong ba chu trình và Lab 9

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to phiếu, hồ sơ, đối chiếu quy tắc phân cấp, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-09/lab-9.md`).

Nhóm có bốn người nên thêm vai thứ tư, **Người soát** (đọc lại bài, đối chiếu `RUBRIC.md` trước khi chuyển phần).

| Phần | Người gõ | Người đọc | Người chạy | Người soát |
|---|---|---|---|---|
| Chu trình 1 · Ba tuyến | @thanhnt-da | @aialphaproduct | @hann1holic | @dungtran16042003-afk |
| Chu trình 2 · Chính sách và tiếp nhận | @aialphaproduct | @hann1holic | @dungtran16042003-afk | @thanhnt-da |
| Chu trình 3 · Ủy ban quyết định | @hann1holic | @dungtran16042003-afk | @thanhnt-da | @aialphaproduct |
| Lab 9 | @dungtran16042003-afk | @thanhnt-da | @aialphaproduct | @hann1holic |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @thanhnt-da

- Việc đã làm: Trưởng nhóm và người tích hợp. Chia việc thành bốn issue và bảng vai xoay; làm chu trình 1 (`ba-tuyen.csv`) và chọn giữ ba mục cấm riêng của CaseCo ở chu trình 2 thay vì chép lại CM1–CM5 (bản nháp có trợ lý AI, đã ghi nguồn trong `lab-9.md`). Gộp PR #5 và PR #6, chọn bản cho từng file xung đột, rồi sửa các chỗ lệch nhau giữa các file: chủ hệ thống A05 từ tuyến 2 sang Giám đốc Vận hành tài xế, mục cấm trong chính sách và Charter cho khớp chu trình 2, và thêm kế hoạch kiểm định độc lập cho A05, A08, A11.
- Điều học được: Máy kiểm báo "Sẵn sàng nộp" không có nghĩa là các file nói cùng một điều. Chính sách, Charter và sổ đăng ký từng ghi ba mục cấm khác nhau và hai chủ hệ thống khác nhau cho A05 mà vẫn qua script, chỉ đọc chéo mới thấy. Tách nhiệm vụ cũng vậy: chủ hệ thống A05 nằm ở tuyến 2 thì không ai ở tuyến 2 còn đứng ngoài để thách thức nó.
### @hann1holic

- Việc đã làm: Ghi biên bản trả lại hồ sơ DriverFast v2, chỉ rõ bằng chứng cần bổ sung và người phụ trách trước khi trình lại Ủy ban.
- Điều học được: AUC 0,81 do nhóm phát triển báo cáo chưa cho Ủy ban biết mô hình sẽ từ chối nhầm bao nhiêu ứng viên ở ngưỡng 0,2 tại Ba Lan. Để ra quyết định, Ủy ban cần kiểm định độc lập đúng ngưỡng và đúng nhóm ứng viên sẽ chịu tác động.
### @aialphaproduct

- Việc đã làm: Điền toàn bộ Lab 9 phần A — cam-su-dung.md (3 mục cấm cụ thể: suy luận cảm xúc từ giọng nói/CM1, biến thay thế dân tộc/CM2, dữ liệu ngoài CaseCo/CM3), hoi-dong.md (TRA_LAI DriverFast v2, chỉ ra 5 bằng chứng còn thiếu), tiep-nhan.csv bước 1 cột cam (T4 GiongNoi=CO/TU_CHOI), chinh-sach-ai.md (9 mục đầy đủ). Phần B câu 4: chạy kt4_so_dang_ky.py, phát hiện A14/A15 ngoài sổ, A03/A08/A13 quá hạn, A05/A06/A11 lệch phiên bản, sổ còn đúng 33.33%; điền tra-loi.md câu 4 và cả câu 1–3, 5 từ kết quả kt1–kt3. Labkit và labkit --capstone pass xanh.
- Điều học được: "Không ghi nhận sự cố" khi chưa có kênh báo cáo không phải bằng chứng an toàn — đó là governance theatre. Sổ đăng ký chỉ có giá trị khi được cập nhật liên tục: 2 hệ thống chạy production ngoài sổ (A14, A15) nghĩa là Ủy ban quản trị một danh sách không còn khớp thực tế, mọi phê duyệt và thẩm định lại đều dựa trên dữ liệu sai.
### @dungtran16042003-afk

- Việc đã làm: Rà lại và sửa phần phân cấp, phê duyệt và sổ đăng ký (Lab 9 bước 2 đến 4, capstone) theo quy-tac-phan-cap.md: thêm R3a cho BonusFit, R3c cho GiongNoi; xếp lại A01, A03 từ CAP_1 sang CAP_2 vì có dữ liệu cá nhân và khách thấy kết quả; bổ sung R3a, R3b, R2c còn thiếu cho A05, A06, A08, A11; bỏ các tháng kiểm định không có nguồn (ghi CHUA); đổi chủ hệ thống A05 từ tuyến 2 sang tuyến 1. Chạy kt1, kt2 và viết lại phần giải thích của câu 1, câu 2 trong tra-loi.md theo số trong ket-qua/.
- Điều học được: Máy chỉ kiểm hình thức nên một sổ có thể xanh mà vẫn sai: thiếu một quy tắc R3 hay xếp nhầm cấp thì chỉ người đọc đối chiếu với quy tắc mới thấy. Số liệu kt1, kt2 cho thấy cấp phân tầng giúp Ủy ban nhẹ hơn nhiều so với một cửa (0% so với 96,67% quá SLA), và thêm sức chứa không thay được việc đổi chu kỳ.

