# Báo cáo cá nhân · Day 25

- Họ và tên: Phạm Huỳnh
- MSSV: 2A202603135 (ghi `03135` trong `TEAM.md`)
- Mã vai: P4

## Phần việc

Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` (T6); kiêm tên tệp, slide `present.pdf`, `group_report.md`

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo6 | Đọc `batch_report.json` + `flags.csv` của lo6: nghi `L-Z` (box nổi ~0,5 m), `L-XY` Car có thể là cảnh báo nhầm |
| 2 · Mở box và sửa | lo5 | Mở 3 box Pedestrian vừa bị E2 vừa bị E3 (`s01f18:p21`, `s02f33:p4`, `s05f19:p7`); sửa riêng class Pedestrian nếu xác nhận |
| 3 · Xác minh sau sửa | lo3, lo4 | |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | | | |
| Lô của tôi ở vòng 1 (lo6) | Nghi mạnh lỗi cả lô `L-Z`: cả lô bị nổi lên khoảng 0,5 m. Đây là lô lệch độ cao rõ nhất trong 6 lô. Cảnh báo `L-XY` của Car thì chưa tin, có thể là cảnh báo nhầm. | Hai quy tắc độc lập cùng chỉ ra `L-Z`. (1) So với mốc README: đáy box Car trung vị −1,23 m, cao hơn mốc −1,74 m là +0,51 m (n=128); Cyclist −0,89 m, cao hơn mốc −1,56 m là +0,67 m (n=59). (2) So với mặt đất quanh box: Car +0,518 m (n=117), Cyclist +0,555 m (n=56). Cả hai đều gấp đôi ngưỡng 0,25 m. Các lô khác thấp hơn nhiều: Car lo1 +0,113, lo4 +0,041, lo5 +0,143 (so mặt đất). `flags.csv`: 135/143 cảnh báo của lo6 là E2 (Car 91, Cyclist 40, Pedestrian 4), rải đều cả 6 frame (17–29 box mỗi frame). Lỗi lặp trên mọi class và mọi frame, nên là lỗi cả lô, không phải lỗi lẻ. Về `L-XY`: Car lệch 0,372 m, theo hướng x âm. lo1 (0,263 m) và lo2 (0,556 m) cũng lệch Car theo hướng x âm. Cyclist lo6 chỉ lệch 0,019 m. LiDAR chỉ quét được mặt xe hướng về cảm biến, nên tâm các điểm tự nhiên lệch khỏi tâm box. Vì vậy có thể đây là sai số của cách đo, hoặc lỗi chung của model, không riêng lo6. | Vòng 2 (P1): mở 3 box (2 Car E2 lệch nặng nhất + 1 Cyclist ngẫu nhiên, seed `Nhom30`), xem view bên và camera để xác nhận box nổi trên mặt đường. Nếu đúng thì sửa cả lô bằng `fix_lot.py --dz -0.5` (có thể −0,52 đến −0,55 theo số đo mặt đất), rồi chạy lại `batch_checks.py --fixed`: kỳ vọng độ lệch Car và Cyclist < 0,25 m và số E2 giảm mạnh. Chưa sửa `L-XY`. Nhờ P2 in thêm độ lệch x/y Car của lo3, lo4, lo5: nếu lô nào cũng lệch x âm cỡ đó thì `L-XY` là sai số của cách đo hoặc lỗi model, ghi vào báo cáo lỗi model, không sửa riêng lo6. Vòng 3 (P2): mở 2 box khác để xác minh sau sửa. |
| Lô của tôi ở vòng 2 (lo5) | *(Trước khi mở box)* Đồng ý với P3: nghi lỗi chỉ ở Pedestrian, chưa đủ để gọi là lỗi cả lô. Car và Cyclist trông ổn. | `flags.csv` có 74 cảnh báo cho lo5. Pedestrian: 7 box E2 + 3 box E3, trên tổng 10 Pedestrian, tức 7/10 box nổi. Đây là tỉ lệ cao nhất trong 6 lô (các lô khác chỉ có 2–5 Pedestrian E2). Ba box bị cả E2 lẫn E3: `s01f18:p21`, `s02f33:p4`, `s05f19:p7`. Car có 36 E2 + 10 E6 nhưng trung vị đáy box chỉ cao hơn mặt đất 0,143 m (dưới ngưỡng 0,25 m), nên đây là lỗi lẻ rải rác, không phải lệch cả class. | Mở 3 box Pedestrian ở trên (tính vào ngân sách lo5: 3 lượt vòng 2, 2 lượt xác minh, 2 lượt dự phòng). Ở mỗi box, xem view bên xem chân có chạm mặt đường không, và xem dài có quá 0,9 m không. Nếu cả 3 cùng lỗi: sửa `fix_lot.py --class Pedestrian --dz -0.49`, và nếu box quá dài thì thêm `--scale-length 0.75` (0,72/0,98, lấy chiều dài trung vị Pedestrian của lo2 làm chuẩn), rồi chạy lại `batch_checks.py --fixed`. Nếu chỉ 1–2 box lỗi: sửa riêng từng box bằng `--only`, ghi là lỗi lẻ. Vì chỉ có 10 Pedestrian (mẫu nhỏ), nếu bằng chứng vẫn mơ hồ thì chọn Hold. |
| Lô của tôi ở vòng 3 (lo3, lo4) | | | |
| Một cảnh báo của script mà tôi cho là nhầm | | | |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | | | |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4):

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   
