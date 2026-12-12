# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: XeBayTestNa
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm chia 5 khúc theo bảng nhóm 5 trong `PHOI_HOP.md` (0–3, 3–7, 7–11, 11–16, 16–24), gối 1 frame ở 3, 7, 11, 16.
Sau hiệu chỉnh, nhóm chốt các quy ước trong `QUYET_DINH.md`: xe bus gán `Car` (#1), xe đạp dựng không gán (#2), xe thùng ngược chiều làn phải là `Van` cho cả chuỗi (#3),
khoảng cách 40 m tính từ vị trí xe ghi hình ở từng frame vì point cloud ở tọa độ thế giới và xe chạy ~0,77 m/frame (#4), không gán người phía sau xe (#5),
một cỡ chung cho Pedestrian 0,65 × 0,7 × 1,73 m (#6), và tại frame gối người sau dùng đúng khối của người trước (#7).

Phần rà soát chỗ lệch, thống nhất lớp/kích thước/hướng ở các frame gối, bổ sung vật bị sót và tạo Track + `gid` Phase 2 được trưởng nhóm thực hiện với sự hỗ trợ của công cụ AI (Claude Code) theo cho phép đã có;
bản gốc cá nhân Phase 1 trong `nop_bai/p1/goc/` giữ nguyên bản tự gán của từng người.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 67 | 0 | kích thước lệch quá 15% (Pedestrian mỗi người một cỡ) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | — (gid cấp từ một danh sách vật thống nhất trong `SO_ID.csv`) |

## 4. Ba ca khó nhất

1. **Lớp của hai xe lớn (frame 0–24).** Xe bus phía trước bị gán `Car` (Khánh, Quân) và `Truck` (Trình); xe thùng ngược chiều làn phải bị gán `Van` (Khánh) và `Car` (Đăng, Trình, Quân, Phúc). Nhóm chốt bus là `Car` theo QUYET_DINH #1 và xe thùng là `Van` theo ảnh camera và kích thước ~4,6 × 2,1 × 2,1 m (#3).
2. **Mốc 40 m (frame 15–24, gid 3, 18, 19).** Nếu đo từ gốc tọa độ thì xe bus và hai người ở bến xe (x ≈ 50) bị coi là quá 40 m. Point cloud ở tọa độ thế giới và xe ghi hình chạy ~18 m trong 25 frame, nên nhóm đo từ vị trí xe ở từng frame và giữ các khối này (#4).
3. **Vật bị che rồi hiện lại (gid 15 và gid 17).** Người bên phải mất ở frame 4–9 và Car tấp lề trái mất ở frame 17–20 (bị Van che, 0–2 điểm). Nhóm giữ một Track, một `gid` và bật `Occluded` ở frame không còn điểm (#8, #9).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Ghi rõ trong `GUIDELINE.md` rằng 40 m tính từ xe ghi hình ở từng frame, không phải từ gốc tọa độ.
- Chốt sẵn một cỡ Pedestrian và cỡ từng xe lớn ngay ở buổi hiệu chỉnh, để các khúc không lệch kích thước ở frame gối.
- Chốt lớp cho mọi xe lớn (bus, xe thùng) ở frame 0 trước khi chia khúc.
- Gán ở chế độ Shape cho Phase 1; kiểm tra bảng Objects không có `CUBOID TRACK` trước khi xuất.
- Chạy `tools/ghep.py` thử sớm (khi mới có 2–3 tệp) để phát hiện lệch ở frame gối trước hạn Phase 1.
