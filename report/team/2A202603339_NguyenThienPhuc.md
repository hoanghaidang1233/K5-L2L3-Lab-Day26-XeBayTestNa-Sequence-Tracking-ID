# Báo cáo cá nhân — NguyenThienPhuc-2A202603339

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thiện Phúc
- MSSV: 2A202603339
- Email: 26ai.phucnt4@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng và kích thước ở các frame gối + Viết báo cáo nhóm (`report/team/group_report.md`)

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 cho khúc frame 16–24, kể cả frame gối 16 (nối với khúc 11–16 của Quân).
- Phase 2: gộp Track trong khúc 16–24, nhận `gid` ở frame gối 16 và cấp `gid` mới cho vật xuất hiện lần đầu từ frame 17–24.
- Rà soát hướng và kích thước cuboid ở các frame gối, tổng hợp báo cáo nhóm `report/team/group_report.md` và cập nhật thông tin còn thiếu của nhóm.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và frame 12 cùng cả nhóm để so số vật, lớp, kích thước, hướng; đóng góp quyết định #2 trong `QUYET_DINH.md` (frame 15, xe đạp dựng ở gốc cây → không gán theo guideline).
- **Phase 1 (cuboid):** tự gán khúc 16–24 ở chế độ Shape (`gid` để trống). Bản gốc `nop_bai/p1/goc/5.json` có 102 khối (gồm 80 khối trong khúc 16–24: frame 16–24 lần lượt 11, 10, 11, 8, 8, 9, 8, 8, 7 khối với 48 `Pedestrian`, 32 `Car`; cùng 22 khối hiệu chỉnh frame 0 và 12). Ngoài ra hỗ trợ push hộ tệp Phase 1 của Quân (`nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`) trong commit `a8803d5`.
- **Kiểm chéo & sửa lỗi:** theo biên bản `KIEM_CHEO.md`, xe thùng ngược chiều làn phải ở khúc 16–24 ban đầu gán lớp `Car`, đã sửa thống nhất thành `Van` (7 khối trong `nop_bai/p1/5.json`: 48 `Pedestrian`, 25 `Car`, 7 `Van`), giữ nguyên bản gốc `nop_bai/p1/goc/5.json`.
- **Phase 2 (tracking & `gid`):** `nop_bai/p2/goc/5.json` và `nop_bai/p2/5.json` gồm 12 Track (`gid` 2, 3, 5, 6, 7, 8, 10, 16, 17, 18, 19, 20). Nhận khớp 11/11 `gid` ở frame gối 16 (`gid` 2, 3, 5–8, 10, 16–19); cấp mới `gid` 20 cho `Car` đỗ lề trái (frame 18–24, ghi `nguoi_cap = 5` trong `SO_ID.csv`); đánh dấu `Occluded` cho `gid` 17 (frame 17–20 bị `Van` che), `gid` 18 (frame 19) và `gid` 19 (frame 22); đặt `Outside` cho `gid` 5, 6 (frame 19), `gid` 2 (frame 20), `gid` 16 (frame 23) và `gid` 19 (frame 24). Khi ghép toàn nhóm với `--track` ra `nop_bai/p2/nhom.json`, `khac_biet_p2.csv` đạt 0 lỗi (20 Track liên tục qua cả 25 frame).
- **Báo cáo & hoàn thiện nộp bài:** hoàn thiện báo cáo nhóm `report/team/group_report.md`, cập nhật `TEAM.md` và kiểm tra toàn bộ bài nộp Phase 2 đạt 0 lỗi.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Bản ghép nhóm Phase 2: `nop_bai/p2/nhom.json`
- Ghi nhận khác: `QUYET_DINH.md` (#2), `SO_ID.csv` (`gid` 20 do người 5 cấp), `KIEM_CHEO.md` (dòng Đăng → Phúc), `report/team/group_report.md`, `TEAM.md`, commits `fc97af7`, `a8803d5`

## 5. Tự đánh giá và bài học rút ra

- Bản Phase 1 gốc có lỗi gán nhầm lớp cho xe thùng làn phải (`Car` thay vì `Van`), cho thấy cần thống nhất lớp cho mọi xe lớn ngay từ bước hiệu chỉnh trước khi tách khúc để tránh lệch lớp khi nối Track.
- Ở cuối chuỗi (frame 16–24), một số vật bị xe đi ngược chiều che hoàn toàn trong nhiều frame (như `gid` 17 ở frame 17–20); việc giữ chung một Track và bật `Occluded` ở frame bị che giúp không bị vỡ Track hay nhảy ID.
- Kiểm tra kỹ ranh giới frame gối (frame 16), đặt đúng `Outside` khi vật ra khỏi vùng gán và chạy `tools/ghep.py` sớm giúp phát hiện sai lệch nhanh và giảm công sửa ở cuối buổi.
