# Pre-label có tiết kiệm công không · Nhóm Nhom30

Người đo: P3. Frame Day 24 đã đo: `s01f57` (phần việc L1 của Day 24, 15 box pre-label). Bản CSV sau khi sửa: `local/t1_final.csv` (CVAT task 32, job 32). Bản Day 24 v1: `local/day24_v1.csv`, chép từ snapshot `r2_L1_K2.csv` của repo Day 24. Lệnh đo: `python scripts/prelabel.py cost <a.csv> <b.csv> --frame s01f57`.

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | 11 | 2 | 2 | 2 | 3,6 |
| pre-label → Day 24 v1 | 12 | 0 | 3 | 4 | 4,9 |
| bản bạn sửa → Day 24 v1 | 11 | 3 | 1 | 2 | 3,8 |

Vẽ mới toàn bộ tốn 1 × số box: 15 công với bản của tôi, 16 công với Day 24 v1. Sửa pre-label tiết kiệm được: 15 − 3,6 = 11,4 công (76 %) với bản của tôi, 16 − 4,9 = 11,1 công (69 %) so với v1.

Sau khi sửa, bản của tôi vẫn cách v1 3,8 công. Chênh lệch nằm ở ba chỗ:

- **p10, p11:** tôi lật yaw 180°, còn v1 giữ nguyên hướng của pre-label. Tôi xác định đầu xe trên camera.
- **p13:** tôi giữ box này, còn v1 đã xóa.
- **Box ngoài phạm vi:** v1 có 2 box trong 50 m mà bản của tôi không có.

Một lỗi `checks.py` bắt được: p12 và p15 bị gắn cờ E2 (luật `R_DAY`). Đáy box của p12 ở −0,86 m, của p15 ở −1,32 m, trong khi đáy Car tham chiếu là −1,74 m. Như vậy p12 lơ lửng 0,88 m và p15 lơ lửng 0,42 m. Mở ra thì cả hai đều là box ma (E6), không có xe, và tôi đã xóa. v1 cũng xóa hai box này.

Một lỗi nó bỏ sót: p10 và p11 ngược đầu (E1, yaw lệch khoảng 180°). Hai box này nằm đúng mặt đường, đáy ở −1,76 m, kích thước nằm trong Bảng 4.3, nên luật đo đáy và kích thước không bắt được. Muốn bắt lỗi ngược hướng phải xem camera, hoặc so hướng với các xe cùng làn.

Trên bản đã sửa, `checks.py` còn gắn 1 cờ E2 cho p13 (Cyclist, cách 38,5 m), box tôi giữ lại. Đáy box ở −2,19 m, thấp hơn mức tham chiếu của Cyclist (−1,56 m) 0,63 m. v1 đã xóa box này, nên đây là chỗ tôi còn phân vân.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s01f57 | p1 | Car | 0,967 | Cách 9,2 m. Đáy ở −1,74 m, đúng bằng đáy Car tham chiếu. Kích thước 4,60 × 1,74 × 1,46 m nằm trong Bảng 4.3. Giữ nguyên, khớp v1 (lệch tâm 0,00 m, yaw 0°). |
| s01f57 | p2 | Car | 0,956 | Cách 9,8 m. Đáy ở −1,74 m. Giữ nguyên, khớp v1. |
| s01f57 | p3 | Car | 0,939 | Cách 16,2 m. Đáy ở −1,78 m, lệch 0,04 m. Chỉ bật `occluded` vì bị xe khác che (R-N30-01), không sửa hình học. |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s01f57 | p10 | Car | 0,721 | Cách 22,1 m, ngược đầu. Yaw 1,54 rad đã lật thành 4,69 rad, cùng hướng các xe cùng làn (4,69–4,76 rad). Box bị xe khác che nên bật `occluded`. Lỗi E1 nặng. p11 (score 0,666) bị giống hệt. |
| s01f57 | p12 | Car | 0,639 | Cách 26,3 m. Đáy ở −0,86 m, lơ lửng 0,88 m. Không có xe ở vị trí này. Box ma (E6), đã xóa. |
| s01f57 | p15 | Car | 0,551 | Cách 12,7 m. Đáy ở −1,32 m, lơ lửng 0,42 m. Yaw 1,69 rad ngược chiều dòng xe. Không có xe ở vị trí này. Box ma (E6), đã xóa. |

Tôi tin model với Car trong 20 m có `pp_score` ≥ 0,85. Bằng chứng: cả 6 box thuộc nhóm này (p1–p6) đều giữ nguyên hình học, khớp v1 với lệch tâm 0,00 m và yaw 0°.

Tôi không tin model với box có score < 0,75, nhất là xa hơn 20 m. Bằng chứng: 4 trong 6 box có score < 0,75 phải sửa hoặc xóa (p10, p11, p12, p15). Ngoài ra, model bỏ sót 4 vật có thật mà tôi phải vẽ thêm (E5): một Car ở khoảng 20,6 m, một Truck ở khoảng 34,5 m, một Car ở khoảng 66 m và một Bus ở khoảng 94 m. Hai vật sau nằm ngoài bán kính 50 m nên không tính vào công sửa.

## Ghi chú cách đo

- **Pre-label:** lấy từ `local/pp_L1.json` của Day 24 (PointPillars, `score_thr=0.5`) và lọc riêng frame `s01f57`. Không chạy lại `pp_prelabel.py` bằng `best_config.json` của Day 14, vì máy không có Data-VF.
- **Point cloud:** lấy `s01f57.pcd` từ task CVAT 30 (task L1 của Day 24). Để chạy `checks.py` của Day 24, file PCD được đổi sang BIN có cột intensity bằng 0. `checks.py` không dùng cột này.
- **Phạm vi:** đề yêu cầu xử lý 10 box đầu theo `pp_id` (p1–p10). Tôi xử lý thêm p11, p12 và p15 vì thấy lỗi rõ. Các thay đổi ngoài 10 box đầu là: lật p11, xóa p12, xóa p15.
- **Ngân sách:** T1 không mở box nào thuộc 6 lô hôm nay, nên dùng 0/40 lượt soi.
