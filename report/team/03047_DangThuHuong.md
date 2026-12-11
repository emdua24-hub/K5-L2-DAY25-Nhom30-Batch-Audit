# Báo cáo cá nhân · Day 25

- Họ và tên: Đặng Thu Hương
- MSSV: 2A202603047 (ghi `03047` trong `TEAM.md`)
- Mã vai: P3

## Phần việc

Phụ trách nhật ký: `prelabel_report.md` (T1), `audit_log.csv`, `fix_log.csv`, ngân sách 40 lượt, `model_defect_report.md`, phiếu lỗi (T5)

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo5 | |
| 2 · Mở box và sửa | lo3, lo4 | |
| 3 · Xác minh sau sửa | lo1, lo2 | |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | | | |
| Lô của tôi ở vòng 1 (lo5) | Nghi lỗi chỉ ở Pedestrian, chưa đủ bằng chứng để gọi là lỗi cả lô. Hai cảnh báo `L-Z` và `L-SIZE` của script đều chỉ dựa trên Pedestrian, n=10. Nghiêng về `L-NONE` hoặc Hold. | Car có đáy box cao hơn mặt đất 0,143 m (n=114), Cyclist cao hơn 0,026 m (n=49), cả hai dưới ngưỡng 0,25 m. Car và Cyclist có 100 % box trong Bảng 4.3. Chỉ Pedestrian lệch: đáy box cao hơn mặt đất 0,494 m, 70 % box trong Bảng 4.3, chiều dài trung vị 0,982 m vượt mức tối đa 0,9 m. | Vòng 2 (P4) mở 2–3 box Pedestrian, xem view bên và camera xem box có lơ lửng hoặc quá dài không. So Pedestrian với các lô khác (ví dụ `lo2`: dài 0,72 m, 100 % trong Bảng 4.3). Báo P2 lọc cảnh báo theo n ≥ 10. |
| Lô của tôi ở vòng 2 (lo3, lo4) | | | |
| Lô của tôi ở vòng 3 (lo1, lo2) | | | |
| Một cảnh báo của script mà tôi cho là nhầm | | | |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | | | |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4):

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   
