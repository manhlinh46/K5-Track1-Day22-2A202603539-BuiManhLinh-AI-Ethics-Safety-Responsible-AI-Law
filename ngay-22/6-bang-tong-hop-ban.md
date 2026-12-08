# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 2
- Thành viên và ngành: Bùi Mạnh Linh - Y tế

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / symptom checker / health assistant (Bùi Mạnh Linh) | Cao: AI quyết định trên thực tế ai được cảnh báo sớm, ai được chăm sóc thêm, ai được chi trả; ảnh hưởng tới sức khỏe và tính mạng; bệnh nhân thường không biết mình bị AI chấm điểm | Injury (Epic Sepsis Model) · Opportunity loss và Dignity loss (thuật toán Optum) | Model: có căn cứ ở cả hai case (Epic: AUROC 0,63; Optum: dùng chi phí làm proxy). UX và ngưỡng cảnh báo: giả thuyết (Epic) | Rất cao: kiểm định ngoài trước khi triển khai, tách kết quả theo nhóm; bác sĩ xem lại mọi cảnh báo và mọi quyết định cắt chi trả trước khi áp dụng, có quyền gạt; theo dõi định kỳ tỷ lệ bỏ sót, tỷ lệ gạt |
| <!-- Điền --> | <!-- Điền --> | <!-- Điền --> | <!-- Điền --> | <!-- Điền --> |
| <!-- Điền --> | <!-- Điền --> | <!-- Điền --> | <!-- Điền --> | <!-- Điền --> |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | <!-- Điền --> | <!-- Điền: tên case (người — ngành) --> |
| Harm nào hay lặp lại? | <!-- Điền --> | <!-- Điền --> |
| Layer nào hay bắt đầu lỗi? | <!-- Điền --> | <!-- Điền --> |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | <!-- Điền --> | <!-- Điền --> |
