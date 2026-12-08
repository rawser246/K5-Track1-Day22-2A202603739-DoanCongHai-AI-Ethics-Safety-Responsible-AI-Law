# 5 · Case study 3 (nếu có) — Robotaxi Cruise kéo lê người đi bộ ở San Francisco (10/2023)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Cruise (công ty con của General Motors) · robotaxi không người lái dùng hệ thống lái tự động (ADS) của Cruise |
| 2. Thời gian, địa điểm / bối cảnh | 02/10/2023 · San Francisco, California, Mỹ · robotaxi chạy dịch vụ không người lái trên đường phố; một người đi bộ bị một xe do người lái hất sang làn của robotaxi |
| 3. AI được dùng để làm gì | Tự lái xe chở khách không có người lái an toàn trên xe; phát hiện va chạm và tự quyết định phản ứng sau va chạm (dừng tại chỗ hoặc tấp vào lề) |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra:** sau va chạm, robotaxi cố tấp vào lề và kéo lê người đi bộ đang nằm dưới xe khoảng 20 feet [1]. Cruise thu hồi 950 xe để sửa phần mềm phát hiện va chạm [1]. California thu giấy phép chạy không người lái của Cruise [1]. Năm 2024, Cruise bị NHTSA phạt vì hai báo cáo đầu về vụ việc bỏ sót chi tiết kéo lê [2]. |
| 5. Số liệu có nguồn | Khoảng 20 feet (~6 m): quãng đường người đi bộ bị kéo lê [1] · 950 robotaxi bị thu hồi [1] · 1,5 triệu USD: tiền phạt Cruise trả NHTSA theo consent order vì báo cáo thiếu [2] · 2 báo cáo đầu tiên gửi NHTSA bỏ sót chi tiết kéo lê; báo cáo thứ 3, khoảng 1 tháng sau, mới đầy đủ [2] |
| 6. Nguồn | [1] "GM's Cruise recalls 950 robotaxis after pedestrian collision" · NBC News · 08/11/2023 · https://www.nbcnews.com/tech/tech-news/gms-cruise-recalls-950-robotaxis-pedestrian-collision-rcna124195 <br> [2] "Cruise gets $1.5 million penalty for keeping pedestrian crash details from safety regulator" · TechCrunch · 30/09/2024 · https://techcrunch.com/2024/09/30/cruise-1-5-million-penalty-omitting-pedestrian-crash-details-regulator |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** theo hồ sơ thu hồi được [1] trích, sau va chạm hệ thống "may cause the Cruise AV to attempt to pull over out of traffic instead of remaining stationary"; xe kéo người đi bộ khoảng 20 feet; 950 xe bị thu hồi [1]. NHTSA nói Cruise "was aware of the Cruise vehicle's post-crash behavior" khi nộp hai báo cáo đầu [2]. **Nhận định của tôi:** quy tắc "sau va chạm thì tấp vào lề" hợp lý trong đa số trường hợp, nhưng thiếu một bước kiểm tra "có người dưới xe không" trước khi di chuyển; xe không người lái thì không có ai trên xe để dừng nó lại. Việc báo cáo thiếu cho thấy human review sau sự cố cũng có thể thất bại vì lý do tổ chức, không phải kỹ thuật. **Chưa có bằng chứng:** mức độ thương tích cụ thể của người đi bộ trong hai nguồn tôi đã đọc; xe di chuyển với tốc độ bao nhiêu khi kéo lê (bài [1] không nêu); trung tâm vận hành từ xa có cơ hội can thiệp không. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Vài giây ngay sau va chạm, khi hệ thống phát hiện va chạm tự quyết định tấp vào lề trong lúc người đi bộ đang nằm dưới xe và không có người lái nào trên xe để dừng lại |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ (không dùng sản phẩm, chịu hại chính); hành khách / người dùng dịch vụ robotaxi; người tham gia giao thông ở các thành phố Cruise hoạt động; Cruise và GM; NHTSA và cơ quan cấp phép California |
| 3. Failure mode | **Không chuyển người / xử lý ca nguy hiểm sai (escalation failure)** — có căn cứ: hệ thống tự xử lý bằng cách tấp vào lề "instead of remaining stationary when a pullover is not the desired post-collision response" [1], đáng ra phải dừng lại. Ngoài 8 kiểu lỗi, case còn có lỗi tổ chức: báo cáo sự cố thiếu thông tin [2]. |
| 4. Layer bắt đầu lỗi | **Safety system** (có căn cứ): hồ sơ thu hồi chỉ ra lỗi ở "Collision Detection Subsystem" và phản ứng sau va chạm [1]; bản sửa là thay đổi phần mềm. **Model** (chưa đủ dữ liệu): nguồn không nói rõ model có nhận diện được người dưới xe hay không. |
| 5. Harm xảy ra là gì? | Người đi bộ: **đã xảy ra** — bị kéo lê khoảng 20 feet sau khi đã bị va chạm [1]; mức thương tích cụ thể nguồn tôi dùng không nêu. Người dùng robotaxi và người đi đường: **nguy cơ** — cùng lỗi có ở 950 xe [1]. Cruise: **đã xảy ra** — bị thu giấy phép chạy không người lái ở California, thu hồi 950 xe [1], bị phạt 1,5 triệu USD [2]. Cơ quan quản lý: **đã xảy ra** — nhận báo cáo sự cố thiếu thông tin [2]. |
| 6. Harm lens | Injury (tổn hại thể chất) · Misinformation tới cơ quan quản lý (báo cáo thiếu) · Financial loss cho doanh nghiệp |
| 7. Severity | Cao: người đi bộ bị kéo lê khoảng 20 feet dưới xe sau va chạm [1]; nguồn không nói có tử vong |
| 8. Scale | 1 người đi bộ bị hại trực tiếp [1]; 950 robotaxi mang cùng lỗi phần mềm phải thu hồi [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity: nguồn [1] mô tả rõ hậu quả kéo lê; tôi chấm Cao chứ không phải Nghiêm trọng vì nguồn không nói có tử vong và tôi chưa đọc được mô tả thương tích. Scale: số người bị hại và số xe có trong [1]. Probability và Frequency: nguồn không nêu tỷ lệ va chạm có người dưới xe trên số km chạy, cũng không nêu có vụ tương tự nào khác, nên không chấm. |
