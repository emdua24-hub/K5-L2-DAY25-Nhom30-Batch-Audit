# Ghi chú script · Nhóm Nhom30

1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào:
- `L-Z` (`batch_rule_base`): median(z-h/2) so REF_BASE (Car -1.74, Cyclist -1.56, Ped -1.46, Truck -1.65, Bus -1.73), flag khi |delta|>0.25 m (n>=10). `L-Z` (`batch_rule_ground`): median(base - ground_z) qua `ctx.ground_z` (ring 0-4 m), flag khi |med|>0.25 m (n>=10) để xác nhận bằng mặt đất cục bộ.
- `L-SIZE` (`batch_rule_size`): median l/w/h + tỉ lệ trong Bảng 4.3 (biên ±15% như rule_size), flag khi in_table<0.80 hoặc Car lệch >12% so 4.42x1.80x1.55 m (n>=10).
- `L-XY` (`batch_rule_xy`): median offset (centroid điểm `ctx.points_in` - tâm box) theo trục x/y, flag khi |offset_mag|>0.30 m (n>=10).
- `L-YAW` (`batch_rule_yaw`): Cyclist gần Car<=8 m (cùng frame) có |delta_yaw|>135°, flag khi rate>0.40 và >=5 cặp; chỉ là tín hiệu, cần xác nhận camera >=2 box/frame.
- Kết quả chạy (`batch_report.json`): lo6 L-Z (delta Car +0.51, Cyclist +0.67; base-ground +0.518/+0.555 m) + L-XY (Car offset_mag 0.372 m, dx âm); lo4 L-SIZE (Car median 3.54x1.49x1.27 m, in_table 0.644) + L-Z (Cyclist delta +0.421 m); lo1 L-Z (Cyclist +0.377 m) + L-XY (Cyclist offset 0.321 m, sát ngưỡng); lo3 L-YAW (7/17=0.412); lo2 L-SIZE (Cyclist in_table 0.733) + L-XY (Car offset_mag 0.556 m); lo5 L-SIZE (Pedestrian in_table 0.70, n=10) + L-Z ground (Pedestrian +0.494 m nhưng n=10).

2. Cảnh báo nhầm đã thấy (batch nào, vì sao):
- `lo3 L-YAW` (rate 0.412, chỉ 17 cặp): có thể nhầm do giao lộ/đường 2 chiều; plan yêu cầu xác nhận camera >=2 box trước khi kết luận.
- `lo5 L-SIZE/L-Z` do Pedestrian n=10 (mẫu nhỏ, biên bảng 4.3 chặt) và ground Pedestrian nhiễu; chưa đủ bằng chứng lỗi cả lô, cần soi ngẫu nhiên đối chứng.
- `lo2 L-SIZE` (Cyclist in_table 0.733) và `lo1 L-XY` (Cyclist 0.321 m) sát ngưỡng, có thể là nhiễu model/class nhỏ; phải đối chiếu 5 lô còn lại và mở box.
- Bảng in ra của `class_table` dùng biên Bảng 4.3 gốc (không ±15%) nên tỷ lệ "trong_bang_4_3" thấp hơn cột in_table trong rule (rule dùng ±15% như `rule_size`) — cần nhất quán khi diễn giải.

3. Thứ script không bắt được và cách nhóm bù bằng cách mở box:
- Không bắt E5 (thiếu box), sai class tinh, box ma xa/ít điểm (E6 chỉ là dấu hiệu), lệch yaw khi không có Car gần.
- Bù: mở box theo audit_plan (3 box/lô cảnh báo + ngẫu nhiên seed "Nhom30", tổng 40 kể cả T1); xác minh sau sửa >=2 box khác; L-YAW bắt buộc soi camera >=2 frame. Mọi kết luận ghi số + mã vai trong audit_log/fix_log.
