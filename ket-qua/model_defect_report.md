# Báo cáo lỗi model · Nhóm Nhom30

## 1. Tóm tắt

Có 5 trong 6 lô mang lỗi cả lô. Năm lỗi này khác nhau và mỗi lô chỉ có một kiểu:

| Lô | Lỗi | Phạm vi | Đã sửa |
| --- | --- | --- | --- |
| `lo1` | `L-XY`, dịch khoảng 0,5 m | cả lô | dx −0,40, dy +0,35 |
| `lo2` | `L-XY` | chỉ Car | dx −0,55 |
| `lo3` | `L-YAW`, ngược 180° | 7/38 Cyclist | lật đúng 7 box đó |
| `lo4` | `L-SIZE`, Car nhỏ còn khoảng 0,86 lần | chỉ Car | phóng to 1,16 lần, giữ đáy |
| `lo6` | `L-Z`, box lơ lửng khoảng 0,52 m | cả lô | dz −0,52 |

`lo5` không có lỗi cả lô, chỉ có 5 box ma lẻ và nhóm đã xóa từng box.

Sau khi sửa, các chỉ số lệch của từng lô đã về ngang với các lô sạch (số liệu ở mục 3 và trong `fix_log.csv`). Lỗi lẻ của model vẫn còn ở mọi lô: box ma trên cây, Cyclist ngược đầu, và box đặt sai độ cao ở xa.

## 2. Lỗi theo class × khoảng cách × batch

Mỗi ô ghi `số box bị gắn cờ / tổng số box`, dạng **pre-label gốc → tệp cuối**. Chỉ tính box trong bán kính 50 m.

- Nguồn của cột "gốc": `ket-qua/flags.csv`, chạy `python src/batch_checks.py data --flags ket-qua/flags.csv` trên pre-label.
- Nguồn của cột "cuối": chạy cùng lệnh với `--fixed ket-qua`.
- Cờ là cờ từng box của script (E2, E3, E6), chưa phải lỗi đã xác nhận bằng mắt. Ở Day 24, luật đo đáy `R_DAY` của nhóm có nhiều cờ nhầm: 24 cờ nhầm E2 ở vòng 2.

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 10/29 → 11/30 | 22/55 → 21/54 | 24/57 → 23/58 | flags.csv; L-XY: tâm điểm − tâm box 0,45 m |
| lo1 | Cyclist | 7/9 → 7/9 | 23/35 → 23/34 | 8/25 → 8/26 | flags.csv; tâm điểm − tâm box 0,35 m |
| lo2 | Car | 1/17 → 1/16 | 3/17 → 2/18 | 4/27 → 8/27 | flags.csv; L-XY Car offset 0,556 m (n=61) |
| lo2 | Cyclist | 0/3 → 0/3 | 5/16 → 5/16 | 4/11 → 4/11 | flags.csv; 73 % box trong Bảng 4.3 |
| lo3 | Car | 4/31 → 4/31 | 6/43 → 6/43 | 23/64 → 23/64 | flags.csv |
| lo3 | Cyclist | 4/9 → 4/9 | 5/15 → 5/15 | 6/14 → 6/14 | flags.csv; ngược hướng so với Car gần: 7/17 → 0/17 |
| lo4 | Car | **17/28 → 11/28** | **24/51 → 15/51** | **24/56 → 13/56** | flags.csv; số mã E3: 49 → 2 |
| lo4 | Cyclist | 3/4 → 3/4 | 10/16 → 10/16 | 1/10 → 1/10 | flags.csv |
| lo5 | Car | 8/29 → 8/29 | 17/36 → 17/35 | 16/58 → 16/58 | flags.csv |
| lo5 | Pedestrian | 2/2 → 0/0 | 3/6 → 2/5 | 2/2 → 1/1 | flags.csv; xóa 4 box ma Pedestrian |
| lo6 | Car | **29/32 → 7/32** | **32/51 → 20/51** | **32/45 → 15/45** | flags.csv; số mã E2: 135 → 78 |
| lo6 | Cyclist | 9/9 → 5/9 | 25/31 → 21/31 | 6/19 → 10/19 | flags.csv |

