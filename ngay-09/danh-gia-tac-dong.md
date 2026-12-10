# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Đánh giá trước triển khai theo phiếu tiếp nhận T1. Mức khả năng là ước lượng ban đầu cần kiểm chứng trong thử nghiệm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: Dự báo độ nhạy với tiền thưởng của từng tài xế từ lịch sử chuyến, thu nhập theo tuần, giờ trực tuyến và tỷ lệ nhận cuốc. Dùng dự báo để đặt số chuyến mục tiêu và mức thưởng tuần cho từng người.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng gửi mục tiêu thẳng vào app tài xế mỗi thứ Hai. Phiếu T1 chưa có bước duyệt từng mức.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế tại Việt Nam, cộng thêm tài xế ở Ba Lan khi mở dịch vụ (chưa có số lượng). Cần xem riêng tài xế bán thời gian, người chạy ở khu vực ít cuốc và người có ít lịch sử chuyến. Hành khách và người đi đường cũng có thể chịu rủi ro nếu tài xế kéo dài giờ lái để đạt thưởng.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Phần SafeScore ghi luồng từ app tới kho tài xế và chặng từ kho tới bộ phận thưởng, có trường thu nhập tuần. Dùng lại sơ đồ làm điểm xuất phát, cùng cách rà căn cứ theo từng mục đích, giảm trường thu thập, giới hạn lưu giữ và cho tài xế xem, sửa dữ liệu. DPIA cho SafeScore chưa xác nhận căn cứ hay luồng xử lý của BonusFit. Trước thử nghiệm, DPO phải xác nhận nguồn của cả bốn trường T1, mục đích mới, bên nhận, nơi xử lý và thời hạn lưu theo từng thị trường. [DPIA Ngày 6 · FaceCheck và SafeScore](https://github.com/aialphaproduct/K5-L3-Track5-DAY06-MRX-PrivacyLaw/blob/main/ngay-06/dpia.md)
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: Ai mất cơ hội nhận thưởng, mục tiêu có khuyến khích lái quá lâu không, và tài xế có thể yêu cầu sửa mục tiêu hay nhận lại khoản thưởng bị tính sai trong tuần không.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| B1. Mục tiêu quá sức ở khu vực ít cuốc hoặc với người làm bán thời gian làm giảm cơ hội nhận thưởng và thu nhập. | Tài xế ở vùng ít cuốc, tài xế bán thời gian | 3 | 2 | MOT_PHAN |
| B2. Tài xế gần đạt mốc thưởng kéo dài giờ lái hoặc bỏ nghỉ, dẫn tới mệt mỏi và có thể gây tai nạn. | Tài xế, hành khách, người đi đường | 3 | 2 | KHONG |
| B3. Số chuyến hoặc giờ trực tuyến bị ghi sai làm mục tiêu tuần lệch. Tài xế không biết dữ liệu nào cần sửa và có thể mất cơ hội đạt thưởng trước khi tuần kết thúc. | Tài xế có bản ghi thiếu hoặc sai | 2 | 2 | MOT_PHAN |

## 4. Quyền và lợi ích bị chạm tới

- Cơ hội nhận thưởng công bằng, thu nhập, an toàn khi làm việc, quyền riêng tư và khả năng hiểu, phản đối và yêu cầu người xem lại quyết định.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| B1 | Chạy thử mô phỏng với chính sách thưởng hiện hành làm đối chứng. So tỷ lệ đạt thưởng và thu nhập thưởng theo vùng, khung giờ và mức hoạt động tại điều kiện làm việc tương đương. Đặt giới hạn chênh lệch trước thử nghiệm, chuyển mục tiêu vượt giới hạn cho người duyệt và truy trả khoản thiếu khi phát hiện sai. | Giám đốc Vận hành tài xế |
| B2 | Loại mục tiêu cần vượt giờ lái an toàn, giữ nguyên quyền nhận thưởng đã đạt khi tài xế nghỉ và tránh nhắc chạy thêm lúc gần giới hạn. Nếu mục tiêu hoặc thông báo nào khuyến khích vượt giới hạn, dừng ngay đợt thử và quay về chính sách thưởng hiện hành. | Giám đốc Vận hành tài xế |
| B3 | Hiển thị dữ liệu tổng hợp và cách hình thành mục tiêu ngay trong app. Cho yêu cầu xem lại, giữ mức thưởng cũ trong khi xử lý và yêu cầu nhân viên có quyền sửa mục tiêu phản hồi trong hai ngày làm việc, trước khi chốt thưởng tuần. | Giám đốc Chăm sóc khách hàng |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Nhu cầu cuốc thay đổi theo vùng và tuần, nên chênh lệch thu nhập vẫn có thể quay lại sau khi mô hình thay đổi. Truy trả thưởng chỉ bù được tiền đã mất. Thời gian và cơ hội nhận cuốc trong tuần không thể khôi phục đầy đủ.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Trước tiên chạy mô phỏng không ảnh hưởng đến tiền thưởng. Chỉ đưa vào thử nghiệm giới hạn tại Việt Nam nếu Nhóm Kiểm định mô hình ký báo cáo độc lập, DPO duyệt DPIA cập nhật và Ủy ban duyệt ngưỡng công bằng, giới hạn giờ lái, quy trình khiếu nại và phương án quay lui. Giám đốc Vận hành tài xế theo dõi hằng tuần và dừng thử nghiệm nếu vượt ngưỡng đã duyệt. Phải thẩm định lại trước khi mở ở Ba Lan.

Căn cứ tình huống và phương pháp gồm [phiếu tiếp nhận T1](../du-lieu/de-xuat-tiep-nhan.md#t1--bonusfit-mục-tiêu-và-mức-thưởng-tuần-riêng-cho-từng-tài-xế), [tóm tắt đánh giá tác động](../du-lieu/tom-tat-danh-gia-tac-dong.md) và [quy tắc phân cấp](../du-lieu/quy-tac-phan-cap.md).
