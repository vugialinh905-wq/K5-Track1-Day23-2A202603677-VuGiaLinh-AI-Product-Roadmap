# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Quyết định ngày 10/03/2027: cho Gateway P-135 tự chọn model cho app thử (Mức 1) nếu held-out mới ≥ 300 ca cho chất lượng không thấp hơn model mạnh quá 5 điểm phần trăm và chi phí ≤ 70%. Lượt 1 Fixed-Luna đã đạt 105/116 với 3,8% chi phí; lượt 2 mọi router trượt, nên cần thêm bằng chứng. |
| 2. Ba việc chính | Bây giờ: khóa held-out ≥ 300 ca, sửa classifier (fallback 51,7% xuống < 20%), bộ ca PII. Tiếp theo: Policy Advisor có Admin duyệt và đánh giá Jev. Sau này: A/B live và policy tự soạn, không hứa ngày. |
| 3. Cần gì | Hai kỹ sư trong 3 tháng; ngân sách gọi model nhỏ (cả chương trình eval hiện tốn 3,36 USD đã quyết toán, tôi ước lượng cần thêm vài USD cho held-out mới); dữ liệu: bộ PII gắn nhãn; giờ Platform Admin để duyệt cổng và một người phụ trách tuân thủ. |
| 4. Rủi ro lớn nhất | Chọn nhầm model rẻ vì bộ held-out nhỏ: khoảng tin cậy chênh lệch Luna so với GPT-5.4 hiện [−9,5 đến +2,6] điểm phần trăm trên 116 cặp, chưa loại trừ mức thấp hơn 5. Kiểm chứng sớm: khóa 300 ca trước ngày 30 và đo lại khoảng tin cậy. |
| 5. Khi nào xem lại | Ngày 30 (09/01/2027): bộ đề khóa xong. Ngày 60 (08/02/2027): khoảng tin cậy ≤ 10 điểm, 0 ca rò PII. Ngày 90 (10/03/2027): quyết định Mức 1. Ngoài ra xem lại ngay khi có model mới, model bị báo ngừng, giá đổi hoặc quy định mới. |

## B · Slide

- Link hoặc file slide: [Slide](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ giao ngày 10/03/2027, với mốc giữa chừng 09/01 và 08/02/2027. Tầng Tiếp theo: ngày ra quyết định 10/06/2027, chưa hứa ngày giao. Tầng Sau này chỉ có điều kiện: xem lại khi Mức 2 chạy ổn định và nhà cung cấp chưa ra định tuyến có sẵn đạt cùng chuẩn. |
| Nếu sai thì sao? | Nếu đến 10/03/2027 cận dưới khoảng tin cậy thấp hơn −5 điểm phần trăm, hoặc chi phí > 70%, hoặc có 1 ca rò PII, thì không lên Mức 1 và giữ model mạnh cố định. Báo trước ở ngày 60. Mức lỗ tối đa là chi phí chạy thử và công của hai kỹ sư trong 3 tháng; app đang chạy không bị ảnh hưởng vì vẫn dùng model cố định. |
