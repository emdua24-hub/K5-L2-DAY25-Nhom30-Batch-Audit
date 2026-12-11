# Báo cáo cá nhân · Day 25

- Họ và tên: Đặng Thu Hương
- MSSV: 2A202603047 (ghi `03047` trong `TEAM.md`)
- Mã vai: P3

## Phần việc

Phụ trách nhật ký: `prelabel_report.md` (T1), `audit_log.csv`, `fix_log.csv`, ngân sách 40 lượt, `model_defect_report.md`, phiếu lỗi (T5)

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo5 | Đọc `batch_report.json`. Kết luận hai cảnh báo của `lo5` chỉ dựa trên Pedestrian (n=10), chuyển P4 mở box Pedestrian. |
| 2 · Mở box và sửa | lo3, lo4 | Mở 6 box (3 box mỗi lô). `lo4`: phóng Car 1,16 lần, giữ đáy. `lo3`: lật 180° đúng 7 Cyclist bị gắn cờ. |
| 3 · Xác minh sau sửa | lo1, lo2 | Mở 4 box. Giữ phép sửa `dx −0,55` của P2 cho `lo2`. Phát hiện và sửa `L-XY` cho `lo1` (dx −0,40, dy +0,35). |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label tiết kiệm công trên `s01f57`: sửa tốn 3,6 công, vẽ lại từ đầu tốn 15 công, tức tiết kiệm 76 %. Tôi tin model với Car dưới 20 m có score ≥ 0,85, không tin box có score < 0,75. | Sáu box p1–p6 (score 0,87–0,97) khớp bản Day 24 v1, lệch tâm 0,00 m. Bốn trong sáu box có score < 0,75 phải sửa hoặc xóa: p10, p11 ngược đầu; p12, p15 là box ma lơ lửng 0,88 m và 0,42 m. | `p13` (Cyclist, 38,5 m) tôi giữ nhưng Day 24 v1 đã xóa, và `checks.py` báo đáy box thấp hơn mức tham chiếu 0,63 m. Cần xem lại camera. |
| Lô của tôi ở vòng 1 (lo5) | Nghi lỗi chỉ ở Pedestrian, chưa đủ bằng chứng để gọi là lỗi cả lô. Hai cảnh báo `L-Z` và `L-SIZE` của script đều chỉ dựa trên Pedestrian, n=10. Nghiêng về `L-NONE` hoặc Hold. | Car có đáy box cao hơn mặt đất 0,143 m (n=114), Cyclist cao hơn 0,026 m (n=49), cả hai dưới ngưỡng 0,25 m. Car và Cyclist có 100 % box trong Bảng 4.3. Chỉ Pedestrian lệch: đáy box cao hơn mặt đất 0,494 m, 70 % box trong Bảng 4.3, chiều dài trung vị 0,982 m vượt mức tối đa 0,9 m. | Vòng 2 (P4) mở 2–3 box Pedestrian, xem view bên và camera xem box có lơ lửng hoặc quá dài không. So Pedestrian với các lô khác (ví dụ `lo2`: dài 0,72 m, 100 % trong Bảng 4.3). Báo P2 lọc cảnh báo theo n ≥ 10. |
| Lô của tôi ở vòng 2 (lo3, lo4) | `lo4`: `L-SIZE`, Car bị co khoảng 0,86 lần. `lo3`: `L-YAW` trên 7/38 Cyclist, lỗi không phủ cả class. | `lo4`: Car trung vị 3,54 × 1,49 × 1,27 m, so với 4,05 × 1,73 × 1,49 m ở 4 lô khác. Phóng box lên 1,16 lần thì số điểm trong box tăng 122,8 % (lô khác 2,6–26,1 %). 3/3 box mở đều nhỏ hơn xe. `lo3`: 7/17 Cyclist (41 %) ngược hướng Car gần. Trục box lệch đám điểm 3°, tức là lật đúng 180°. Camera xác nhận 3/3 box ngược. | `lo4` sau sửa: trung vị 4,11 × 1,72 × 1,48 m, số điểm tăng khi phóng còn 8,8 %. `lo3`: còn 4/7 box đã lật chưa xem camera (`s03f14:p25`, `s03f14:p17`, `s03f45:p29`, `s05f24:p26`), cần mở ít nhất 2 box. |
| Lô của tôi ở vòng 3 (lo1, lo2) | `lo2`: giữ phép sửa `dx −0,55` của P2. `lo1`: có `L-XY` cả lô, đã sửa `dx −0,40`, `dy +0,35`. | `lo2`: 2/2 box (`s03f33:p4`, `s01f44:p20`) lệch về +x khoảng 0,55 m trên bản gốc. Sau sửa, tâm điểm lệch tâm box 0,11 m. `lo1`: tâm điểm lệch tâm box 0,45 m (Car) và 0,35 m (Cyclist), lô khác 0,02–0,17 m. Phép dịch tốt nhất cho Cyclist là (−0,40; +0,35), số điểm tăng 97 %; lô đối chứng `lo3`, `lo5` cho (0; 0). 2/2 box xác nhận. | Chưa mở box nào trên `lo1_fixed.json`. `lo2` vẫn bị cảnh báo `L-SIZE` trên Cyclist (73 % box trong Bảng 4.3), chưa so với các lô khác. |
| Một cảnh báo của script mà tôi cho là nhầm | `L-Z` trên Cyclist của `lo1` (luật đáy box và luật mặt đất). | Đáy Cyclist trung vị ở −1,18 m, so với tham chiếu −1,56 m, nên script báo lệch 0,377 m. Nhưng đo so với mặt đất quanh box thì đáy chỉ cao +0,14 m, nằm trong khoảng của các lô khác (0 đến +0,19 m), và vẫn có điểm LiDAR thấp hơn đáy box 0,12 m. Mốc −1,56 m là mốc tuyệt đối, không tính độ dốc mặt đường của từng cảnh. | Ghi vào `script_note.md`. Luật đáy box nên so với mặt đất quanh box thay vì mốc tuyệt đối. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `s01f57:p10` (T1, Car, score 0,72) bị ngược đầu, đã lật yaw 1,54 thành 4,69 rad. | Box đặt đúng mặt đường (đáy −1,76 m), kích thước trong Bảng 4.3, `checks.py` không gắn cờ. Chỉ khi xem camera mới thấy đầu xe ngược với mũi tên yaw. Day 24 v1 cũng bỏ sót lỗi này. | Muốn bắt lỗi ngược đầu cần camera, hoặc so hướng với xe cùng làn. Luật PCA hay luật trục box không phân biệt được đầu với đuôi. |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:

