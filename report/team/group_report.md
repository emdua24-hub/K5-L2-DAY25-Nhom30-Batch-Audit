# Báo cáo nhóm · Day 25

- **Mã nhóm:** Nhom30 · Lớp K5-L2 · nhóm 4 người
- **Phân công:** xem [TEAM.md](../../TEAM.md). P1 hướng dẫn và kế hoạch, P2 script, P3 nhật ký và phiếu lỗi, P4 QC và quyết định.
- **Ngân sách:** đã dùng 31/40 lượt mở box (lo1 5, lo2 7, lo3 3, lo4 3, lo5 8, lo6 5), xem [audit_log.csv](../../ket-qua/audit_log.csv).

## Bảng 6 lô

| Lô | Chẩn đoán ban đầu (script) | Phép sửa giữ lại | Sau sửa (`batch_report_sau_sua.json`) | QC (60 box, seed `Nhom30`) | Quyết định |
|---|---|---|---|---|---|
| lo1 | `L-Z` Cyclist +0,38 m; `L-XY` Car 0,45 m, Cyclist 0,35 m | dx −0,40, dy +0,35 cả lô (P3) | L-XY hết; còn L-Z Cyclist | 9 box: E2 4/9 | **Rework** (model) |
| lo2 | `L-XY` Car 0,556 m (n=61); `L-SIZE` Cyclist 73% trong Bảng 4.3 | Car dx −0,55 (P2) | L-XY hết; còn L-SIZE Cyclist (lỗi lẻ) | 10 box: 1 lỗi chính | **Release** |
| lo3 | `L-YAW` Cyclist: 7/17 cặp ngược Car gần | Lật 180° đúng 7 box script gắn cờ (P3), 3/3 box xác nhận trên camera | L-NONE | 9 box: E2 2/9, E3 1/9 | **Release** |
| lo4 | `L-SIZE` Car 3,54×1,49×1,27 m, 64% trong Bảng 4.3; `L-Z` Cyclist +0,42 m | Car phóng 1,16, giữ đáy (P3) | L-SIZE hết; còn L-Z Cyclist | 10 box: E2 2/10 | **Hold** (model) |
| lo5 | `L-Z` + `L-SIZE` Pedestrian (n=10) | Xóa 5 box ma E6: 3 cây bị nhận là người (P4) + 2 box P1 tìm ra ở vòng 3 | L-NONE | 12 box: 2 lỗi chính | **Release** |
| lo6 | `L-Z` cả lô: Car +0,51 m, Cyclist +0,67 m; `L-XY` Car 0,37 m | dz −0,52 cả lô (P1), P2 xác minh 2 box | L-Z hết (đáy Car −1,75, mốc −1,74); còn L-XY Car | 10 box: E2 4/10, cả 4 nặng | **Hold** (model) |

Dẫn chứng chi tiết trong [ket-qua/](../../ket-qua/): [decision.md](../../ket-qua/decision.md), [diagnosis.json](../../ket-qua/diagnosis.json), [fix_log.csv](../../ket-qua/fix_log.csv), [qc.csv](../../ket-qua/qc.csv), [model_defect_report.md](../../ket-qua/model_defect_report.md), [tickets/](../../ket-qua/tickets/).

## Ghi chú về QC
QC chấm bằng số đo trên tệp cuối, chưa xem camera: điểm LiDAR trong box, đáy box so với mặt đất (kiểm chéo bằng mặt đất ngay dưới box) và Bảng 4.3. Vì vậy QC không bắt được E1, E4, E8. Lần rút mẫu đầu bị vô hiệu vì `lo1_fixed.json` được đẩy sau đó; nhóm đã rút lại để khớp `lot_sha256`.

## Kết luận và điều nhóm bỏ sót
- **Cảnh báo của script không phải lúc nào cũng là lỗi cả lô.** Ở lo5, L-Z và L-SIZE Pedestrian là do 3 box ma kéo trung vị (n=10). Nếu sửa `dz` cả class như kế hoạch ban đầu thì sẽ đẩy người thật xuống dưới mặt đường.
- **L-XY Car xuất hiện ở lo1, lo2, lo6 cùng hướng x âm.** Có thể một phần là sai số của cách đo (LiDAR chỉ thấy mặt xe hướng về cảm biến); nhóm chưa kiểm hết.
- **L-Z Cyclist còn ở lo1 (+0,38) và lo4 (+0,42).** Có thể là lỗi chung của model với Cyclist; chưa xem camera để chốt.
- **Bỏ sót:** lo1 được sửa muộn sau khi đã rút QC, phải rút lại; nhóm chưa có slide `present.pdf`; QC chưa xem ảnh camera.
