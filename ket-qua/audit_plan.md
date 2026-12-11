# Kế hoạch kiểm định · Nhóm Nhom30

*(Lập trước khi xem box, chỉ dựa trên số lượng từ `python check_setup.py --data data --counts`: `lo1` 220 box, `lo2` 145 box [duy nhất có 11 Truck, 4 Bus], `lo3` 183 box, `lo4` 170 box, `lo5` 182 box, `lo6` 192 box; mỗi lô 6 frame.)*

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 (Lỗi độ cao `L-Z`):** Ít nhất một lô trong `lo1–lo6` bị lệch độ cao đồng loạt trên class có số lượng lớn (`Car` hoặc `Cyclist`) do sai quy ước trục `z` hoặc sai bù chiều cao mặt đất. **Bác bỏ nếu** ở cả 6 lô, `|median(z - h/2) - ground_z|` ≤ 0,20 m và độ lệch trung vị đáy box so với mốc tham chiếu README (`Car` −1,74 m; `Cyclist` −1,56 m; `Truck` −1,65 m; `Bus` −1,73 m; `Pedestrian` −1,46 m) ≤ 0,25 m trên mọi class có `n ≥ 10`.
- **H2 (Lỗi kích thước `L-SIZE`):** Ít nhất một lô bị co giãn kích thước đồng loạt (dài/rộng/cao) trên `Car` hoặc `Cyclist` do sai hệ số scale hoặc nhầm trục dài–rộng. **Bác bỏ nếu** ở cả 6 lô, mọi class có `n ≥ 10` đều có ≥ 85% box nằm trong Bảng 4.3 và trung vị kích thước `Car` lệch ≤ 10% so với `4,42 × 1,80 × 1,55 m` (và không lệch rõ so với 5 lô còn lại).
- **H3 (Lỗi hướng `L-YAW`):** Ít nhất một lô bị ngược hướng đồng loạt trên `Cyclist` (hoặc `Car`) do quy ước góc yaw lệch π rad. **Bác bỏ nếu** ở cả 6 lô, tỉ lệ `Cyclist` lệch yaw > 135° so với `Car` gần nhất trong bán kính 8 m đều < 30% và khi soi tối thiểu 2 ảnh camera xác nhận đầu xe/người đi xe không bị quay ngược đồng loạt.
- **H4 (Lỗi dịch ngang `L-XY`):** Ít nhất một lô bị dịch vị trí đồng loạt trên mặt bằng XY do lệch hiệu chuẩn hoặc dịch hệ tọa độ. **Bác bỏ nếu** ở cả 6 lô, trung vị độ lệch tâm box so với tâm cụm điểm LiDAR bên trong box (`ctx.points_in`) đều ≤ 0,25 m trên các class có `n ≥ 10` và khi soi view trên/bên các box không trượt lệch cùng một hướng so với điểm LiDAR.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
| --- | --- | --- | --- |
| Trung vị đáy box (`z − h/2`) và độ lệch `median(base − ctx.ground_z)` | Car, Cyclist, Pedestrian, Truck, Bus | Đáy tham chiếu README & mặt đất quanh box `ctx.ground_z` + so 5 lô còn lại | `\|median(base − ground_z)\| > 0,25 m` hoặc lệch > 0,25 m so với trung vị các lô khác (với `n ≥ 10`) |
| Trung vị dài, rộng, cao và tỉ lệ box nằm trong Bảng 4.3 | Car, Cyclist, Pedestrian, Truck, Bus | Bảng 4.3, Car chuẩn (`4,42 × 1,80 × 1,55 m`) & 5 lô còn lại | Tỉ lệ trong Bảng 4.3 < 80% hoặc trung vị cạnh lệch > 12% so với các lô khác (với `n ≥ 10`) |
| Trung vị độ lệch tâm box (XY) so với tâm điểm LiDAR trong box (`ctx.points_in`) | Car, Cyclist, Truck, Bus | Tâm điểm LiDAR `ctx.points_in` & 5 lô còn lại | Trung vị lệch tâm XY > 0,30 m (hoặc vector lệch `(dx, dy)` tập trung cùng hướng > 0,25 m) |
| Tỉ lệ `Cyclist` quay ngược (lệch yaw > 135°) so với `Car` gần nhất trong 8 m (`ctx.neighbors`) | Cyclist | Hướng `Car` láng giềng trong 8 m & 5 lô còn lại | Tỉ lệ > 40% (tối thiểu 5 cặp); bắt buộc xác minh bằng ảnh camera ≥ 2 box |
| Tỉ lệ box bị cảnh báo theo từng mã `E1–E8` (`flags.csv`) | Từng class & toàn lô | Trung bình các lô còn lại | Một mã E lặp > 30% trên một class (`n ≥ 10`) và cao vượt trội so với các lô khác |

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: |
| lo1 | 0 | 3 | 2 | 2 | 7 |
| lo2 | 0 | 3 | 2 | 2 | 7 |
| lo3 | 0 | 3 | 2 | 1 | 6 |
| lo4 | 0 | 3 | 2 | 1 | 6 |
| lo5 | 0 | 3 | 2 | 2 | 7 |
| lo6 | 0 | 3 | 2 | 2 | 7 |
| **Cộng** | **0** | **18** | **12** | **10** | **40** |

