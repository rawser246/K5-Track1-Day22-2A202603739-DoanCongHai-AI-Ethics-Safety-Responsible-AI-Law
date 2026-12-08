# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn ngành và tìm case | Claude (Claude Code) gợi ý ngành Mobility và 3 case: Uber Tempe 2018, Tesla Autopilot (EA22002 / thu hồi 23V-838), Cruise San Francisco 2023 | Chọn ngành Mobility, đồng ý dùng 3 case | Mở từng nguồn gốc: báo cáo NTSB HAR-19/03, hồ sơ thu hồi 23V-838 và tài liệu EA22002 trên trang NHTSA, bài NBC News và TechCrunch; cả 3 case có thật và cùng ngành |
| Trích số liệu từ PDF | AI đọc các trang PDF (tóm tắt NTSB, bảng đếm va chạm EA22002, trang 1–3 hồ sơ thu hồi) và đưa ra các con số | Đối chiếu từng con số với bảng gốc | Khớp: 5,6 giây; 45 mph; 2.031.220 xe; 956 / 446 / 510 vụ; 29 vụ chết; 18 chết, 101 bị thương. Lần đầu công cụ đọc web không đọc được PDF nén, phải mở bản PDF tải về để đọc trực tiếp |
| Kiểm số liệu trong bài báo | AI tìm kiếm và đề xuất các chi tiết như "kéo lê 20 feet", "37 vụ va chạm", "phạt 1,5 triệu USD" | Mở bài gốc để xác nhận | Bỏ các chi tiết chỉ có trong kết quả tìm kiếm mà không thấy trong bài đã dẫn (tốc độ khi kéo lê, mức thương tích, xe bị phân loại sai kiểu va chạm). Trang thông cáo NTSB và NHTSA chặn truy cập nên dùng báo cáo PDF và bài báo thay thế |
| Viết Brief Case và Harm Map | AI viết bản nháp 7 mục và 11 trường cho cả 3 case | Đọc lại, đối chiếu từng trường với nguồn | Trường nào nguồn không có số liệu (Probability; Frequency case 3) thì ghi "Chưa đủ dữ liệu để đánh giá"; layer không có căn cứ thì ghi rõ giả thuyết |
| Snapshot ngành | AI viết bản nháp 4 dòng dựa trên docs của lab | Kiểm lại theo slide trang 34–36 | Giữ căn cứ QĐ 33/2026 (giao thông vận tải là lĩnh vực rủi ro cao) và NĐ 356/2025 Đ.4 như docs của lab dẫn |