Tôi còn phân vân ghi `lo3` là `L-YAW` hay `L-NONE`. Bảy box ngược chỉ là 7/38 Cyclist (18 %) và rải ở 4/6 frame, nên có thể đó là lỗi lẻ của model. Tôi nghiêng về `L-YAW`, vì tỉ lệ ngược trước khi sửa (41 %) cao nhất trong 6 lô và camera xác nhận 3/3 box. *(Viết trước T7; cập nhật sau khi Coach công bố đáp án.)*

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4):

`lo1` từ "không sửa, Hold" sang "sửa `L-XY`, Release". Ở vòng 2, P2 mở 3 box và kết luận chưa đủ chứng cứ cho Z hay XY. Ở vòng 3, tôi đo tâm điểm lệch tâm box 0,45 m (Car), gấp 3 lần các lô khác, rồi mở 2 box Cyclist ở 2 frame khác nhau. Cả 2 box lệch cùng hướng (−x, +y), nên tôi sửa cả lô bằng `dx −0,40`, `dy +0,35`.

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   Lỗi một box chỉ xảy ra ở box đó. Lỗi cả lô là cùng một phép biến đổi lặp trên cả một class, lệch rõ so với các lô khác của cùng model, nên sửa được bằng một phép biến đổi chung.

   Ví dụ `L-SIZE` ở `lo4`: kích thước trung vị của 135 Car là 3,54 × 1,49 × 1,27 m, so với 4,05 × 1,73 × 1,49 m ở `lo1`, `lo3`, `lo5`, `lo6`. Cả ba chiều cùng nhỏ khoảng 0,86 lần (hệ số 1,144 / 1,166 / 1,172), trong khi đáy box vẫn ở −1,70 m như các lô khác. Người khác có thể xác minh: tính trung vị `length`, `width`, `height` của Car trong `data/lo4/prelabel.json` và so với 4 lô kia.

   Ngược lại, box ma trên cây ở `lo5` (`s01f18:p21`) là lỗi một box: các Pedestrian còn lại vẫn là người thật, như `s01f18:p12`.

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   Tôi giữ phép sửa khi chỉ số của lô về ngang các lô sạch và box khác ngoài mẫu đã mở cũng khớp. Nếu chỉ số xấu đi hoặc vượt sang phía ngược lại thì hoàn tác.

   Ví dụ `lo4`: phóng box Car lên 1,16 lần thì số điểm trong box tăng 122,8 % trước khi sửa, còn 8,8 % sau khi sửa. Các lô sạch nằm trong khoảng 2,6–26,1 %, nên phép sửa đã đưa `lo4` về mức bình thường. `batch_checks` cũng hết cờ `L-SIZE`. Chỉ số này không bắt được trường hợp phóng quá tay, vì box quá lớn đã chứa hết điểm của xe nên chỉ số cũng về gần 0. Vì vậy tôi kiểm thêm kích thước trung vị: 4,11 × 1,72 × 1,48 m sau sửa, so với 4,05 × 1,73 × 1,49 m ở các lô khác, lệch dưới 2 %.

   Xác minh trên box khác: mở ít nhất 2 box Car chưa mở ở vòng 2, ở frame khác, trên bản `lo4_fixed.json`. Kiểm tra cạnh box ôm sát đám điểm ở view trên và view bên. Bản sửa không được làm tăng công sửa, nhất là với box vốn đã đúng.

   Ở `lo3`, tôi chọn không lật cả class Cyclist, vì phép đó làm tỉ lệ Cyclist ngược Car gần tăng từ 7/17 thành 10/17, vượt khoảng 0–37 % của các lô khác.

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   Nhóm chọn **Hold** và giữ Hold đến lúc nộp. Lý do: QC cần ít nhất 8 box mỗi lô, 7 box là mẫu quá nhỏ để Release.

   - **`ket-qua/diagnosis.json`:** ghi `qc_shortfall` cho lô đó, ví dụ `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`, kèm `root_cause` hợp lệ (`nhãn`, `model`, `cảm biến` hoặc `quy trình`). Hold thiếu `root_cause` chỉ được nửa điểm.
   - **`ket-qua/qc.csv`:** `qc_sample.py` lấy hết 7 box của lô này và bù từ các lô khác cho đủ 60 box.
   - **`ket-qua/decision.md`:** ghi số box thực tế và lý do thiếu mẫu.
