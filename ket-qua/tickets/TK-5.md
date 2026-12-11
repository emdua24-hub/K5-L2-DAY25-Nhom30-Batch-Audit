# TK-5 · lo5: box Pedestrian ma đặt trên cây

- **Mã:** TK-5
- **Batch:** lo5
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** E6 (lỗi lẻ, không phải lỗi cả lô)
- **Hiện tượng:** Model đặt box Pedestrian lên thân cây. Nhóm đã xóa 4/10 box Pedestrian và 1 box Car ma. Pedestrian của `lo5` có chiều dài trung vị 0,98 m, vượt mức tối đa 0,9 m của Bảng 4.3. Chỉ 70 % Pedestrian nằm trong Bảng 4.3, và đáy box cao hơn mặt đất 0,494 m.
- **Bằng chứng:**
  - `batch_report.json` gắn cờ `L-Z` và `L-SIZE` cho `lo5`, cả hai chỉ dựa trên Pedestrian (n=10).
  - `audit_log.csv`: P4 xem camera 3 box ở vòng 2, cả 3 là cây. P1 tìm thêm 2 box ma ở vòng 3. P1 và P2 xác minh `s01f18:p12` và `s01f18:p31` là người thật.
- **Ví dụ:**
  - `s01f18:p21` (pp_id 487), `s02f33:p4` (pp_id 611), `s05f19:p7` (pp_id 885): cây bị nhận là Pedestrian.
  - `s01f40:p29` (pp_id 634, Pedestrian).
  - `s02f33:p1` (pp_id 368, Car).
- **Tác động:** 5 box ma, mỗi box tốn 0,3 công xóa. Không làm cả lô hỏng: sau khi xóa, `lo5` là `L-NONE`, nhưng Pedestrian chỉ còn n=6, quá ít để luật cả lô xét.
- **Đề nghị:** Đội model thêm mẫu âm (thân cây, cột) cho class Pedestrian, hoặc nâng ngưỡng score riêng cho Pedestrian. Day 24 cũng có 3/3 box ma trên cây hoặc cột mà script không bắt được.
- **Đã làm:** `lo5_fixed.json`: xóa 5 box bằng `--drop` (xem `fix_log.csv`). Đề xuất Release `lo5`.
