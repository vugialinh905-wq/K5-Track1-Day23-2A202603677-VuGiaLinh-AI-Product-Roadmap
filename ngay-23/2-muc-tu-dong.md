# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính được thiết kế mức tự động: **việc 1** ở [danh sách việc](1-danh-sach-viec.md), tức Gateway tự chọn model cho request `model=auto`. Một "việc" là một request đi qua Gateway.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng. Ở sản phẩm này, "duyệt" là Engineer hoặc Admin xem trace của một mẫu request, và Admin xác nhận mỗi lần kích hoạt policy (bất biến của dự án: kích hoạt production luôn cần Platform Admin).

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Router chỉ đề xuất model và lý do trong Playground và Advisor, không tự gọi | Engineer chọn model cố định cho app và tự chịu kết quả | Không cần: điểm xuất phát | Gateway key và app scope hoạt động; trace ghi đủ để xem lại | 100% | AI Engineer của app |
| Mức 1 · Hỗ trợ có duyệt | Tự chọn model cho nhóm request dễ đã qua cổng (easy), còn lại giữ model mạnh cố định | Admin kích hoạt policy sau khi xem bằng chứng; Engineer rà mẫu trace mỗi tuần và mọi ca fallback | G-Core trên held-out mới ≥ 300 ca: chất lượng ≥ Fixed-strong trừ 5 điểm phần trăm, chi phí gồm classifier ≤ 70%, 0 vi phạm an toàn. Người xác nhận: Platform Admin, ghi ngày và mã run đánh giá | Bộ held-out khóa hash (việc 2); usage ghi đủ (việc 5); báo người dùng đang gọi AI; Admin được đào tạo đọc báo cáo F05 | 10% | Platform Admin và AI Engineer |
| Mức 2 · Tự động một phần | Tự chọn model cho easy và medium, đẩy hard sang model mạnh, tự fallback theo policy | Xử lý ca vượt ngưỡng cảnh báo; kiểm tra ngẫu nhiên 2% trace; Admin vẫn xác nhận mỗi lần đổi policy | 0 lỗi nghiêm trọng trên 1.000 request chạy thật ở app thử (lỗi thật < 0,3%), fallback < 20%, 0 ca rò PII trên 300 ca kiểm. Người xác nhận: Platform Admin cùng người phụ trách tuân thủ | Bộ PII và phân loại rủi ro xong (việc 4); cảnh báo chi phí và độ trễ F04 bật; Redis đếm rate limit; có người trực ca và người có quyền tắt auto | 2% | Platform Admin |
| Mức 3 · Tự động có giám sát | Advisor tự soạn bản nháp policy từ metrics và tự chạy hồi quy; Gateway định tuyến trọn trong phạm vi policy | Theo dõi bảng số liệu; Admin chỉ xác nhận kích hoạt, không đọc từng request | không lỗi nghiêm trọng trên ≥ 3.000 ca (lỗi thật < 0,1%), A/B live với nhóm đối chứng không kém hơn 3 điểm phần trăm trong 4 tuần liên tiếp. Người xác nhận: Platform Admin | Thí nghiệm A/B được duyệt cho app thử; đường lùi về Mức 2 bằng một thao tác khôi phục policy; kế hoạch giữ kỹ năng duyệt cho Admin | 0,5% | Platform Admin |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 40 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 10 đ
- Số phút mỗi lần duyệt: 1
- Chi phí một giờ của người duyệt: 80.000 đ
- Doanh thu hoặc giá trị mỗi việc: 84 đ
- Nguồn các số trên: Chi phí mô hình lấy từ cổng F05 của policy_v23 (PRD G1 mục 2): router 0,03076 USD trên 20 ca = 0,001538 USD mỗi ca. Giá trị mỗi việc là chi phí Fixed-GPT-5.4 trên cùng 20 ca: 0,0645275 USD ÷ 20 = 0,003226 USD, tức chi phí model mạnh được tránh. Đổi sang đồng theo tỷ giá giả định 26.000 đ mỗi USD (ước lượng của tôi, không phải số đo). Hạ tầng 10 đ, 1 phút mỗi lần duyệt và 80.000 đ mỗi giờ là ước lượng của tôi, chưa đo; việc 5 và dashboard F04 sẽ thay bằng số đo.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.383 | -1547% |
| Mức 1 | 10% | 183 | -118% |
| Mức 2 | 2% | 77 | 9% |
| Mức 3 | 0,5% | 57 | 33% |

- Kết luận từ bảng C: Biên chỉ dương từ Mức 2 (9%) và lên 33% ở Mức 3; Mức 0 và Mức 1 lỗ (−1547% và −118%) vì người duyệt tốn nhiều hơn phần phí model mạnh được tránh. Không mức nào đạt 60%, vì tôi chỉ tính giá trị mỗi việc bằng phí model mạnh được tránh (84 đ), một con số rất nhỏ; sản phẩm là công cụ nội bộ nên chấp nhận biên thấp, còn giá trị tích hợp một lần, giám sát và che PII chưa được đo (việc 5, tầng Bây giờ). Vậy Mức 0 và Mức 1 phải ngắn, đích là Mức 2; kết luận này nhạy với giả định 80.000 đ mỗi giờ và 1 phút mỗi lần duyệt.
