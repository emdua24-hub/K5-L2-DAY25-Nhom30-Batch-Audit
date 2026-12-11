# Quyết định cho 6 batch · Nhóm Nhom30

Seed QC: `random.seed("Nhom30")` · lệnh: `python scripts/qc_sample.py draw data --group Nhom30 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (lo1 9, lo2 10, lo3 9, lo4 10, lo5 12, lo6 10)

Rút lại lúc 23:22 vì `lo1_fixed.json` được đẩy sau lần rút đầu; mẫu hiện tại khớp `lot_sha256` của 6 tệp cuối.

**Cách chấm QC:** P4 chấm bằng số đo trên tệp cuối: số điểm LiDAR trong box (< 5 → E6), đáy box so với mặt đất quanh box (lệch > 0,3 m → E2; > 0,6 m → `nang`), kích thước so với Bảng 4.3 (→ E3). Box bị E2 được kiểm chéo bằng mặt đất ngay dưới box: nếu thấy ≥ 5 điểm LiDAR dưới đáy box thì đo theo đó, lệch ≤ 0,3 m thì chấm OK (vòng 0–4 m bắt nhầm dốc hoặc vỉa hè); 3 box đổi thành OK (lo3 s01f33:p21, lo4 s05f09:p9, lo6 s01f43:p35). Chưa xem ảnh camera nên không bắt được E1, E4, E8. Từng box có số đo ở cột `note` của `qc.csv`.

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | Rework | `L-XY` đã sửa (dx −0,40, dy +0,35); còn `L-Z` Cyclist | 1 | 3 | model | Đáy Cyclist sau sửa −1,18 so với mốc −1,56 (+0,38 m, n=69), lệch rõ so với lo2/lo5 (≈ mốc). QC: E2 lặp 4/9 box (> 30%), nghĩa là lỗi cả lô còn lại sau sửa |
| lo2 | Release | `L-XY` Car, đã sửa dx −0,55 | 1 | 0 | — | L-XY hết sau sửa; P3 xác minh 2 box. L-SIZE Cyclist (73% trong Bảng 4.3) P2 mở 2 box thấy lỗi lẻ. QC 1/10 lỗi chính |
| lo3 | Release | `L-YAW` Cyclist, đã lật 7 box | 2 | 0 | — | L-YAW hết sau sửa, script L-NONE; P3 xác nhận 3/3 box trên camera. QC: E2 2/9 + E3 1/9, dưới ngưỡng 30%, lỗi rải rác |
| lo4 | Hold | `L-SIZE` Car, đã phóng 1,16; còn `L-Z` Cyclist | 2 | 0 | model | Car sau sửa 4,11×1,72×1,48 m, L-SIZE hết. Cyclist vẫn +0,42 m (n=30), giống lo1 (+0,38) nên có thể là lỗi chung của model với Cyclist; QC E2 2/10. Hold vì `batch_report_sau_sua.json` vẫn cảnh báo L-Z Cyclist |
| lo5 | Release | `L-NONE` (cảnh báo do box ma) | 1 | 1 | — | Xóa 5 box ma E6 → script L-NONE; QC 2/12 lỗi chính, rải rác |
| lo6 | Hold | `L-Z` cả lô, đã sửa dz −0,52 | 0 | 4 | model | Đáy Car −1,23 → −1,75 (mốc −1,74). Nhưng QC E2 4/10, cả 4 `nang` (s03f57:p5 kiểm chéo thấy nổi thật 0,62 m): một phép dz cho cả lô chưa khớp từng box. L-XY Car 0,37 m còn lại, giống lo1/lo2 |

Luật quyết định nhóm dùng: giữ luật trong README và gợi ý của `qc_sample.py summary` (một mã lặp > 30% mẫu → lỗi cả lô còn lại). Có một điểm đổi: khi QC và `batch_report_sau_sua.json` mâu thuẫn (lo6), hoặc lỗi còn lại có thể là lỗi chung của model (lo4), nhóm chọn Hold thay vì Rework, vì QC chấm bằng số đo chưa có camera xác nhận. lo1 chọn Rework vì cả script lẫn QC cùng chỉ ra L-Z Cyclist còn lại sau sửa.
