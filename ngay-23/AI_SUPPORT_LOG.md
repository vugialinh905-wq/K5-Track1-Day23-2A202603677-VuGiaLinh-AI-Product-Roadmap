# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Gom số liệu đầu vào (NV0) | Claude Code đọc repo P-135 (eval/handoff, PRD G1, báo cáo held-out) và chép các số vào file 0 | Chọn P-135 làm sản phẩm; cần đối chiếu từng số với báo cáo gốc | Số được lấy từ eval/results/heldout-final-published/.../REPORT.md và docs/g1/PRD.md; chưa có file CS9 nên ghi `Chưa` |
| Giả thuyết và chấm điểm (NV1, NV2) | Claude soạn 8 việc, giả thuyết, ngưỡng và các hệ số chấm, gồm cả Rủi ro bị nuốt | Cần xem lại các hệ số, nhất là Tự tin và Rủi ro bị nuốt, vì đó là phán đoán không có số đo | Điểm và hạng do scripts/tinh_diem.py tính, không gõ tay; thứ hạng khớp lập luận ở dòng cuối file 1 |
| Mức tự động và chi phí (NV3) | Claude soạn 4 mức, cổng và số đầu vào mục B | Cần xác nhận hạ tầng 10 đ, 1 phút duyệt, 80.000 đ mỗi giờ và tỷ giá 26.000 đ mỗi USD, vốn là ước lượng | Chi phí mô hình và giá trị mỗi việc suy ra từ số của policy_v23; script cảnh báo biên lỗ ở Mức 0 và 1 và kết luận đã ghi đúng điều đó thay vì chỉnh số cho đẹp |
| Lộ trình, rà soát, khám nghiệm trước (NV4) | Claude soạn bảng ba tầng, điều kiện dừng và lịch rà soát | Cần chốt ngày bắt đầu 10/12/2026 và người đóng các vai trò | Các ngày 30/60/90 tính từ 10/12/2026; điều kiện dừng dùng đúng ngưỡng G-Core của PRD |
| Slide và trả lời hai câu hỏi (NV5) | Claude viết 5 ô, dựng slide HTML và xuất PDF bằng Edge | Cần đọc lại và nói bằng lời của mình | Đếm chữ từng ô (≤ 59); số khớp file 1 đến 4 |
| Viết lại các đoạn lập luận | Claude hỏi tôi 4 câu trắc nghiệm rồi viết lại 3 đoạn theo lựa chọn của tôi (lý do hạng 1, kết luận bảng C, lo nhất ở khám nghiệm trước) | Tôi chọn hướng: tiết kiệm chi phí cho mọi app, công cụ nội bộ nên chấp nhận biên thấp, giữ model mạnh cố định nếu sai, lo nhất là nhà cung cấp đổi model hoặc giá | Lựa chọn là của tôi nhưng câu chữ vẫn do Claude viết; tôi sẽ tự đọc lại |

Lưu ý: bài này do AI soạn gần như toàn bộ theo yêu cầu điền bài; tôi chưa sửa tay nên cần tự đọc lại trước khi nộp.
