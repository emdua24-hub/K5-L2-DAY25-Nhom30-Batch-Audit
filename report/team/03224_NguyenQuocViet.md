# Báo cáo cá nhân · Day 25

- Họ và tên: Nguyễn Quốc Việt
- MSSV: 2A202603224 (ghi `03224` trong `TEAM.md`)
- Mã vai: P2

## Phần việc

Phụ trách script: `src/batch_checks.py`, `fix_lot.py`, `batch_report.json`, `script_note.md` (T3); giữ máy chung đủ 6 lô

| Vòng | Lô | Việc |
| --- | --- | --- |
| 1 · Đọc báo cáo script | lo3, lo4 | Đọc `batch_report.json`/`flags.csv`: `lo3` bật `L-YAW` Cyclist (7/17=0,412); `lo4` bật `L-SIZE` Car mạnh (in_table 0,644) và `L-Z` Cyclist (delta +0,421 m, ground +0,213 m). Bàn giao box cần mở/xác minh cho Vòng 2. |
| 2 · Mở box và sửa | lo1, lo2 | Đã tạo/đẩy prelabel task CVAT: `lo1` task 33 (220 box), `lo2` task 34 (145 box) trên http://localhost:8080. Mở/kiểm CVAT lo1 (`s01f29:p7`, `s01f59:p1`, `s01f29:p11`) và lo2 (Car `s01f05:p4`, `s03f33:p2`, `s05f28:p4` + Cyclist `s01f05:p3`, `s01f44:p6`); nhắn P3 ghi `audit_log.csv`. Chốt: lo1 không sửa (L-NONE). lo2 sửa Car cả lô `--dx -0.55` (giữ nguyên lô Cyclist). |
| 3 · Xác minh sau sửa | lo5, lo6 | Xác minh sau merge/fix: lo6 (sau P1 `dz=-0.52`) kiểm `s01f43:p2` Car, `s02f34:p1` Car (2 frame khác, pass=3) -> OK, đáy bám mặt đất, giữ fix. lo5 (sau P4 drop 5 box ma E6) kiểm `s01f18:p12`, `s01f18:p31` Pedestrian -> người thật, không hạ dz cả class (Ped n=6), giữ L-NONE. Đã cập nhật audit/fix log và regen `batch_report_sau_sua.json`. |

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | (P3 đo trên `s01f57`, P2 giữ máy chung) Pre-label tiết kiệm công đáng kể nhưng vẫn cần soi thủ công các lỗi hướng/box ma. | Theo báo cáo nhóm: `s01f57` giữ 11/sửa 2/xóa 2/thêm 2 (công 3,6 so với 15 box). `checks.py` bắt E2/E6 (`p12,p15`) nhưng bỏ sót E1 (`p10,p11` lệch yaw ~180°) và E5. | Khi audit 6 lô phải xác nhận `L-YAW` bằng camera (script không bắt E1); dùng ngân sách 40 lượt có chọn lọc. |
| Lô của tôi ở vòng 1 (lo3, lo4) | **`lo3`:** Chưa kết luận lỗi cả lô, nghi `L-YAW` mức tín hiệu (nghiêng `L-NONE`/Hold đến khi có camera). **`lo4`:** Nghi mạnh **`L-SIZE` trên Car** (chưa sửa vòng này); `L-Z` Cyclist chưa đủ chứng cứ lỗi cả lô. | **`lo3`:** `batch_rule_yaw` 7/17 cặp Cyclist gần Car ≤8 m lệch >135° (rate 0,412 > 0,40); ví dụ `s01f33:p6` lệch 165° vs Car `p31`, `s03f14:p17` lệch 177° vs Car `p4`. `flags.csv`: E2 Car 30, Cyclist 15. **`lo4`:** `batch_rule_size` Car median 3,54×1,49×1,27 m, `in_table` 0,644 (n=135, ref 4,42×1,80×1,55); `batch_rule_base` Cyclist delta +0,421 m (n=30) nhưng `base-ground` Cyclist +0,213 m (<0,25 m), Car ground +0,091 m. Cờ box: Car E3 48, Car E2 36. | **`lo3`:** mở CVAT, soi camera ≥2 frame cho các cặp nghi ngược; nếu không đồng loạt thì ghi E1/lỗi lẻ, không kết luận L-YAW cả lô. **`lo4`:** Vòng 2 mở ≥3 box Car (nhiều frame) xem góc bên/điểm LiDAR/camera xác nhận nhỏ đồng loạt hay lệch lẻ; chưa sửa cả lô ở vòng này, chỉ ghi nhận bằng chứng để nhóm quyết định. |
| Lô của tôi ở vòng 2 (lo1, lo2) | (CVAT đã kiểm tra, P2 chốt sửa) **`lo1`:** `L-NONE`/Hold, không sửa cả lô. **`lo2`:** chốt sửa **`L-XY` Car** cả lô; `L-SIZE` Cyclist (in_table 0.733) giữ nguyên (dấu hiệu không đồng nhất/lệch lẻ). | Task CVAT: lo1=33 (220 box), lo2=34 (145 box). lo1 kiểm `s01f29:p7` Cyclist (1.719×0.662×1.749, E2), `s01f59:p1` (1.906×0.733×1.819, E2), `s01f29:p11` Car (4.052×1.685×1.435, E2) — ground không bật cờ, không đủ chứng cứ Z/XY đồng loạt. lo2 kiểm Car `s01f05:p4`,`s03f33:p2`,`s05f28:p4` và Cyclist `s01f05:p3` (2.45×0.778×1.145, E2+E3), `s01f44:p6` (1.458×0.759×0.924, E2+E3). Evidence trước sửa: lo2 Car offset `[-0.554,-0.042]`, mag 0.556 m (n=61); Cyclist in_table 0.733. | Đã áp `fix_lot.py --class Car --dx -0.55` cho lo2 (82 box) -> `ket-qua/lo2_fixed.json`. Chạy lại check: lo2 hết cờ `L-XY` Car, còn `L-SIZE` Cyclist (in_table 0.733). Gửi P3 ghi `audit_log.csv` (pass=2,P2) và `fix_log.csv`. Vòng 3 cần xác minh >=2 box Car khác. |
| Lô của tôi ở vòng 3 (lo5, lo6) | **`lo6`:** giữ fix `L-Z` (dz=-0.52), không sửa thêm. **`lo5`:** giữ `L-NONE`, không hạ dz cả class Pedestrian. | **`lo6`:** mở `s01f43:p2` Car, `s02f34:p1` Car (2 frame khác, pass=3). Trước sửa Car base median -1.23 m, sau sửa -1.75 m (delta -0.52 m, ref -1.74 m); `batch_report_sau_sua.json` hết cờ L-Z, còn L-XY. **`lo5`:** mở `s01f18:p12`, `s01f18:p31` Pedestrian (khác box P4 đã drop). Cả 2 là người thật, fit hợp lý; sau drop còn Ped n=6 nên không đủ cơ sở sửa cả class. | Không tạo file fix mới. lo6 còn L-XY chờ P1/P4 quyết định; lo5 giữ L-NONE chờ QC. |
| Một cảnh báo của script mà tôi cho là nhầm | `lo3` `L-YAW` (chưa đủ để gọi lỗi cả lô). | Rate 0,412 nhưng chỉ 17 cặp Cyclist gần Car; có thể do giao lộ/đường 2 chiều. Plan yêu cầu xác nhận camera ≥2 box/frame. | Soi camera `s01f33:p6`, `s03f14:p17`; nếu không đồng loạt thì kết luận không phải `L-YAW` cả lô. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo2 `s01f44:p6` (Cyclist) | Nhìn vị trí có vẻ chấp nhận được nhưng size bất thường 1.458×0.759×0.924 m (E2+E3), lệch nhỏ so pattern Cyclist; nghi box lẻ, không đủ cơ sở sửa cả lô. | Đối chiếu thêm box Cyclist khác ở lo2; nếu chỉ lẻ thì ghi lỗi box-level, không áp `L-SIZE` cả lô. |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Phân vân với `lo3`: số liệu yaw vượt ngưỡng nhưng mẫu nhỏ (17 cặp), nên chưa đổi từ "tín hiệu" sang "lỗi cả lô" cho tới khi có bằng chứng camera.