Cách rút box:
- **Lô có cảnh báo từ script (Vòng 2):** Mở tối đa 3 box thuộc class bị cảnh báo (2 box lệch nặng nhất + 1 box ngẫu nhiên trong class đó bằng `random.seed("Nhom30")`).
- **Lô không có cảnh báo từ script (Vòng 2):** Rút ngẫu nhiên 2–3 box (ưu tiên có mặt ở các frame khác nhau, dùng `random.seed("Nhom30")`) để kiểm chéo tránh bỏ sót (false negative).
- **Xác minh sau sửa (Vòng 3):** Mở ít nhất 2 box **khác** các box đã mở ở Vòng 2 trong cùng class vừa sửa.
- **Dự phòng (10 lượt):** Dùng cho lô có nhiều class đặc thù (như `lo2` có thêm `Truck`/`Bus`), lô có dấu hiệu mơ hồ cần xác nhận thêm bằng ảnh camera, hoặc kiểm lại nếu phải hoàn tác phép sửa.

## 4. Khi nào dừng, khi nào kết luận

- **Script cảnh báo một batch:** Mở tối đa **3 box** (xem góc nhìn trên, góc nhìn bên và ảnh camera; riêng nghi `L-YAW` bắt buộc xem ảnh camera ít nhất 2 box) để xác nhận trước khi sửa cả lô. Nếu 2–3/3 box cùng lặp đúng kiểu lệch của script → dừng mở thêm, tiến hành sửa cả lô.
- **Coi batch không có lỗi hàng loạt (`L-NONE`) khi:** Không có chỉ số nào vượt ngưỡng ở Mục 2 trên các class đủ mẫu (`n ≥ 10`) so với các lô còn lại, **và** đã mở ngẫu nhiên tối thiểu 2–3 box ở Vòng 2 không thấy lỗi lặp có hệ thống (nếu chỉ gặp vài box ma/thiếu box lẻ → ghi phiếu lỗi model, không báo lỗi cả lô).
- **Kết luận là lỗi hàng loạt (`L-Z`, `L-SIZE`, `L-YAW`, `L-XY`, `L-OTHER`) khi:** (1) Script cảnh báo vượt ngưỡng trên một class có đủ mẫu (`n ≥ 10`, tránh kết luận vội trên mẫu quá nhỏ như `Bus n=4` hoặc `Pedestrian n=5`), (2) độ lệch rõ rệt so với các lô còn lại (loại trừ lỗi chung của model), và (3) được xác nhận trực quan trên CVAT (góc nhìn bên/ảnh camera) ở ≥ 2/3 box mở ra.
- **Dừng sửa / hoàn tác:** Sau khi sửa, chạy lại `batch_checks.py --fixed` và mở ≥ 2 box khác ở Vòng 3. Chỉ giữ tệp `_fixed.json` khi chỉ số cải thiện rõ và xác minh CVAT khớp; nếu xấu đi thì hoàn tác ngay.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

-