Ba điều đọc được từ bảng:

- **Model gắn box xa kém hơn box gần.** Ở cả 6 lô, Car 30–50 m vẫn bị gắn cờ 23–40 % sau khi sửa, cao hơn hẳn nhóm < 15 m ở các lô sạch (`lo2` 1/16, `lo3` 4/31). Đây là sai số tự nhiên của model, không phải lỗi cả lô.
- **Cyclist 15–30 m bị gắn cờ nhiều ở mọi lô** (31–68 %), kể cả sau khi sửa. Phần lớn là cờ E2 về đáy box. Cyclist có bánh xe mảnh nên luật đo mặt đất hay báo nhầm, đúng điểm yếu `R_DAY` đã ghi ở Day 24.
- **Hai lô có lỗi theo class Car sửa xong thì giảm cờ rõ nhất:** `lo4` từ 65 xuống 39 box, `lo6` từ 93 xuống 42 box.

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | cảm biến | Car và Cyclist cùng lệch một hướng trên mặt bằng, khoảng (−0,4; +0,35) m: tâm điểm − tâm box là 0,45 m với Car và 0,35 m với Cyclist, trong khi 5 lô khác chỉ 0,02–0,17 m. Mọi class cùng dịch một vectơ, giống lỗi hiệu chuẩn tịnh tiến LiDAR. Tìm phép dịch tốt nhất: Cyclist (−0,40; +0,35), số điểm trong box tăng 97 %. Hai lô đối chứng `lo3`, `lo5` cho (0; 0). Xác nhận ở 2/2 box: `s01f29:p13`, `s05f39:p24`. |
| lo2 | quy trình | Chỉ Car lệch: offset (−0,554; −0,042) m, n=61. Cyclist chỉ lệch 0,09 m và Pedestrian 0,015 m. Lỗi theo một class thì không thể do cảm biến, nên nhiều khả năng do bước hậu xử lý hoặc xuất nhãn của class Car. Xác nhận ở 5 box: 3 box của P2 và 2 box của P3 ở vòng 3. |
| lo3 | model | 7/38 Cyclist ngược 180° so với Car gần, trong khi trục box vẫn khớp đám điểm (lệch trung vị 3°). Model nhận đúng trục của xe đạp nhưng nhầm đầu với đuôi. Các box này có score thấp (0,27–0,59) và nằm xa 18,9–40,2 m. Xác nhận trên camera ở 3/3 box. |
| lo4 | quy trình | Car nhỏ đều cả ba chiều so với 4 lô khác: 1,144 / 1,166 / 1,172 lần. Đáy box vẫn ở −1,70 m như các lô khác, nghĩa là box bị co quanh đáy. Cyclist 100 % trong Bảng 4.3. Một hệ số co áp riêng cho Car, giữ nguyên đáy, là dấu hiệu của bước xử lý sau model. Khi phóng box lên 1,16 lần, số điểm trong box tăng 122,8 % (các lô khác 2,6–26,1 %). |
| lo5 | model (lỗi lẻ) | Không có lỗi cả lô. 3 box Pedestrian ma là cây: `s01f18:p21` (pp_id 487), `s02f33:p4` (pp_id 611), `s05f19:p7` (pp_id 885). Thêm 2 box ma P1 tìm thấy ở vòng 3: `s01f40:p29` (pp_id 634), `s02f33:p1` (pp_id 368). |
| lo6 | cảm biến | Mọi class lơ lửng cùng một khoảng: đáy Car −1,23 m (tham chiếu −1,74 m, lệch +0,51 m), đáy Cyclist −0,89 m (lệch +0,67 m). Sau `dz −0,52`, đáy Car về −1,75 m. Cả lô cùng nâng một độ cao, giống sai độ cao gắn LiDAR so với mặt đường. |

## 4. So với Day 24

**Điểm yếu 1 của Day 24: giữ lại lỗi đáy box (E2) có sẵn trong pre-label.** Ở Day 24, 10/13 dòng E2 có nguồn từ pre-label: "E2 13/30 dòng, 10/13 nguồn PL" trong ĐX-03 của `guideline_v1.md`. Riêng phần L1 còn giữ lại 5 E2 từ pre-label (`member_report_v1.md`).

