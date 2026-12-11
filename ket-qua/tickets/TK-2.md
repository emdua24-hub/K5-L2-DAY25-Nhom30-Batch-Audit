# TK-2 · lo6: mọi box lơ lửng khoảng 0,52 m trên mặt đường

- **Mã:** TK-2
- **Batch:** lo6
- **Mức:** nang (nặng)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-Z (box lẻ: E2)
- **Hiện tượng:** Đáy Car trung vị ở −1,23 m, so với tham chiếu −1,74 m, tức cao hơn 0,51 m (n=128). Đáy Cyclist ở −0,89 m, so với tham chiếu −1,56 m, tức cao hơn 0,67 m (n=59). Cả lô cùng bị nâng lên một khoảng.
- **Bằng chứng:**
  - `batch_report.json` gắn cờ `L-Z` cho `lo6` (`delta_vs_ref_car` 0,51).
  - `flags.csv` có 135 cờ E2 ở `lo6`, nhiều nhất trong 6 lô (các lô khác 15–90).
  - `audit_log.csv`: P1 mở `s03f57:p1` ở vòng 2. View Front và Side cho thấy đáy box cách mặt đường khoảng 0,5 m.
  - P2 xác minh ở vòng 3 trên 2 frame khác: `s01f43:p2`, `s02f34:p1`.
- **Ví dụ:**
  - `s03f57:p1` (pp_id 39, Car).
  - `s01f43:p2` (Car).
  - `s02f34:p1` (Car).
- **Tác động:** 192/192 box của `lo6`, mọi class. Nếu Release bản gốc, gần như mọi box bị E2 (lệch đáy > 0,3 m). Số box Car bị gắn cờ trong 50 m là 93/128.
- **Đề nghị:** Đội model kiểm độ cao gắn LiDAR, hoặc phép bù mặt đất (ground offset) của chuỗi dữ liệu `lo6`. Mọi class bị nâng cùng một khoảng nên nhiều khả năng là lỗi cảm biến hoặc hiệu chuẩn, không phải lỗi của model.
- **Đã làm:** `lo6_fixed.json`: `dz −0,52` cho cả lô. Sau khi sửa, đáy Car ở −1,75 m, đáy Cyclist ở −1,41 m, còn 78 cờ E2, và `batch_checks` hết cả 2 cờ `L-Z` trên `lo6`. Script còn gắn cờ `L-XY` cho `lo6`, nhưng nhóm không sửa XY vì view Top cho thấy box đúng làn (theo P1).
