# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | Đăng → Khánh | 3 | 2 Car đỗ (15,7;6,1) và (24;6,1) | kích thước lệch > 15% so với người 1 | ✅ |
| P1 | Đăng → Đăng | 0–3 | Van, xe bus, Cyclist | thiếu khối | ✅ |
| P1 | Đăng → Đăng | 0–3 | 9 Pedestrian | kích thước lệch > 15% | ✅ |
| P1 | Đăng → Trình | 7–11 | xe bus (y ≈ 0,4) | gán Truck, trái QUYET_DINH #1 | ✅ |
| P1 | Đăng → Trình | 7 | xe làn phải (y ≈ 3,5) | gán Car, khác lớp với Van ở frame 8–11; hướng mũi khối ngược (0 thay vì π) | ✅ |
| P1 | Đăng → Trình | 7–11 | Cyclist (y ≈ 4) | thiếu khối | ✅ |
| P1 | Đăng → Trình | 7–8 | 3 Pedestrian (x ≈ 33) | thiếu khối | ✅ |
| P1 | Đăng → Trình | 7–11 | 4 Pedestrian ở x < 0 | phía sau xe, không thấy trong camera | ✅ đã xóa |
| P1 | Đăng → Quân | 11–16 | xe làn phải | gán Car, khác lớp (Van) | ✅ |
| P1 | Đăng → Quân | 11–14 | 3 Pedestrian (x ≈ 15,5) | thiếu khối khi còn trong camera | ✅ |
| P1 | Đăng → Quân | 15 | 2 Pedestrian lề trái (y ≈ 8,3) | khối chép nhầm từ frame 11 (1 điểm LiDAR) | ✅ |
| P1 | Đăng → Quân | 15–16 | 2 Pedestrian ở x ≈ 50 | thiếu ở frame 15–16 (cách xe < 40 m) | ✅ |
| P1 | Đăng → Phúc | 16–24 | xe làn phải | gán Car, khác lớp (Van) | ✅ |
| P1 | Đăng → cả nhóm | 0–11 | 2 Pedestrian lề trái (y ≈ 8,3) | cả nhóm bỏ sót frame 0–10 | ✅ |
| P1 | Đăng → Trình | 9–11 | Car đỗ (31,6;6,3) | Trình thiếu khối | ✅ |
