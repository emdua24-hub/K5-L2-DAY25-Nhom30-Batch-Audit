# TK-4 · lo3: Cyclist ngược đầu 180°

- **Mã:** TK-4
- **Batch:** lo3
- **Mức:** nang (nặng)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-YAW (box lẻ: E1)
- **Hiện tượng:** 7/17 Cyclist (41 %) có Car trong vòng 8 m nhưng chạy ngược hướng Car đó (lệch 154–177°). Đây là tỉ lệ cao nhất trong 6 lô (các lô khác 0–37 %). Trục box vẫn khớp trục đám điểm (lệch trung vị 3°), nên đây là lật đúng 180°, không phải xoay lệch một góc khác.
- **Bằng chứng:**
  - `batch_report.json` gắn cờ `L-YAW` cho `lo3` (`rate` 0,412).
  - `audit_log.csv`: P3 xem camera 3 box ở vòng 2. Cả 3 box đều có đầu xe đạp ngược với mũi tên yaw.
- **Ví dụ:**
  - `s01f33:p23` (pp_id 802, 18,9 m): yaw 5,09; Car `p7` gần nhất có yaw 1,49.
  - `s01f33:p6` (pp_id 882, 35,5 m).
  - `s03f45:p3` (pp_id 957, 22,7 m).
- **Tác động:** 7 Cyclist có score thấp (0,27–0,59 hoặc trống), cách 18,9–40,2 m. Nếu Release, mỗi box là một lỗi E1 nặng. Lật cả 38 Cyclist sẽ làm tỉ lệ ngược tăng thành 10/17 (59 %), nên lỗi không phủ cả class.
- **Đề nghị:** Đội model bổ sung phân loại hướng (direction classifier hoặc dir bin) cho Cyclist, hoặc huấn luyện thêm Cyclist ở xa có score thấp. Model đoán đúng trục nhưng sai chiều.
- **Đã làm:** `lo3_fixed.json`: `--only` 7 box (`s01f33:p23`, `s01f33:p6`, `s03f14:p25`, `s03f14:p17`, `s03f45:p3`, `s03f45:p29`, `s05f24:p26`) với `--dyaw 3.14159`. Sau khi sửa, 0/17 Cyclist ngược và `lo3` thành `L-NONE`. Còn 4/7 box chưa được xem trên camera.
