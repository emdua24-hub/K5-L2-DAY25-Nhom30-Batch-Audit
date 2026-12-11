# TEAM · Day 25

- Mã nhóm: Nhom30
- Lớp: K5-L2

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân. `labkit` chỉ nhận MSSV toàn chữ số, nên nhóm ghi 5 số cuối (MSSV đầy đủ dạng `2A2026xxxxx`).

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 03108 | Đỗ Quang Tùng | P1 | Phụ trách hướng dẫn: `audit_plan.md` (T2), mã lỗi, luật quyết định, nguyên nhân gốc, `diagnosis.json`; kiêm nhắc giờ, đổi vòng |
| 03224 | Nguyễn Quốc Việt | P2 | Phụ trách script: `src/batch_checks.py`, `fix_lot.py`, `batch_report.json`, `script_note.md` (T3); giữ máy chung đủ 6 lô |
| 03047 | Đặng Thu Hương | P3 | Phụ trách nhật ký: `prelabel_report.md` (T1), `audit_log.csv`, `fix_log.csv`, ngân sách 40 lượt, `model_defect_report.md`, phiếu lỗi `tickets/TK-*.md` (T5) |
| 03135 | Phạm Huỳnh | P4 | Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` (T6); kiêm tên tệp, slide `present.pdf`, `group_report.md` |

## Chia vòng

**Nhóm 3 người**

| Vòng | P1 | P2 | P3 |
| --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5, lo6 |
| 2 · Mở box và sửa | lo5, lo6 | lo1, lo2 | lo3, lo4 |
| 3 · Xác minh sau sửa | lo3, lo4 | lo5, lo6 | lo1, lo2 |

**Nhóm 4 người**

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

**Nhóm 5 người**

| Vòng | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

| Vai trò | Thành viên |
| --- | --- |
| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | P1 · Đỗ Quang Tùng |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | P2 · Nguyễn Quốc Việt |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | P3 · Đặng Thu Hương |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` | P4 · Phạm Huỳnh |
| Thành viên thứ 5: nhắc giờ, đổi vòng, tên tệp, slide | Nhóm 4 người: P1 nhắc giờ, đổi vòng; P4 tên tệp, slide |

**Máy giữ task CVAT (vòng 1):** P1 lo1, lo2 · P2 lo3, lo4 + máy chung đủ 6 lô · P3 lo5 · P4 lo6.

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
