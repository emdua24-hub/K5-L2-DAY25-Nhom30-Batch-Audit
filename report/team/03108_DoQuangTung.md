# Báo cáo cá nhân · Day 25

- Họ và tên: Đỗ Quang Tùng
- MSSV: 2A202603108 (ghi `03108` trong `TEAM.md`)
- Mã vai: P1

## Phần việc

Phụ trách hướng dẫn: `audit_plan.md` (T2), mã lỗi, luật quyết định, nguyên nhân gốc, `diagnosis.json`; kiêm nhắc giờ, đổi vòng

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | Đọc `batch_report.json` và `flags.csv` cho `lo1` (110 cờ: 50 Car E2, 35 Cyclist E2; bật `L-Z` Cyclist +0,377 m và `L-XY` Cyclist 0,321 m nhưng không bật `ground`) và `lo2` (bật mạnh `L-XY` Car 0,556 m theo −x và `L-SIZE` Cyclist 73,3%); bàn giao danh sách box cần mở cho P2 ở Vòng 2 |
| 2 · Mở box và sửa | lo6 | |
| 3 · Xác minh sau sửa | lo5 | |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label giúp tiết kiệm ~69–76% công so với vẽ mới (3,6 công so với 15 box trên `s01f57`); tin được Car < 20 m có `pp_score ≥ 0,85`, không tin box `< 0,75` hoặc > 20 m. | Trên `s01f57` (P3 đo, 0/40 lượt soi): giữ 11, sửa 2, xóa 2, thêm 2 (công 3,6). `checks.py` bắt được 2 box ma `p12, p15` (E2/E6) nhưng bỏ sót 2 box ngược đầu `p10, p11` (E1, yaw lệch ~180°) và 4 vật thiếu (E5). | Khi kiểm 6 lô phải mở xem ảnh camera cho nghi vấn `L-YAW` (script đo đáy/kích thước không bắt được E1) và ghi rõ lỗi lẻ (E5, E6) sang báo cáo model. |
| Lô của tôi ở vòng 1 (lo1, lo2) | **`lo1`:** Chưa chắc là lỗi cả lô — nghi nhiều là nhiễu mốc ref/mặt đường nghiêng hoặc nhiễu model trên Cyclist (nghiêng về `L-NONE`, cần kiểm chứng). **`lo2`:** Nghi mạnh **`L-XY` trên Car** (dịch ngang ~0,55 m); cờ `L-SIZE` trên Cyclist sát ngưỡng, cần kiểm tra là lỗi cả lô hay vài box lẻ. | **`lo1`:** `batch_rule_base` báo Cyclist lệch `+0,377 m` (`-1,183` vs ref `-1,56`, n=69), `flags.csv` có 90 cờ E2 rải đều 6 frame (50 Car, 35 Cyclist), nhưng **`batch_rule_ground` không bật cờ**; `L-XY` Cyclist `0,321 m` (n=65) sát ngưỡng 0,30 m, Car `0,263 m` dưới ngưỡng. **`lo2`:** `L-XY` Car lệch `[-0,554, -0,042]`, độ lớn **`0,556 m`** (n=61) — cao vượt trội mọi lô khác và khác hẳn Cyclist (`0,092 m`), Pedestrian (`0,015 m`); `L-SIZE` chỉ báo Cyclist `73,3%` trong Bảng 4.3 (n=30, 8 cờ E3), Car đạt `98,4%`. | Bàn giao P2 (Vòng 2): **`lo1`** mở 2–3 box (`s01f29:p7`, `s01f59:p1` Cyclist E2 + 1 Car như `s01f29:p11`) xem góc bên/trên so mặt đất & điểm LiDAR để chốt `L-NONE` hay `L-Z`/`L-XY`. **`lo2`** mở 2–3 box Car (rút ngẫu nhiên nhiều frame, vì `flags.csv` không có luật E7) để xác nhận dịch ngang `dx ≈ +0,55 m` + mở 1–2 Cyclist (`s01f05:p3`, `s01f44:p6`) kiểm tra `L-SIZE`. |
| Lô của tôi ở vòng 2 (lo6) | | | |
| Lô của tôi ở vòng 3 (lo5) | | | |
| Một cảnh báo của script mà tôi cho là nhầm | | | |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | | | |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4):

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   