Một quyết định tôi đã đổi sau khi mở box (đưa vào slide 4): V2 chốt sửa `lo2` Car bằng `--dx -0.55` (L-XY, n=61, offset mag 0.556 m) và không sửa `lo1`/Cyclist lo2 vì chứng cứ chưa đồng loạt. V3 xác nhận giữ fix `lo6` (dz=-0.52, Car base -1.23 -> -1.75 m, ref -1.74 m) và giữ `lo5` L-NONE (không hạ dz Pedestrian, n=6 sau drop).

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   Lỗi cả lô lặp có hệ thống trên nhiều box/cả class và có thể xử lý bằng một phép biến đổi; lỗi một box chỉ lệch cục bộ. VD `L-SIZE` ở `lo4`: Car median 3,54×1,49×1,27 m (n=135), in_table 0,644 < 0,80 (ref 4,42×1,80×1,55 m), đo từ `batch_report.json`.

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   Giữ khi chỉ số lô cải thiện và box xác minh khớp; hoàn tác khi xấu đi. VD nếu sửa `lo4` Car (scale về ref), cần so trước/sau: in_table Car từ 0,644 và median 3,54×1,49×1,27 m tiến về ngưỡng Bảng 4.3/ref, rồi mở ≥2 box Car khác ngoài box đã dùng để quyết định sửa để kiểm tra fit LiDAR/mặt đất.

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   Chọn **Hold** (không đủ bằng chứng QC), ghi `qc_shortfall`/số box thực tế trong `ket-qua/qc.csv` và nêu lý do thiếu mẫu trong `ket-qua/decision.md` (và `diagnosis.json` nếu quyết định cuối là Hold/Rework), không claim Release.
