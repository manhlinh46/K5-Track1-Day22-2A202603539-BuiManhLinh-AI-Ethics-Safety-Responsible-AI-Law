# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), chạy trong VS Code, có công cụ tìm kiếm web và đọc trang web.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Tìm case | Gợi ý 3 case y tế: Epic Sepsis Model, thuật toán của Optum (Science 2019), UnitedHealth nH Predict; tìm nguồn gốc cho từng case | Chọn giữ cả 3 case, cùng ngành, khác sự kiện | AI mở nguồn gốc. PubMed và trang Michigan Medicine chặn trình đọc tự động, nên AI lấy abstract của hai bài báo qua Europe PMC và kiểm ngày đăng, số tập qua Crossref. Trang thư của cơ quan New York (dfs.ny.gov) và Fierce Healthcare chặn, nên AI dùng bản lưu trên AI Incident Database và PBS NewsHour |
| Kiểm số liệu | Đối chiếu từng con số với câu trong nguồn: 27.697, 38.455, 2.552 (7%), AUROC 0,63, 1.709 (67%), 6.971 (18%), 183; 17,7% và 46,5%; 48.000, 7.700, 84%; 90%, 0,2%, 1% | Tự mở lại từng đường dẫn ở mục 6 và kiểm con số | AI bỏ con số "AUC 0,76–0,83 do Epic công bố", vì chỉ thấy trong kết quả tìm kiếm, không thấy trong abstract đã đọc. AI phát hiện STAT và Healthcare Dive ghi khác nhau về xuất xứ con số 0,2%, nên ghi cả hai ở case 3 |
| Viết Snapshot, Brief Case, Harm Map | Soạn bản nháp mục 2–5 theo khung 7 mục và 11 trường; ghi "Chưa đủ dữ liệu để đánh giá" khi nguồn không có số | Đọc lại, sửa câu chữ, quyết định giữ hay đổi các mức đánh giá | Kiểm mỗi Severity, Scale, Probability, Frequency đều có số hoặc câu dẫn `[n]`, hoặc ghi "Chưa đủ". Các con số tự tính (≈5 ca/ngày ở case 1, ≈62% ở case 2) đều ghi rõ là tự tính |
