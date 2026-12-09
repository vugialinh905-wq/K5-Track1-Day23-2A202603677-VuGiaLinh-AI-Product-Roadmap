# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 (09/01/2027) | Bộ held-out ≥ 300 ca đã khóa hash, 0 ca trùng lineage; thiếu usage < 0,5% trên 1.000 request thử | Đi tiếp, hoặc lùi hạn việc 2 và việc 5 | Platform Admin |
| Ngày 60 (08/02/2027) | Khoảng tin cậy 95% của chênh lệch Luna so với GPT-5.4 rộng ≤ 10 điểm phần trăm; 0 ca rò PII trên 300 ca; fallback < 20% | Cho chạy lượt đánh giá cổng Mức 1, hoặc sửa classifier thêm | Platform Admin và AI Engineer |
| Ngày 90 (10/03/2027) | G-Core đạt trên held-out mới: chất lượng ≥ Fixed-strong trừ 5 điểm phần trăm, chi phí ≤ 70%, 0 vi phạm an toàn | Đi tiếp lên Mức 1, sửa, đổi hướng hoặc dừng theo điều kiện dừng ở file 3 | Platform Admin |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại held-out cố định trên model mới; chất lượng và chi phí so với số hiện tại | Giữ, thay model trong catalog, hoặc lùi mức; khóa lại ứng viên và ngân sách vì revision đổi thì bằng chứng cũ không còn giá trị | AI Engineer đề xuất, Platform Admin duyệt |
| Giá mô hình thay đổi | Tính lại chi phí mỗi việc và biên theo mức; chi phí router so với 70% Fixed-strong | Đổi model mặc định, hoặc dời lên hay lùi mức | Platform Admin |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | So tính năng định tuyến có sẵn của nhà cung cấp với G-Core trên held-out của mình | Chuyển việc sang Mua hoặc bỏ | Platform Admin |
| Quy định mới hoặc hạn tuân thủ | Bộ ca PII còn đạt 0 ca rò không; ghi hạn tuân thủ thành mốc cứng | Thêm kiểm soát và bằng chứng, hoặc chặn egress cho app chưa đạt | Platform Admin và người phụ trách tuân thủ |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Chất lượng giảm mà không ai phát hiện: bộ held-out nhỏ, khoảng tin cậy rộng, và judge rubric chưa đáng tin (κ Cohen 0,49) nên chọn nhầm model rẻ | Việc tầng Bây giờ | Việc 2 ở dòng 1 và cổng ở dòng 5 tầng Bây giờ, rà soát ngày 60 |
| 2 | Rò dữ liệu cá nhân ra provider ngoài qua một đường gọi bị bỏ sót (classifier, fallback hoặc eval live) | Điều kiện dừng | Dòng 8 tầng Bây giờ (1 ca rò PII thì không lên Mức 1) và việc 4 |
| 3 | Điều tôi lo nhất: nhà cung cấp đổi model, revision hoặc giá, hoặc quota chặn (đã gặp 429 và đổi revision ba model làm bằng chứng cũ hết hiệu lực) | Rủi ro theo dõi | Hai dòng rà soát theo sự kiện: có mô hình mới và giá thay đổi |
