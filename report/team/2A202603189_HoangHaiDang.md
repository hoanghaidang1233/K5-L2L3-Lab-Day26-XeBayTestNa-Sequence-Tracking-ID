# Báo cáo cá nhân — HoangHaiDang-2A202603189

## 1. Thông tin thành viên

- Họ tên: Hoàng Hải Đăng
- MSSV: 2A202603189
- Email: 26ai.danghh2@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Quản lý repo nhóm: dựng khung (`TEAM.md`, chép `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` ra gốc), mời thành viên, chia vai và khúc frame theo bảng nhóm 5 trong `PHOI_HOP.md`.
- Gán cuboid Phase 1 cho khúc frame 0–3 và cấp `gid` đầu tiên (1–16) ở Phase 2.
- Chạy `tools/ghep.py` cho Phase 1 và Phase 2, xử lý các dòng trong `khac_biet_p1.csv` / `khac_biet_p2.csv`, chạy `tools/kiem_tra.py`, commit mốc `Phase 1` và tổng hợp bài nộp.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** cùng nhóm so số vật, lớp, kích thước, hướng; theo dõi các quy ước được ghi vào `QUYET_DINH.md`.
- **Phase 1 (cuboid):** tự gán 12 vật ở frame 0–3 (9 Pedestrian, 2 Car đỗ, 1 Car ở frame 4). Lúc đầu lỡ gán ở chế độ Track nên đã đổi sang Shape từng frame trước khi nộp; bản gốc nằm ở `nop_bai/p1/goc/1.json` (44 khối).
- **Kiểm chéo & sửa lỗi:** ghép thử khi đủ 5 tệp, phát hiện 67 chỗ lệch ở các frame gối 3, 7, 11, 16 (thiếu vật, khác lớp, lệch kích thước/hướng) và lỗi riêng từng khúc (người phía sau xe, khối chép nhầm frame). Sửa trong các tệp `nop_bai/p1/<số>.json` (không đụng `goc/`), ghi 15 dòng vào `KIEM_CHEO.md`, thêm quyết định #3–#7 vào `QUYET_DINH.md`, ghép lại còn 0 chỗ lệch và commit `Phase 1`. Khúc của mình được bổ sung 3 vật bị sót (Van, xe bus, Cyclist) và chỉnh cỡ Pedestrian theo chuẩn chung.
- **Phase 2 (tracking & `gid`):** cấp `gid` 1–16 cho các vật trong frame 0–3; lập danh sách 20 vật cho `SO_ID.csv`; chốt hai ca bị che rồi hiện lại (gid 15: người bên phải frame 4–9; gid 17: Car bị Van che frame 17–20) giữ một Track và bật `Occluded` (#8, #9); ghép `--track` được 20 Track, `khac_biet_p2.csv` không còn lỗi.

**Công cụ AI:** phần rà soát chỗ lệch giữa các khúc, đếm điểm LiDAR để kiểm tra vật bị sót, chỉnh thống nhất lớp/kích thước/hướng và tạo Track + `gid` Phase 2 được làm với hỗ trợ của Claude Code (theo cho phép đã có). Các quyết định gán nhãn được ghi trong `QUYET_DINH.md` và mình giải thích được từng quyết định.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm: `nop_bai/p1/nhom.json` (commit `Phase 1`, `5af0cdb`), `nop_bai/p2/nhom.json`
- Ghi nhận khác: `QUYET_DINH.md` (#3–#10), `SO_ID.csv` (gid 1–16 do người 1 cấp), `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Khúc của mình ban đầu thiếu 3 vật và cỡ Pedestrian không đều (dài 0,41–1,07 m); cần soi đủ ảnh camera và chốt cỡ chuẩn ngay từ buổi hiệu chỉnh.
- Point cloud của bài ở tọa độ thế giới và xe ghi hình di chuyển, nên mốc 40 m phải tính từ vị trí xe ở từng frame; hiểu sai chỗ này sẽ xóa nhầm vật hợp lệ ở cuối chuỗi.
- Ghép thử sớm (khi mới có 2–3 tệp) giúp phát hiện lệch ở frame gối trước hạn Phase 1, đỡ dồn việc sửa vào cuối.
- Phase 1 phải gán ở chế độ Shape; kiểm tra bảng Objects không có `CUBOID TRACK` trước khi xuất.
