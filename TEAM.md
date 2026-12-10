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

- Việc đã làm:
- Điều học được:
### @hann1holic

- Việc đã làm:
- Điều học được:
### @aialphaproduct

- Việc đã làm: Điền toàn bộ Lab 9 phần A — ba-tuyen.csv (7 vai vào đúng tuyến), cam-su-dung.md (3 mục cấm cụ thể cho CaseCo), hoi-dong.md (TRA_LAI DriverFast v2, chỉ ra 5 bằng chứng còn thiếu), tiep-nhan.csv (4 đề xuất: BonusFit CAP_3, TomTat CAP_2, SacDien CAP_1, GiongNoi CAM/TU_CHOI), danh-gia-tac-dong.md cho BonusFit (3 tác hại, 3 biện pháp, CHAP_NHAN_CO_DIEU_KIEN), lab-9.md (3 câu ghi chép). Điền capstone: so-dang-ky-ai.csv (7 hệ thống, cấp 1–3), chinh-sach-ai.md (9 mục), mục Bộ máy quản trị AI trong charter-v0.md. Cả labkit và labkit --capstone pass xanh.
- Điều học được: Trả lại hồ sơ là quyết định hợp lệ — DriverFast v2 thiếu kiểm định độc lập thực sự (nhóm xây viết báo cáo kiểm định của chính mình là vi phạm tách nhiệm vụ). Phân cấp cắt giảm tải cho Ủy ban: nếu không có quy tắc R3b, BonusFit sẽ trôi vào CAP_2 và Ủy ban không bao giờ thấy nó dù nó ảnh hưởng đến thu nhập 42.000 tài xế.
### @dungtran16042003-afk

- Việc đã làm: Rà lại và sửa phần phân cấp, phê duyệt và sổ đăng ký (Lab 9 bước 2 đến 4, capstone) theo quy-tac-phan-cap.md: thêm R3a cho BonusFit, R3c cho GiongNoi; xếp lại A01, A03 từ CAP_1 sang CAP_2 vì có dữ liệu cá nhân và khách thấy kết quả; bổ sung R3a, R3b, R2c còn thiếu cho A05, A06, A08, A11; bỏ các tháng kiểm định không có nguồn (ghi CHUA); đổi chủ hệ thống A05 từ tuyến 2 sang tuyến 1. Chạy kt1, kt2 và viết lại phần giải thích của câu 1, câu 2 trong tra-loi.md theo số trong ket-qua/.
- Điều học được: Máy chỉ kiểm hình thức nên một sổ có thể xanh mà vẫn sai: thiếu một quy tắc R3 hay xếp nhầm cấp thì chỉ người đọc đối chiếu với quy tắc mới thấy. Số liệu kt1, kt2 cho thấy cấp phân tầng giúp Ủy ban nhẹ hơn nhiều so với một cửa (0% so với 96,67% quá SLA), và thêm sức chứa không thay được việc đổi chu kỳ.

