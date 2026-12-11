# TK-3 · lo1: cả lô dịch khoảng 0,5 m trên mặt bằng

- **Mã:** TK-3
- **Batch:** lo1
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-XY (box lẻ: E7)
- **Hiện tượng:** Tâm đám điểm LiDAR lệch khỏi tâm box 0,45 m với Car và 0,35 m với Cyclist. Ở 5 lô khác, độ lệch này chỉ 0,02–0,17 m. Car và Cyclist lệch cùng một hướng, khoảng (−0,4; +0,35) m.
- **Bằng chứng:**
  - `batch_report.json` gắn cờ `L-XY` cho `lo1` (`offset_mag_car` 0,263, `offset_mag_cyclist` 0,321).
  - Tìm phép dịch (dx, dy) làm số điểm trong box lớn nhất. Cyclist cho (−0,40; +0,35), số điểm tăng 97 %. Car cho (−0,55; +0,35); cách đo này luôn cho dx khoảng −0,20 với Car, kể cả ở lô sạch, nên Car thực tế lệch khoảng (−0,35; +0,35). Hai lô đối chứng `lo3`, `lo5` cho Cyclist (0; 0).
  - `audit_log.csv`: P3 mở 2 box ở vòng 3, cả hai thấy đám điểm lệch về phía −x, +y so với box.
- **Ví dụ:**
  - `s01f29:p13` (pp_id 46, Cyclist, 14,4 m): tâm điểm − tâm box = (−0,22; +0,36).
  - `s05f39:p24` (pp_id 658, Cyclist, 10,6 m).
- **Tác động:** 220/220 box của `lo1`. Nếu Release bản gốc, phần lớn box lệch tâm gần hoặc trên ngưỡng 0,3 m (E7) và trên ngưỡng "phải sửa" của phép tính công sửa.
- **Đề nghị:** Đội model kiểm phần tịnh tiến của ma trận hiệu chuẩn LiDAR, hoặc phép đổi hệ tọa độ của chuỗi `lo1`. Mọi class cùng lệch một vectơ, nên đây là lỗi cảm biến hoặc hiệu chuẩn.
- **Đã làm:** `lo1_fixed.json`: `--dx -0.40 --dy 0.35` cho cả lô, `batch_checks` hết `L-XY`. Nhóm không sửa độ cao: cảnh báo `L-Z` còn lại cho Cyclist (đáy −1,18 m) được đánh giá là nhầm, vì đáy cách mặt đất chỉ +0,14 m, ngang các lô khác. Chưa mở lại box nào trên bản đã sửa.
