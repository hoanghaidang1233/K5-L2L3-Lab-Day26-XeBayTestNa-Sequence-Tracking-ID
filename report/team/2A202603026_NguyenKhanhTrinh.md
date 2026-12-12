# Báo cáo cá nhân — NguyenKhanhTrinh-2A202603026

## 1. Thông tin thành viên

- Họ tên: Nguyễn Khánh Trình
- MSSV: 2A202603026
- Email: 26ai.trinhnk@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 cho khúc frame 7–11, kể cả hai frame gối 7 (với Khánh) và 11 (với Quân).
- Phase 2: gộp Track trong khúc 7–11, nhận `gid` ở frame 7 và cấp `gid` mới cho vật xuất hiện lần đầu trong khúc.
- Giữ sổ ID: quản lý `SO_ID.csv` (gid, lớp, mô tả, frame đầu/cuối, người cấp) và đối chiếu sổ với `gid` thực tế trong các tệp Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 cùng nhóm, so số vật, lớp, kích thước, hướng; các quy ước chốt được Khánh ghi vào `QUYET_DINH.md`.
- **Phase 1 (cuboid):** bản gốc `nop_bai/p1/goc/3.json` có 76 khối ở chế độ Shape, `gid` để trống: frame 7–11 lần lượt 13, 13, 16, 17, 17 khối (56 Pedestrian, 11 Car, 5 Truck, 4 Van).
- **Kiểm chéo & sửa lỗi:** khúc 7–11 được kiểm chéo ra các lỗi (ghi trong `KIEM_CHEO.md`): xe bus gán Truck trái `QUYET_DINH.md` #1; xe làn phải ở frame 7 gán Car, khác lớp Van ở frame 8–11 và mũi khối ngược hướng; thiếu Cyclist (frame 7–11), thiếu 3 Pedestrian ở x ≈ 33 (frame 7–8) và Car đỗ (31,6; 6,3) ở frame 9–11; 4 Pedestrian ở x < 0 nằm sau xe, không thấy trong camera nên đã xóa. Tất cả đã sửa trong `nop_bai/p1/3.json`, bản `goc/` giữ nguyên.
- **Phase 2 (tracking & `gid`):** `nop_bai/p2/goc/3.json` có 17 Track, mỗi frame 7–11 có 16 vật. Nhận `gid` 1–16 ở frame 7 (khớp 16/16 với khúc trước), cấp mới `gid` 17 cho Car đỗ xuất hiện từ frame 9. `gid` 14 (Pedestrian) đặt Outside từ frame 9; `gid` 15 đặt Occluded ở frame 7 và 9, giữ một Track. Frame gối 11 khớp 16/16 `gid` với khúc của Quân.
- **Sổ ID:** đối chiếu `SO_ID.csv` (20 gid) với các tệp Phase 2 đã có (người 1, 3, 4, frame 0–16): 19/19 gid có trong dữ liệu đều đúng lớp, đúng frame đầu và vị trí lúc xuất hiện; frame cuối khớp với mọi gid kết thúc trước frame 16; không có `gid` nào trong dữ liệu mà thiếu trong sổ. `gid` 20 (Car xuất hiện frame 18, người 5 cấp) và frame cuối sau frame 16 chờ đối chiếu khi có tệp Phase 2 của Khánh và Phúc.

**Công cụ AI:** phần đối chiếu `gid` ở frame gối, kiểm `SO_ID.csv` với các tệp Phase 2 và chép tệp vào `nop_bai/` được làm với hỗ trợ của Claude. Việc gán khối và gộp Track trong CVAT là tự làm.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv` (gid 17 do người 3 cấp), `KIEM_CHEO.md` (các dòng Đăng → Trình), commit `7c6b0eb` (Phase 1), `4b17a6d` (Phase 2)

## 5. Tự đánh giá và bài học rút ra

- Bản Phase 1 gốc thiếu 5 vật (Cyclist, 3 Pedestrian, 1 Car đỗ) và có 4 khối thừa sau xe: cần đối chiếu ảnh camera cho từng khối, vật không có trong ảnh thì không gán (chỉ dùng `truncated` khi vật bị mép ảnh cắt).
- Lớp phải thống nhất theo cả Track: một vật gán khác lớp ở 1 frame (Car/Van) sẽ vỡ Track ở Phase 2.
- Với vai giữ sổ ID, cần ghi sổ ngay khi mỗi người cấp `gid` mới, thay vì dồn cuối buổi; đối chiếu sổ với dữ liệu bằng frame gối giúp phát hiện tráo ID sớm.
