# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Đặt model rẻ (Fixed-Luna) hoặc router làm mặc định cho `model=auto`, cho AI Engineer của các app | Giảm chi phí request mà chất lượng không thấp hơn Fixed-strong quá 5 điểm phần trăm | Ta tin rằng dùng Fixed-Luna làm mặc định cho app của AI Engineer sẽ giảm chi phí còn khoảng 4% so với Fixed-GPT-5.4 mà chất lượng vẫn trong mức cho phép (lượt 1: 105/116 so với 109/116) | Trên held-out mới từ 300 ca: chất lượng ≥ Fixed-GPT-5.4 trừ 5 điểm phần trăm (cận dưới khoảng tin cậy 95% không thấp hơn −5) và chi phí ≤ 70%; kiểm chứng trước 10/03/2027 |
| 2 | Mở rộng và khóa bộ held-out (việc chìm), cho nhóm F05 và Platform Admin | Đo được chênh lệch chất lượng giữa các chiến lược với khoảng tin cậy đủ hẹp để ra quyết định | Ta tin rằng khóa bộ held-out từ 300 ca có hash và kiểm tra trùng lineage sẽ thu hẹp khoảng tin cậy của chênh lệch Luna so với GPT-5.4 (hiện [−9,5 đến +2,6] điểm phần trăm trên 116 cặp) | Khoảng tin cậy 95% của chênh lệch có độ rộng ≤ 10 điểm phần trăm (hiện 12,1) và 0 ca trùng lineage với dev; hoàn tất trước 08/02/2027 |
| 3 | Giảm tỷ lệ fallback của classifier production (GPT-5.4 nano, prompt v4, ngưỡng 0,70), cho AI Engineer | Classifier không còn làm router đắt hơn đối chứng | Ta tin rằng chỉnh ngưỡng và prompt classifier dựa trên lỗi đã ghi sẽ giảm fallback và đưa tổng chi phí router xuống dưới đối chứng (hiện fallback 51,7% và chi phí 101,2% Fixed-GPT-5.4) | Trên cùng held-out: fallback < 20% và tổng chi phí ≤ 70% Fixed-GPT-5.4 với chất lượng không giảm; trước 10/03/2027 |
| 4 | Bộ ca đo che PII và phân loại rủi ro trước khi gửi ra provider ngoài (việc chìm, tuân thủ), cho Platform Admin | Chứng minh không rò dữ liệu cá nhân ra ngoài, đủ điều kiện lên Mức 2 | Ta tin rằng bộ ít nhất 300 ca có PII gắn nhãn sẽ cho thấy che PII hoạt động trên mọi đường gọi, kể cả classifier và fallback | 0 ca rò PII trên 300 ca, cận trên tỷ lệ rò khoảng 1% theo quy tắc ba; xong trước 08/02/2027 |
| 5 | Đối soát chi phí và usage trên dashboard F04, cho Platform Admin | Chi phí mỗi request luôn có số, không còn lượt chưa đo | Ta tin rằng bắt buộc ghi usage cho mọi lượt gọi kể cả khi classifier trả schema sai sẽ loại bỏ phần chi phí chưa đo (hiện 2 trên 116 ca thiếu usage ở một chiến lược) | Tỷ lệ request thiếu usage < 0,5% trên 1.000 request thử, trước 09/01/2027 |
| 6 | Policy Advisor đề xuất, Platform Admin duyệt rồi kích hoạt riêng (HITL), cho Platform Admin | Giảm thời gian Admin chỉnh policy bằng tay mà không bỏ bước duyệt | Ta tin rằng Advisor đề xuất bản nháp từ metrics của app sẽ được Admin chấp nhận phần lớn mà không cần sửa | ≥ 60% đề xuất được Admin duyệt thành bản nháp không sửa, trên ≥ 20 đề xuất, trước 10/06/2027 |
| 7 | Dynamic Jev smart routing cho `model=auto` (dịch vụ định tuyến bên ngoài), cho AI Engineer | Chọn model và thứ tự dự phòng tốt hơn luật cố định | Ta tin rằng Jev đạt G-Core trên held-out nội bộ như đã đạt trên ba bộ công khai (684 câu, theo docs/ROUTING_BENCHMARK.md) | Trên held-out nội bộ từ 300 ca: chất lượng ≥ Fixed-strong trừ 5 điểm phần trăm, chi phí gồm phí Jev ≤ 70%; quyết định ngày 10/06/2027 |
| 8 | Chat Advisor hỏi đáp về policy bằng ngôn ngữ tự nhiên, cho AI Engineer | Rút ngắn thời gian tìm hiểu vì sao request đi tuyến nào | Ta tin rằng hỏi đáp tự nhiên giúp Engineer tự tra nguyên nhân định tuyến mà không cần hỏi Admin | ≥ 70% câu hỏi được Engineer đánh giá là đã trả lời, trên ≥ 50 câu, xem lại ngày 10/03/2027 |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 2 | 0,8 | 0,7 | 0,5 | 6,56 | 1 | Tự làm | Tác động lên mọi app và đã có số đo thật; bị trừ vì bộ held-out chưa đủ 200 ca độc lập. Chính sách định tuyến gắn với policy và dữ liệu riêng nên nuốt ở mức vừa |
| 2 | 5 | 4 | 0,8 | 3 | 0,8 | 0,6 | 0,2 | 4,08 | 2 | Tự làm | Việc chìm nhưng là điều kiện của việc 1 và 7; không ai bán sẵn bộ đề cho dữ liệu của mình |
| 3 | 4 | 3 | 0,8 | 3 | 0,8 | 0,7 | 0,5 | 2,10 | 5 | Tự làm | Classifier production hiện làm router đắt hơn đối chứng (101,2%); sửa trước khi mở rộng tự động |
| 4 | 5 | 5 | 0,5 | 2 | 0,6 | 0,3 | 0,3 | 3,85 | 3 | Tự làm | Hạn cứng về tuân thủ: phải xong trước Mức 2 nên đẩy lên dù điểm không cao nhất. Tự tin 0,5 vì chưa có bộ ca đo |
| 5 | 4 | 3 | 0,8 | 2 | 0,8 | 0,7 | 0,2 | 3,78 | 4 | Tự làm | Chi phí chưa đo làm sai kết luận G-Core; sửa nhanh, công sức thấp |
| 6 | 3 | 3 | 0,5 | 3 | 0,6 | 0,5 | 0,4 | 0,93 | 7 | Chờ | Cần dữ liệu metrics đủ lâu và việc 2 xong trước. Xem lại 10/03/2027 |
| 7 | 4 | 4 | 0,5 | 4 | 0,6 | 0,6 | 0,7 | 1,04 | 6 | Mua | Dịch vụ định tuyến bên ngoài, rủi ro bị nuốt cao; chỉ dùng nếu đạt G-Core trên held-out nội bộ. Quyết định 10/06/2027 |
| 8 | 2 | 2 | 0,5 | 2 | 0,6 | 0,3 | 0,8 | 0,44 | 8 | Chờ | Mô hình nền đã trả lời tốt câu hỏi dạng này; xem lại 10/03/2027 |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Tôi chọn việc này vì nó tiết kiệm chi phí cho mọi app: Fixed-Luna chỉ tốn 3,8% phí so với model mạnh và đã có số đo thật trên held-out. Điểm bị trừ ở sẵn sàng đánh giá (0,7) vì bộ held-out mới có 116 ca, nên việc 2 đứng ngay sau và là điều kiện của cổng.