Hôm nay `lo6` cho thấy cùng kiểu lỗi nhưng ở quy mô cả lô: 135 cờ E2, mọi box lơ lửng khoảng 0,5 m. Khác biệt là Day 24 lỗi do người gán không đo đáy cho từng box, còn ở đây là lỗi hệ thống của nguồn dữ liệu. Vì vậy sửa bằng một phép `dz` hiệu quả hơn sửa tay từng box.

**Điểm yếu 2 của Day 24: box ma trên cây và cột (E6) mà script không bắt được.** Ở Day 24, cả 3/3 box ma của L1 (6244, 6245, 6251) nằm trên thân cây hoặc cột biển báo và có ≥ 5 điểm, nên luật `R_PTS` bỏ sót (`script_report.md`, mục 3).

Hôm nay ở `lo5`, cả 5 box ma đều được tìm bằng cách xem camera, không phải nhờ script. 3 box Pedestrian trong số đó là cây. Cùng nguyên nhân như Day 24: model nhận vật đứng thẳng, cao khoảng 1,7 m, thành người.

**Điểm yếu 3: hướng đầu xe (E1).** Ở Day 24, nhóm chỉ có 1 ca E1, và luật `R_YAW_PCA` báo nhầm 6/7 cờ. Hôm nay lỗi ngược đầu xuất hiện thật: 7 Cyclist ở `lo3`, và 2 Car ở frame T1 `s01f57` (p10, p11).

Cả hai lần, script dựa vào PCA hoặc trục box đều không phân biệt được đầu với đuôi. Ở `lo3`, trục box khớp đám điểm (lệch 3°) mà box vẫn ngược. Muốn bắt lỗi ngược đầu phải xem camera, hoặc so hướng với xe cùng làn.

**Kiểu lỗi giống nhau giữa hai ngày:** E2 về đáy box, E6 box ma, E1 ngược đầu.

**Kiểu lỗi khác nhau:**
- Day 24 có E5 do người gán xóa nhầm xe thật (4/5 dòng) và E8 sai cờ che khuất (10 dòng, phần L4). Đây là lỗi của người, hôm nay không có.
- Hôm nay có `L-XY` và `L-SIZE`, là lỗi biến đổi đồng loạt mà người gán ở Day 24 không gây ra.

## 5. Chưa xem

- **`lo2` Cyclist `L-SIZE`:** script vẫn cảnh báo sau khi sửa, vì chỉ 73 % box trong Bảng 4.3 (n=30). P2 đã mở 2 box có kích thước lạ (`s01f05:p3` 2,45 × 0,78 × 1,15 m; `s01f44:p6` 1,46 × 0,76 × 0,92 m) và coi là lỗi lẻ. Chưa có phép đo so với các lô khác để loại hẳn khả năng lỗi cả lô.
- **Cảnh báo `L-Z` trên Cyclist của `lo1` và `lo4`:** đáy Cyclist ở −1,18 m và −1,14 m, so với tham chiếu −1,56 m. Đo đáy so với mặt đất quanh box chỉ được +0,14 m và +0,19 m, nằm trong khoảng của các lô khác, nên nhóm coi là cảnh báo nhầm. Chưa mở box nào để xem bằng mắt.
- **`lo3`:** trong 7 box Cyclist đã lật, chỉ 3 box được xem trên camera. Còn 4 box chưa xem: `s03f14:p25`, `s03f14:p17`, `s03f45:p29`, `s05f24:p26`.
- **`lo1_fixed.json`:** chưa mở lại box nào sau khi sửa. Hai box xác nhận đều được xem trên bản gốc.
- **Thiếu box (E5) và che khuất (E8):** script không đo hai loại lỗi này, và nhóm không dùng lượt soi để tìm vật bị model bỏ sót.
- **Pedestrian, Truck, Bus và box > 50 m:** mỗi lô chỉ có 2–13 box cho các class này, không đủ mẫu để kết luận. Box > 50 m không tính vào công sửa.
