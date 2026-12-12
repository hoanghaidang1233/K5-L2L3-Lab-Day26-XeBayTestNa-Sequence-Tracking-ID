# Team

## Thông tin nhóm

- Tên nhóm:
- Lớp / Level:
- Repo nhóm: `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`

## Thành viên

Số thứ tự (`STT`) trong bảng này phải khớp với tên tệp cá nhân `1.json`, `2.json`... và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Hoàng Hải Đăng | 2A202603189 | 26ai.danghh2@vinuni.edu.vn | 0–3          | Trưởng nhóm (fork repo, `TEAM.md`, chạy `ghep.py`, nộp form Phase 1) |
|   2 | Khánh  | ...  | ...   | 3–7          | Giữ guideline (`QUYET_DINH.md`) |
|   3 | Nguyễn Khánh Trình | 2A202603026 | 26ai.trinhnk@vinuni.edu.vn | 7–11         | Giữ sổ ID (`SO_ID.csv`) |
|   4 | Trần Ngọc Quân | 2A202603250 | (Quân bổ sung) | 11–16        | QC (`KIEM_CHEO.md`) |
|   5 | Phúc   | ...  | ...   | 16–24        | Kiểm hướng và kích thước + Viết báo cáo (`report/team/group_report.md`) |

Frame gối: 3 (Đăng–Khánh), 7 (Khánh–Trình), 11 (Trình–Quân), 16 (Quân–Phúc).
Kiểm chéo vòng tròn: Đăng → Khánh → Trình → Quân → Phúc → Đăng.

## Cá nhân

Mỗi thành viên đồng thời tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/<MSSV>_<HoTen>.md
```

Ví dụ: `report/team/20241234_NguyenVanAn.md`.

### HoangHaiDang-2A202603189

- **STT & khúc phụ trách:** 1 · frame 0–3
- **Vai trò & phần việc cụ thể:** Trưởng nhóm: fork repo public, mời thành viên, điền `TEAM.md`; chạy `tools/ghep.py` Phase 1 và Phase 2, xử lý `khac_biet_p1.csv` / `khac_biet_p2.csv`; chạy `tools/kiem_tra.py`, commit `Phase 1`, nộp form Phase 1; cấp `gid` đầu tiên ở Phase 2; kiểm chéo khúc của Khánh.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`.

### Khánh-<MSSV>

- **STT & khúc phụ trách:** 2 · frame 3–7
- **Vai trò & phần việc cụ thể:** Giữ guideline: ghi ca khó và cách chốt khi hiệu chỉnh frame 0/12 và khi có bất đồng vào `QUYET_DINH.md`; nhận `gid` ở frame 3; kiểm chéo khúc của Trình.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`, các dòng trong `QUYET_DINH.md`.

### Trình-2A202603026

- **STT & khúc phụ trách:** 3 · frame 7–11
- **Vai trò & phần việc cụ thể:** Giữ sổ ID: quản lý `SO_ID.csv` (gid, lớp, mô tả, frame đầu/cuối, người cấp), theo dõi `gid` qua các frame nối; nhận `gid` ở frame 7; kiểm chéo khúc của Quân.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`, `SO_ID.csv`.

### TranNgocQuan-2A202603250

- **STT & khúc phụ trách:** 4 · frame 11–16
- **Vai trò & phần việc cụ thể:** QC: tổ chức kiểm chéo vòng tròn, ghi biên bản `KIEM_CHEO.md` (frame, vật, vấn đề, trạng thái sửa); tua Color by → Instance kiểm chỗ nối Phase 2; nhận `gid` ở frame 11; kiểm chéo khúc của Phúc.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`, `KIEM_CHEO.md`.

### Phúc-<MSSV>

- **STT & khúc phụ trách:** 5 · frame 16–24
- **Vai trò & phần việc cụ thể:** Kiểm hướng và kích thước ở các frame gối (lệch > 15% kích thước, > 15° hướng) và trong `khac_biet*.csv`; viết `report/team/group_report.md`; nhận `gid` ở frame 16; kiểm chéo khúc của Đăng.
- **Bằng chứng:** `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`, `report/team/group_report.md`.
