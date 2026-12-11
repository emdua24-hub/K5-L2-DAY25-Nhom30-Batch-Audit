# TK-1 · lo4: Car bị co nhỏ đồng loạt khoảng 0,86 lần

- **Mã:** TK-1
- **Batch:** lo4
- **Mức:** nang (nặng)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-SIZE (box lẻ: E3)
- **Hiện tượng:** Kích thước trung vị của 135 Car là 3,54 × 1,49 × 1,27 m. Bốn lô `lo1`, `lo3`, `lo5`, `lo6` gộp lại là 4,05 × 1,73 × 1,49 m. Nghĩa là Car của `lo4` nhỏ hơn 1,144 / 1,166 / 1,172 lần theo dài / rộng / cao. Chỉ 64,4 % Car nằm trong Bảng 4.3.
- **Bằng chứng:**
  - `batch_report.json` gắn cờ `L-SIZE` cho `lo4`, `in_table_car` = 0,644.
  - Phóng box Car (dưới 25 m, ≥ 50 điểm) lên 1,16 lần thì số điểm trong box tăng 122,8 % (n=48). Các lô khác chỉ tăng 2,6–26,1 %.
  - Đáy Car ở −1,70 m, ngang các lô khác (−1,62 đến −1,72 m), nên box bị co quanh đáy.
  - `audit_log.csv` có 3 dòng `lo4` vòng 2 của P3, mã E3. Cả 3 box đều nhỏ hơn đám điểm ở view trên và view bên.
- **Ví dụ:**
  - `s04f07:p22`: 2,85 × 1,42 × 1,32 m, 106 điểm, 343 điểm khi phóng 1,16 lần.
  - `s03f52:p27`: 2,86 × 1,40 × 1,18 m.
  - `s02f27:p12`: 3,25 × 1,39 × 1,23 m.
- **Tác động:** 135/135 Car của `lo4`. Nếu Release bản gốc, mọi box Car đều lệch cạnh hơn 0,2 m so với kích thước thật, tức là phải sửa cả 135 box.
- **Đề nghị:** Đội model kiểm hệ số scale hoặc anchor của class Car ở bước xuất `lo4`. Lỗi chỉ ở Car và giữ nguyên đáy, nên nhiều khả năng là bước hậu xử lý, không phải trọng số model.
- **Đã làm:** `lo4_fixed.json`: `--class Car --scale-l 1.16 --scale-w 1.16 --scale-h 1.16 --keep-base`. Sau khi sửa, Car trung vị là 4,11 × 1,72 × 1,48 m, số điểm tăng khi phóng còn 8,8 %, và `batch_checks` hết `L-SIZE`. Vòng 3 chưa mở box xác minh trên bản đã sửa.
