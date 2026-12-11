# Báo cáo cá nhân · Day 25

- Họ và tên: Nguyễn Quốc Việt
- MSSV: 2A202603224 (ghi `03224` trong `TEAM.md`)
- Mã vai: P2

## Phần việc

Phụ trách script: `src/batch_checks.py`, `fix_lot.py`, `batch_report.json`, `script_note.md` (T3); giữ máy chung đủ 6 lô

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo3, lo4 | Đọc `batch_report.json`/`flags.csv`: `lo3` bật `L-YAW` Cyclist (7/17=0,412); `lo4` bật `L-SIZE` Car mạnh (in_table 0,644) và `L-Z` Cyclist (delta +0,421 m, ground +0,213 m). Bàn giao box cần mở/xác minh cho Vòng 2. |
| 2 · Mở box và sửa | lo1, lo2 | |
| 3 · Xác minh sau sửa | lo6 | |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | (P3 đo trên `s01f57`, P2 giữ máy chung) Pre-label tiết kiệm công đáng kể nhưng vẫn cần soi thủ công các lỗi hướng/box ma. | Theo báo cáo nhóm: `s01f57` giữ 11/sửa 2/xóa 2/thêm 2 (công 3,6 so với 15 box). `checks.py` bắt E2/E6 (`p12,p15`) nhưng bỏ sót E1 (`p10,p11` lệch yaw ~180°) và E5. | Khi audit 6 lô phải xác nhận `L-YAW` bằng camera (script không bắt E1); dùng ngân sách 40 lượt có chọn lọc. |
| Lô của tôi ở vòng 1 (lo3, lo4) | **`lo3`:** Chưa kết luận lỗi cả lô, nghi `L-YAW` mức tín hiệu (nghiêng `L-NONE`/Hold đến khi có camera). **`lo4`:** Nghi mạnh **`L-SIZE` trên Car** (chưa sửa vòng này); `L-Z` Cyclist chưa đủ chứng cứ lỗi cả lô. | **`lo3`:** `batch_rule_yaw` 7/17 cặp Cyclist gần Car ≤8 m lệch >135° (rate 0,412 > 0,40); ví dụ `s01f33:p6` lệch 165° vs Car `p31`, `s03f14:p17` lệch 177° vs Car `p4`. `flags.csv`: E2 Car 30, Cyclist 15. **`lo4`:** `batch_rule_size` Car median 3,54×1,49×1,27 m, `in_table` 0,644 (n=135, ref 4,42×1,80×1,55); `batch_rule_base` Cyclist delta +0,421 m (n=30) nhưng `base-ground` Cyclist +0,213 m (<0,25 m), Car ground +0,091 m. Cờ box: Car E3 48, Car E2 36. | **`lo3`:** mở CVAT, soi camera ≥2 frame cho các cặp nghi ngược; nếu không đồng loạt thì ghi E1/lỗi lẻ, không kết luận L-YAW cả lô. **`lo4`:** Vòng 2 mở ≥3 box Car (nhiều frame) xem góc bên/điểm LiDAR/camera xác nhận nhỏ đồng loạt hay lệch lẻ; chưa sửa cả lô ở vòng này, chỉ ghi nhận bằng chứng để nhóm quyết định. |
| Lô của tôi ở vòng 2 (lo1, lo2) | | | |
| Lô của tôi ở vòng 3 (lo6) | | | |
| Một cảnh báo của script mà tôi cho là nhầm | `lo3` `L-YAW` (chưa đủ để gọi lỗi cả lô). | Rate 0,412 nhưng chỉ 17 cặp Cyclist gần Car; có thể do giao lộ/đường 2 chiều. Plan yêu cầu xác nhận camera ≥2 box/frame. | Soi camera `s01f33:p6`, `s03f14:p17`; nếu không đồng loạt thì kết luận không phải `L-YAW` cả lô. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | | | |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Phân vân với `lo3`: số liệu yaw vượt ngưỡng nhưng mẫu nhỏ (17 cặp), nên chưa đổi từ "tín hiệu" sang "lỗi cả lô" cho tới khi có bằng chứng camera.

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4):

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   Lỗi cả lô lặp có hệ thống trên nhiều box/cả class và có thể xử lý bằng một phép biến đổi; lỗi một box chỉ lệch cục bộ. VD `L-SIZE` ở `lo4`: Car median 3,54×1,49×1,27 m (n=135), in_table 0,644 < 0,80 (ref 4,42×1,80×1,55 m), đo từ `batch_report.json`.

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   Giữ khi chỉ số lô cải thiện và box xác minh khớp; hoàn tác khi xấu đi. VD nếu sửa `lo4` Car (scale về ref), cần so trước/sau: in_table Car từ 0,644 và median 3,54×1,49×1,27 m tiến về ngưỡng Bảng 4.3/ref, rồi mở ≥2 box Car khác ngoài box đã dùng để quyết định sửa để kiểm tra fit LiDAR/mặt đất.

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   Chọn **Hold** (không đủ bằng chứng QC), ghi `qc_shortfall`/số box thực tế trong `ket-qua/qc.csv` và nêu lý do thiếu mẫu trong `ket-qua/decision.md` (và `diagnosis.json` nếu quyết định cuối là Hold/Rework), không claim Release.
