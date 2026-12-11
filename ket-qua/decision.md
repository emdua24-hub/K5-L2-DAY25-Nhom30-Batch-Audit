# Quyết định cho 6 batch · Nhóm Nhom30

> **BẢN NHÁP (P4, 16:55)**: điền xong sau QC, trước 17:25. Các ô `?` chờ kết quả sửa của lo1–lo4 và kết quả QC.

Seed QC: `random.seed("Nhom30")` · lệnh: `python scripts/qc_sample.py draw data --group Nhom30 --fixed ket-qua --out ket-qua/qc.csv` · số box: ?

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | ? | `L-Z` (Cyclist) + `L-XY`, chờ sửa | ? | ? | ? | Trước sửa: đáy Cyclist +0,377 m so với mốc (n=69); Car lệch xy 0,263 m |
| lo2 | ? | `L-SIZE` (Cyclist) + `L-XY`, chờ sửa | ? | ? | ? | Trước sửa: Cyclist 73,3% trong Bảng 4.3 (n=30); Car lệch xy 0,556 m |
| lo3 | ? | `L-YAW`, chờ xác nhận bằng camera | ? | ? | ? | Trước sửa: 7/17 cặp Cyclist ngược hướng so với Car gần nhất (rate 0,412) |
| lo4 | ? | `L-SIZE` (Car) + `L-Z` (Cyclist), chờ sửa | ? | ? | ? | Trước sửa: Car trung vị 3,54 × 1,49 × 1,27 m, 64,4% trong Bảng 4.3 (n=135); đáy Cyclist +0,421 m |
| lo5 | Release (dự kiến) | `L-NONE`: cảnh báo ban đầu là do 3 box ma (E6), không phải lỗi cả lô | ? | ? | — | Xóa tổng cộng 5 box ma E6: P4 xóa 3 Pedestrian (pp_id 487, 611, 885; cây bị nhận là người); P1 tìm thêm 2 box ở vòng 3 (pp_id 634 Pedestrian, 368 Car) và P4 xóa nốt. Sau sửa: script không cảnh báo lo5 (`L-NONE`), 177 box; Pedestrian dài trung vị 0,98 → 0,91 m; người thật `s01f18:p12` được P1 xác minh OK. Lưu ý: Pedestrian chỉ còn n=6, script không xét được class này nữa |
| lo6 | Release (dự kiến) | `L-Z` đã sửa `dz −0,52`; `L-XY` (Car) còn | ? | ? | — | Đáy Car −1,23 → −1,75 m (mốc −1,74), Cyclist −0,89 → −1,41 m (mốc −1,56). `L-XY` Car còn 0,372 m theo hướng x âm, giống lo1 và lo2, nên nghi lỗi chung của model hoặc sai số của cách đo |

Luật quyết định nhóm dùng: giữ luật trong README. Quyết định áp cho lô sau sửa (`final_file`). Phép sửa làm lô tệ hơn thì hoàn tác. Bằng chứng mỏng hoặc mẫu QC dưới 8 box thì Hold. Lỗi lặp giống nhau ở nhiều lô của cùng model thì ghi vào báo cáo lỗi model và vẫn Release. Lỗi cả lô còn lại sau sửa thì Rework. Các trường hợp còn lại, kể cả còn lỗi lẻ, thì Release.
