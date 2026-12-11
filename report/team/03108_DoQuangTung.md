# Báo cáo cá nhân · Day 25

- Họ và tên: Đỗ Quang Tùng
- MSSV: 2A202603108 (ghi `03108` trong `TEAM.md`)
- Mã vai: P1

## Phần việc

Phụ trách hướng dẫn: `audit_plan.md` (T2), mã lỗi, luật quyết định, nguyên nhân gốc, `diagnosis.json`; kiêm nhắc giờ, đổi vòng

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | Đọc `batch_report.json` và `flags.csv` cho `lo1` (110 cờ: 50 Car E2, 35 Cyclist E2; bật `L-Z` Cyclist +0,377 m và `L-XY` Cyclist 0,321 m nhưng không bật `ground`) và `lo2` (bật mạnh `L-XY` Car 0,556 m theo −x và `L-SIZE` Cyclist 73,3%); bàn giao danh sách box cần mở cho P2 ở Vòng 2 |
| 2 · Mở box và sửa | lo6 | Mở 3 box `lo6` trên CVAT (`s03f57:p1` Car `pp_id=39`, `s04f47:p1` Car `pp_id=875`, `s01f56:p2` Cyclist `pp_id=612`); xác nhận `L-Z` toàn lô (bay cao ~0,52 m) và phát hiện 2 lỗi lẻ (`E4` sai class, `E6` box ma bụi cây); chạy `fix_lot.py --dz -0.52` tạo `ket-qua/lo6_fixed.json` (192 box), kiểm lại bằng `batch_checks.py --fixed` (hết sạch cả 2 cờ `L-Z`) |
| 3 · Xác minh sau sửa | lo5 | Mở 3 box khác Vòng 2 của P4 trên `lo5` (`s01f18:p12` `pp_id=856` Pedestrian → đúng người thật `OK`; `s02f33:p1` `pp_id=368` Car → không phải Car `E6`; `s01f40:p29` `pp_id=634` Pedestrian → không phải người `E6`); xác nhận giữ `lo5_fixed.json` (`L-NONE`, không hạ `--dz` cả class) và chuyển 2 lỗi lẻ sang T5/QC |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label giúp tiết kiệm ~69–76% công so với vẽ mới (3,6 công so với 15 box trên `s01f57`); tin được Car < 20 m có `pp_score ≥ 0,85`, không tin box `< 0,75` hoặc > 20 m. | Trên `s01f57` (P3 đo, 0/40 lượt soi): giữ 11, sửa 2, xóa 2, thêm 2 (công 3,6). `checks.py` bắt được 2 box ma `p12, p15` (E2/E6) nhưng bỏ sót 2 box ngược đầu `p10, p11` (E1, yaw lệch ~180°) và 4 vật thiếu (E5). | Khi kiểm 6 lô phải mở xem ảnh camera cho nghi vấn `L-YAW` (script đo đáy/kích thước không bắt được E1) và ghi rõ lỗi lẻ (E5, E6) sang báo cáo model. |
| Lô của tôi ở vòng 1 (lo1, lo2) | **`lo1`:** Chưa chắc là lỗi cả lô — nghi nhiều là nhiễu mốc ref/mặt đường nghiêng hoặc nhiễu model trên Cyclist (nghiêng về `L-NONE`, cần kiểm chứng). **`lo2`:** Nghi mạnh **`L-XY` trên Car** (dịch ngang ~0,55 m); cờ `L-SIZE` trên Cyclist sát ngưỡng, cần kiểm tra là lỗi cả lô hay vài box lẻ. | **`lo1`:** `batch_rule_base` báo Cyclist lệch `+0,377 m` (`-1,183` vs ref `-1,56`, n=69), `flags.csv` có 90 cờ E2 rải đều 6 frame (50 Car, 35 Cyclist), nhưng **`batch_rule_ground` không bật cờ**; `L-XY` Cyclist `0,321 m` (n=65) sát ngưỡng 0,30 m, Car `0,263 m` dưới ngưỡng. **`lo2`:** `L-XY` Car lệch `[-0,554, -0,042]`, độ lớn **`0,556 m`** (n=61) — cao vượt trội mọi lô khác và khác hẳn Cyclist (`0,092 m`), Pedestrian (`0,015 m`); `L-SIZE` chỉ báo Cyclist `73,3%` trong Bảng 4.3 (n=30, 8 cờ E3), Car đạt `98,4%`. | Bàn giao P2 (Vòng 2): **`lo1`** mở 2–3 box (`s01f29:p7`, `s01f59:p1` Cyclist E2 + 1 Car như `s01f29:p11`) xem góc bên/trên so mặt đất & điểm LiDAR để chốt `L-NONE` hay `L-Z`/`L-XY`. **`lo2`** mở 2–3 box Car (rút ngẫu nhiên nhiều frame, vì `flags.csv` không có luật E7) để xác nhận dịch ngang `dx ≈ +0,55 m` + mở 1–2 Cyclist (`s01f05:p3`, `s01f44:p6`) kiểm tra `L-SIZE`. |
| Lô của tôi ở vòng 2 (lo6) | Xác nhận lỗi cả lô **`L-Z`** trên toàn lô (`dz = -0,52 m`); đã sửa ra `ket-qua/lo6_fixed.json` (192 box) và hết sạch cảnh báo `L-Z`. **Không** sửa `L-XY` (cảnh báo nhầm do LiDAR chỉ quét 1 mặt xe). Ghi nhận thêm 2 lỗi lẻ của model (`E4`, `E6`) để đưa sang T5. | Soi 3 box trong CVAT (3/40 lượt): `s03f57:p1` (Car, `pp_id=39`) ở view Front/Side thấy đáy box bay lơ lửng ~0,5 m trên mặt đường, view Top nằm đúng làn xe; `s04f47:p1` (Car, `pp_id=875`, score 0,50) là lỗi lẻ `E4` (vật thật là xe máy); `s01f56:p2` (Cyclist, `pp_id=612`) là lỗi lẻ `E6` (box ma vào bụi cây). Sau khi chạy `fix_lot.py --dz -0.52`: `median_base` Car từ `-1,23` → `-1,75 m` (khớp mốc `-1,74 m`), Cyclist từ `-0,89` → `-1,41 m`; cả `batch_rule_base` và `batch_rule_ground` đều hết cờ; cờ E2 giảm từ 135 (91 Car) xuống 78 (38 Car). | Bàn giao P2 (Vòng 3): mở ≥ 2 box **khác** trên `ket-qua/lo6_fixed.json` (xem view bên/trên) để xác minh đáy box đã chạm mặt đường và không bị lệch ngang. Báo P3 ghi 3 dòng `audit_log.csv`, 1 dòng `fix_log.csv` và đưa `s04f47:p1` (E4), `s01f56:p2` (E6) vào phiếu lỗi model T5. |
| Lô của tôi ở vòng 3 (lo5) | **Giữ bản `lo5_fixed.json` (`L-NONE`).** Xác nhận quyết định không hạ `--dz` cả class Pedestrian của P4 là đúng (có người thật `s01f18:p12`), nhưng `lo5` vẫn còn lỗi lẻ `E6` (box ma) cần đưa vào báo cáo model T5 và kiểm kỹ ở QC T6. | Mở 3 box khác Vòng 2 (3/40 lượt): `s01f18:p12` (`pp_id=856`, Pedestrian) là **người thật (`OK`)**; `s02f33:p1` (`pp_id=368`, Car) **không phải Car (`E6`)**; `s01f40:p29` (`pp_id=634`, Pedestrian) **không phải người (`E6`)**. Không có dấu hiệu lệch độ cao/kích thước đồng loạt trên cả class. | Giữ `lo5_fixed.json` (tính `L-NONE`, nghiêng về `Release` sau khi chấm QC); báo P3 ghi nhận thêm `s01f40:p29` và `s02f33:p1` vào phiếu lỗi model (lỗi box ma E6 của PointPillars). |
| Một cảnh báo của script mà tôi cho là nhầm | `lo6 L-XY` trên Car (`offset_mag_car = 0,372 m` trước sửa, `0,448 m` sau sửa, hướng `x` âm). | Khi mở view Top của `s03f57:p1` (`pp_id=39`), box Car ôm đúng làn và thân xe; tâm điểm LiDAR lệch về phía `-x` vì LiDAR chỉ quét được mặt xe hướng về cảm biến (hiện tượng lặp tương tự ở `lo1` và `lo2`), còn Cyclist `lo6` chỉ lệch `0,015 m`. | Giữ nguyên XY (không dịch ngang `lo6`), ghi nhận giới hạn của phép đo `points_in` vào `script_note.md` và đối chiếu với các lô khác. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | | | |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4):

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   
