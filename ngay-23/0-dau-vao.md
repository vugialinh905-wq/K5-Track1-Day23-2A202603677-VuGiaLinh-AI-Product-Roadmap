# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: P-135 AIP-01 AI Agent Gateway (repo nhóm, nhánh `develop`). Số liệu lấy từ `eval/results/` và `docs/g1/PRD.md` của repo đó. Mốc tính ngày 30/60/90: bắt đầu 10/12/2026 (giả định của tôi).

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Không có file CS9. Có số chi phí thật theo USD: cổng F05 của policy_v23 ghi router 0,03076 USD và Fixed-GPT-5.4 0,0645275 USD trên 20 ca (PRD G1 mục 2) | Dùng số này cho mục B của file 2. Phần chưa đo (hạ tầng mỗi request, giờ người duyệt) là ước lượng, ghi rõ; đo thật là việc 6 ở tầng Bây giờ |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | docs/g1/Brief.md, docs/g1/PRD.md, specs/001-aip-01-gateway/feature-map.md (năm tính năng F01 đến F05). Chưa có ghi chép phỏng vấn người dùng | Nguồn danh sách việc ở file 1. Phỏng vấn AI Engineer thật chưa có: ghi vào việc 2 để thu thập |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | eval/results/heldout-final-published/.../REPORT.md: held-out 116 ca tự chấm, 1.298 lượt gọi, 2 lượt thiếu usage; tổng chi phí chương trình eval 3,36 USD đã quyết toán | Căn cứ chấm Tự tin, cổng Mức 1 và việc 1, 2, 3 |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | Clean v2: 350 ca dev, 278 ca chấm tự động. Pilot: 200 ca mỗi app (160 dev, 40 held-out). Cổng G-Core: chất lượng không thấp hơn Fixed-strong quá 5 điểm phần trăm, chi phí tối đa 70% | Cổng đánh giá ở file 2. Chưa đủ: bộ held-out tự chấm mới 116 ca nên khoảng tin cậy còn rộng, thành việc 2 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Có cơ chế trong code (che PII trước mọi lượt gọi provider, cờ egress theo app, kiểm tra prompt injection) và có unit test cho che PII (tests/test_services/test_guardrail.py) cùng bộ eval/datasets/safety_bipia_v1, nhưng chưa thấy bộ ca gắn nhãn đo tỷ lệ rò PII hay phân loại rủi ro theo luật | Thành việc 4 (bộ ca PII và phân loại rủi ro), phải xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Có | Dashboard F04 (metrics, trace, cảnh báo chi phí và độ trễ) đã có trong sản phẩm. Luật 30/60/90 chưa có | Dùng dashboard làm nguồn chỉ số cho file 4; luật 30/60/90 viết mới ở file 4 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số request mỗi tuần được Gateway định tuyến đúng (câu trả lời đạt chuẩn chấm) mà chi phí không quá 70% so với luôn dùng model mạnh nhất.
- Chỉ số đầu vào 1: tỷ lệ câu trả lời đúng của chính sách định tuyến trên bộ held-out (hiện 105/116 = 90,5% với Fixed-Luna, 109/116 = 94,0% với Fixed-GPT-5.4).
- Chỉ số đầu vào 2: chi phí mỗi request so với Fixed-GPT-5.4, gồm cả lượt classifier và fallback (hiện 3,8% với Fixed-Luna, 55,7% với router Luna v4, 101,2% với classifier production).
- Chỉ số đầu vào 3: tỷ lệ request phải fallback (hiện 51,7%, tức 60/116, với classifier production) và tỷ lệ lượt gọi thiếu usage (hiện 2/116 ca).
