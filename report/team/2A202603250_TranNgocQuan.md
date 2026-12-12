# Báo cáo cá nhân — TranNgocQuan-2A202603250

## 1. Thông tin thành viên

- Họ tên: Trần Ngọc Quân
- MSSV: 2A202603250
- Email: (Quân bổ sung)
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 cho khúc frame 11–16, kể cả hai frame gối 11 (với Trình) và 16 (với Phúc).
- Phase 2: Track và `gid` cho khúc 11–16, nhận `gid` ở frame 11 và cấp `gid` mới cho vật xuất hiện lần đầu trong khúc.
- QC: biên bản kiểm chéo `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 cùng nhóm để so số vật, lớp, kích thước, hướng.
- **Phase 1 (cuboid):** tự gán khúc 11–16, bản gốc `nop_bai/p1/goc/4.json` có 66 khối ở chế độ Shape (frame 11–16 lần lượt 13, 13, 11, 10, 10, 9 khối; 37 Pedestrian, 26 Car, 3 Cyclist). Tệp được Phúc push hộ trong commit `a8803d5`.
- **Kiểm chéo & sửa lỗi:** khúc 11–16 được kiểm chéo ra các lỗi (ghi trong `KIEM_CHEO.md`, dòng Đăng → Quân): xe thùng làn phải gán Car, khác lớp Van đã chốt (QUYET_DINH #3); thiếu 3 Pedestrian ở x ≈ 15,5 (frame 11–14) khi còn trong camera; 2 Pedestrian lề trái ở frame 15 bị chép nhầm vị trí từ frame 11 (chỉ còn 1 điểm LiDAR); thiếu 2 Pedestrian ở x ≈ 50 (frame 15–16, cách xe dưới 40 m). Các lỗi được trưởng nhóm sửa trong `nop_bai/p1/4.json`, bản `goc/` giữ nguyên.
- **Phase 2 (tracking & `gid`):** do bận, phần Track và `gid` của khúc 11–16 được trưởng nhóm (Đăng) làm thay với hỗ trợ của công cụ AI (Claude Code). `nop_bai/p2/4.json` có 17 Track và 1 khối 1-frame (gid 13, giữ `CUBOID SHAPE` có `gid`). Nhận `gid` 1–13, 15–17 ở frame 11 (khớp 16/16 với khúc Trình), cấp mới `gid` 18, 19 cho hai Pedestrian ở bến xe xuất hiện từ frame 15; đặt Outside cho gid 1, 9 (frame 13), gid 4, 12 (frame 14), gid 11 (frame 15), gid 15 (frame 16). Frame gối 16 khớp 11/11 `gid` với khúc Phúc.
- **QC:** phần kiểm chéo Phase 2 trong `KIEM_CHEO.md` (so `gid` ở frame 3, 7, 11, 16; thử tráo ID; kiểm kích thước, lớp, số điểm) do trưởng nhóm làm thay, ghi rõ "Đăng (thay Quân)".

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json` (tự gán), `nop_bai/p2/goc/4.json` (trưởng nhóm tạo thay)
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md` (các dòng → Quân và các dòng P2), `SO_ID.csv` (gid 18, 19 do người 4 cấp), commit `a8803d5` (Phase 1), `293da33` (Phase 2)

## 5. Tự đánh giá và bài học rút ra

- Bản Phase 1 gốc gán sai lớp xe thùng (Car thay vì Van) và thiếu một số Pedestrian ở gần mép camera và ở xa: cần soi ảnh camera cho mọi vật trong 40 m, kể cả vật nhỏ ở xa.
- Lỗi chép nhầm khối từ frame khác (frame 15) cho thấy cần tua lại từng frame và đối chiếu khối với đám điểm trước khi xuất.
- Do không tham gia được Phase 2 và vai QC, phần này phụ thuộc vào trưởng nhóm; lần sau cần báo sớm để nhóm chia lại việc kịp thời.
