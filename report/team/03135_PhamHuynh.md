# Báo cáo cá nhân · Day 25

- Họ và tên: Phạm Huỳnh
- MSSV: 2A202603135 (ghi `03135` trong `TEAM.md`)
- Mã vai: P4

## Phần việc

Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` (T6); kiêm tên tệp, slide `present.pdf`, `group_report.md`

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo6 | Đọc `batch_report.json` + `flags.csv` của lo6: nghi `L-Z` (box nổi ~0,5 m), `L-XY` Car có thể là cảnh báo nhầm |
| 2 · Mở box và sửa | lo5 | Mở 3 box Pedestrian vừa bị E2 vừa bị E3 (pp_id 487, 611, 885): cả 3 là cây bị nhận nhầm (E6). Đã xóa 3 box bằng `fix_lot.py --drop`, tạo `lo5_fixed.json`; không dùng `--dz` cho cả class |
| 3 · Xác minh sau sửa | lo3, lo4 | |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | | | |
| Lô của tôi ở vòng 1 (lo6) | Nghi mạnh lỗi cả lô `L-Z`: cả lô bị nổi lên khoảng 0,5 m. Đây là lô lệch độ cao rõ nhất trong 6 lô. Cảnh báo `L-XY` của Car thì chưa tin, có thể là cảnh báo nhầm. | Hai quy tắc độc lập cùng chỉ ra `L-Z`. (1) So với mốc README: đáy box Car trung vị −1,23 m, cao hơn mốc −1,74 m là +0,51 m (n=128); Cyclist −0,89 m, cao hơn mốc −1,56 m là +0,67 m (n=59). (2) So với mặt đất quanh box: Car +0,518 m (n=117), Cyclist +0,555 m (n=56). Cả hai đều gấp đôi ngưỡng 0,25 m. Các lô khác thấp hơn nhiều: Car lo1 +0,113, lo4 +0,041, lo5 +0,143 (so mặt đất). `flags.csv`: 135/143 cảnh báo của lo6 là E2 (Car 91, Cyclist 40, Pedestrian 4), rải đều cả 6 frame (17–29 box mỗi frame). Lỗi lặp trên mọi class và mọi frame, nên là lỗi cả lô, không phải lỗi lẻ. Về `L-XY`: Car lệch 0,372 m, theo hướng x âm. lo1 (0,263 m) và lo2 (0,556 m) cũng lệch Car theo hướng x âm. Cyclist lo6 chỉ lệch 0,019 m. LiDAR chỉ quét được mặt xe hướng về cảm biến, nên tâm các điểm tự nhiên lệch khỏi tâm box. Vì vậy có thể đây là sai số của cách đo, hoặc lỗi chung của model, không riêng lo6. | Vòng 2 (P1): mở 3 box (2 Car E2 lệch nặng nhất + 1 Cyclist ngẫu nhiên, seed `Nhom30`), xem view bên và camera để xác nhận box nổi trên mặt đường. Nếu đúng thì sửa cả lô bằng `fix_lot.py --dz -0.5` (có thể −0,52 đến −0,55 theo số đo mặt đất), rồi chạy lại `batch_checks.py --fixed`: kỳ vọng độ lệch Car và Cyclist < 0,25 m và số E2 giảm mạnh. Chưa sửa `L-XY`. Nhờ P2 in thêm độ lệch x/y Car của lo3, lo4, lo5: nếu lô nào cũng lệch x âm cỡ đó thì `L-XY` là sai số của cách đo hoặc lỗi model, ghi vào báo cáo lỗi model, không sửa riêng lo6. Vòng 3 (P2): mở 2 box khác để xác minh sau sửa. |
| Lô của tôi ở vòng 2 (lo5) | **Sau khi mở box:** lo5 không có lỗi cả lô (`L-NONE`). Cảnh báo `L-Z` và `L-SIZE` của Pedestrian là do 3 box ma (E6, cây bị nhận là người) kéo trung vị lên. Sau khi xóa 3 box này, script không còn cảnh báo cho lo5. Nghiêng về Release, chờ vòng 3 và QC. Lưu ý: Pedestrian chỉ còn 7 box (dưới n=10) nên script không xét nữa; QC cần soi kỹ Pedestrian. *(Trước khi mở box: đồng ý với P3, nghi lỗi chỉ ở Pedestrian.)* | `flags.csv` có 74 cảnh báo cho lo5. Pedestrian: 7 box E2 + 3 box E3, trên tổng 10 Pedestrian, tức 7/10 box nổi. Đây là tỉ lệ cao nhất trong 6 lô (các lô khác chỉ có 2–5 Pedestrian E2). Ba box bị cả E2 lẫn E3: `s01f18:p21`, `s02f33:p4`, `s05f19:p7`. Car có 36 E2 + 10 E6 nhưng trung vị đáy box chỉ cao hơn mặt đất 0,143 m (dưới ngưỡng 0,25 m), nên đây là lỗi lẻ rải rác, không phải lệch cả class. | Mở 3 box Pedestrian ở trên (tính vào ngân sách lo5: 3 lượt vòng 2, 2 lượt xác minh, 2 lượt dự phòng). Ở mỗi box, xem view bên xem chân có chạm mặt đường không, và xem dài có quá 0,9 m không. Nếu cả 3 cùng lỗi: sửa `fix_lot.py --class Pedestrian --dz -0.49`, và nếu box quá dài thì thêm `--scale-length 0.75` (0,72/0,98, lấy chiều dài trung vị Pedestrian của lo2 làm chuẩn), rồi chạy lại `batch_checks.py --fixed`. Nếu chỉ 1–2 box lỗi: sửa riêng từng box bằng `--only`, ghi là lỗi lẻ. Vì chỉ có 10 Pedestrian (mẫu nhỏ), nếu bằng chứng vẫn mơ hồ thì chọn Hold. **Kết quả:** đã mở 3 box (3 lượt, ghi `audit_log.csv`); cả 3 là cây, nên đã xóa (ghi `fix_log.csv`). Trước → sau: Pedestrian n 10 → 7, dài trung vị 0,98 → 0,91 m, đáy −1,33 → −1,38 m (mốc −1,46), cảnh báo Pedestrian 10 → 4 (E3 3 → 0); lo5 từ `L-Z`+`L-SIZE` → `L-NONE`. Vòng 3 (P2): mở 2 Pedestrian còn lại (ví dụ `s01f18:p12`, `s01f40:p29`) để xác nhận là người thật. Lưu ý: sau khi xóa, số thứ tự box trong frame bị dịch (`s02f33:p18` → `p17`, `s05f19:p31` → `p30`). Báo P3 đưa "model nhận cây thành Pedestrian, điểm tin cậy ~0,2" vào phiếu lỗi model. |
| Lô của tôi ở vòng 3 (lo3, lo4) | | | |
| Một cảnh báo của script mà tôi cho là nhầm | `lo5 L-Z` và `L-SIZE` (Pedestrian) là cảnh báo nhầm về lỗi cả lô. Không phải cả class Pedestrian bị nổi hay quá dài; chỉ có 3 box ma kéo trung vị. | Trước khi sửa: Pedestrian n=10, đáy box cao hơn mặt đất +0,494 m, dài trung vị 0,98 m, 70% trong Bảng 4.3. Ba box dài 1,17 / 1,43 / 1,21 m, điểm tin cậy ~0,2, khi mở ra đều là cây. Xóa 3 box thì lo5 thành `L-NONE`, dài trung vị 0,91 m. | Đề xuất P2: quy tắc cả lô nên bỏ qua box có điểm tin cậy < 0,3, hoặc yêu cầu n ≥ 20 cho class nhỏ. Với n=10, chỉ 3 box ngoại lai đã đủ kéo trung vị vượt ngưỡng. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo5 s01f18:p21` (pp_id 487): trước khi mở, tôi coi đây là người thật chỉ bị nổi, định giữ box và chỉ hạ `dz`. Xem kỹ lại thì phải xóa. | Box dài 1,17 × rộng 0,87 × cao 1,86 m, đáy −1,07 m (mốc Pedestrian −1,46). Trên camera là thân cây, không có người. | Ghi vào phiếu lỗi model: model nhận vật đứng thẳng cao ~1,8 m (cây, cột) thành Pedestrian với điểm tin cậy thấp. |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Vẫn phân vân về `lo6 L-XY` (Car lệch 0,372 m theo hướng x âm). Sau khi P1 sửa `dz −0,52`, `L-Z` đã hết (đáy Car −1,75 so với mốc −1,74), nhưng `L-XY` vẫn còn. Car ở lo1 và lo2 cũng lệch x âm, nên tôi nghiêng về sai số của cách đo (LiDAR chỉ quét mặt xe hướng về cảm biến) hơn là lỗi riêng lo6. Cần chờ đáp án T7 để đối chiếu.

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4): Với lo5, trước khi mở box tôi định sửa cả class Pedestrian bằng `--dz -0.49` (coi như lỗi `L-Z` cả class). Mở 3 box thì thấy cả 3 là cây bị nhận nhầm thành người (E6), nên tôi đổi sang chỉ xóa 3 box đó. Nếu hạ cả class xuống 0,49 m, 7 Pedestrian thật sẽ bị đẩy xuống dưới mặt đường.

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   Lỗi cả lô là cùng một độ lệch lặp trên gần hết box của một class, ở mọi frame, nên trung vị cả class bị dịch theo. Lỗi một box chỉ làm vài box ngoại lai, trung vị gần như không đổi. Ví dụ `L-Z` ở lo6: đáy box Car trung vị −1,23 m so với mốc −1,74 m (+0,51 m, n=128), Cyclist +0,67 m (n=59). So với mặt đất quanh box: Car +0,518 m, Cyclist +0,555 m. 135/143 cảnh báo của lo6 là E2, rải đều cả 6 frame. Ngược lại, lo5 có 3 box Pedestrian ma (E6): đó là lỗi một box, xóa đi là hết cảnh báo. Người khác xác minh bằng cách chạy `python src/batch_checks.py data` và xem dòng `lo6 | Car`, cột `base`.

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   Giữ phép sửa khi chỉ số cả lô tiến về mốc, không sinh cảnh báo mới, và box khác (chưa mở trước đó) xem lại cũng đúng. Hoàn tác nếu chỉ số xấu đi hoặc box khác bị sai theo. Ví dụ lo5: xóa 3 box ma Pedestrian. Trước → sau: dài trung vị 0,98 → 0,91 m, đáy box −1,33 → −1,38 m (mốc −1,46), cảnh báo Pedestrian 10 → 4, E3 3 → 0, lô từ `L-Z`+`L-SIZE` → `L-NONE`. Với lo6, P1 sửa `dz −0,52` làm đáy Car từ −1,23 → −1,75 m (mốc −1,74). Xác minh: vòng 3 mở ít nhất 2 box khác với box đã mở ở vòng 2 (lo5: `s01f18:p12`, `s01f40:p29`), xem view bên đáy box chạm mặt đường và camera đúng là người. Ghi `opened=Y`, `pass=3` trong `audit_log.csv`.

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   Chọn **Hold** và giữ Hold đến lúc nộp, vì mẫu QC dưới 8 box là chưa đủ bằng chứng. Xem hết 7 box đó trong `qc.csv` (lệnh rút mẫu tự bù từ lô khác cho đủ 60). Ghi `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"` và `root_cause` trong `ket-qua/diagnosis.json`, ghi lý do và số thực tế trong `ket-qua/decision.md`.
