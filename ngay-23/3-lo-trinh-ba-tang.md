# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Khóa held-out từ 300 ca (việc 2), đặt Fixed-Luna hoặc router làm mặc định cho app thử (việc 1), sửa classifier (việc 3), bộ ca PII (việc 4), ghi đủ usage (việc 5) | Policy Advisor với bước duyệt của Admin (việc 6); đánh giá Dynamic Jev (việc 7) | Thí nghiệm A/B live và tự soạn policy; thêm provider thứ hai cho dự phòng |
| 2. Giả thuyết | Ta tin rằng model rẻ làm mặc định giảm chi phí còn khoảng 4% mà chất lượng giữ trong 5 điểm phần trăm so với model mạnh | Ta tin rằng Advisor và Jev giúp Admin chỉnh policy nhanh hơn mà không giảm chất lượng | Ta tin rằng policy tự tối ưu giữ G-Core ổn định khi model và giá thay đổi |
| 3. Chỉ số và ngưỡng | Held-out mới ≥ 300 ca: chất lượng ≥ Fixed-strong trừ 5 điểm phần trăm, chi phí ≤ 70%, thiếu usage < 0,5%, fallback < 20% | ≥ 60% đề xuất Advisor được duyệt không sửa trên ≥ 20 đề xuất; Jev đạt G-Core trên held-out nội bộ | Chất lượng không kém nhóm đối chứng quá 3 điểm phần trăm trong 4 tuần liên tiếp |
| 4. Mức tự động | Từ Mức 0 lên Mức 1 cho app thử, chuẩn bị điều kiện Mức 2 | Từ Mức 1 lên Mức 2 nếu qua cổng | Mức 2 lên Mức 3 nếu qua cổng |
| 5. Cổng đánh giá | Cổng Mức 1: held-out ≥ 300 ca, G-Core đạt, 0 vi phạm an toàn, Platform Admin xác nhận | Cổng Mức 2: 1.000 request không lỗi nghiêm trọng, fallback < 20%, 0 rò PII trên 300 ca | Cổng Mức 3: ≥ 3.000 request, lỗi thật < 0,1%, A/B live 4 tuần |
| 6. Điều kiện cần | Dữ liệu: bộ held-out khóa hash; hạ tầng: usage đầy đủ, PostgreSQL và Redis; tuân thủ: bộ PII, phân loại rủi ro; con người: Admin đọc được báo cáo F05 | Cảnh báo F04 bật; người trực ca và quyền tắt auto; dữ liệu metrics đủ nhiều tuần cho Advisor | Thí nghiệm A/B được duyệt; đường lùi bằng khôi phục policy; kế hoạch giữ kỹ năng duyệt |
| 7. Căn cứ kinh tế | Router 0,001538 USD so với Fixed-GPT-5.4 0,003226 USD mỗi ca (policy_v23, 20 ca); biên 9% ở Mức 2 và 33% ở Mức 3 (bảng C, số ước lượng); Fixed-Luna 3,8% phí ở lượt 1 | Chưa có số đo cho Advisor và Jev; ghi ước lượng khi có dữ liệu | Chưa có số; phụ thuộc giá model lúc đó |
| 8. Điều kiện dừng | NẾU đến 10/03/2027 cận dưới khoảng tin cậy 95% của chênh lệch chất lượng so với Fixed-strong thấp hơn −5 điểm phần trăm, hoặc chi phí > 70% Fixed-strong, hoặc có 1 ca rò PII, THÌ không lên Mức 1 và giữ model mạnh cố định cho app đó | NẾU đến 10/06/2027 Advisor được duyệt < 30% đề xuất hoặc Jev không đạt G-Core, THÌ dừng việc 6 và 7, chuyển sang quy trình chỉnh policy thủ công | Bỏ hoặc đổi hướng nếu nhà cung cấp mô hình ra tính năng định tuyến có sẵn đạt G-Core với chi phí thấp hơn |

- Ngày giao của tầng Bây giờ: 10/03/2027 (ngày 90 tính từ 10/12/2026); các mốc giữa chừng 09/01/2027 và 08/02/2027
- Ngày ra quyết định của tầng Tiếp theo: 10/06/2027
