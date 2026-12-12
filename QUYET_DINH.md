# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | 0, xe bus | gán nhãn nào cho xe bus ? | gán nhãn Car | Khánh |
| 2 | 15, xe đạp dựng ở gốc cây | có gán nhãn không ? | không gán | Phúc |
| 3 | 3–24, xe thùng ngược chiều làn phải (y ≈ 3,5) | Car hay Van? | Van (ảnh là xe thùng chở khách, cỡ ~4,6 × 2,1 × 2,1 m); một lớp cho cả chuỗi | Đăng |
| 4 | cả chuỗi | Tính 40 m từ đâu? | Từ vị trí xe ghi hình ở từng frame (tọa độ là tọa độ thế giới, xe chạy ~0,77 m/frame), không tính từ gốc tọa độ | Đăng |
| 5 | 7–11, người ở x < 0 | Gán người phía sau xe? | Không gán: không thấy trong ảnh camera (camera nhìn phía trước) | Đăng |
| 6 | cả chuỗi, Pedestrian | Kích thước chung? | 0,65 × 0,7 × 1,73 m cho mọi Pedestrian, giữ đáy chạm đất | Đăng |
| 7 | frame gối 3, 7, 11, 16 | Hai người lệch kích thước/hướng | Mỗi vật một kích thước (trung vị cả chuỗi), hướng theo chiều di chuyển; tại frame gối người sau dùng đúng khối của người trước | Đăng |
| 8 | 0–15, Pedestrian bên phải (19,7;−9,2) → (22,4;−9,2) | Người mất ở frame 4–9 rồi hiện lại có phải người cũ? | Cùng một người (đi đều ~0,25 m/frame, đúng chỗ dự đoán): giữ gid 15, frame còn < 10 điểm (4, 7, 9) bật Occluded | Đăng |
| 9 | 9–24, Car trái (31,6;6,3) | Mất ở frame 17–20 (0–2 điểm, bị Van che) rồi hiện lại ở frame 21 | Cùng một xe: giữ gid 17, frame 17–20 bật Occluded | Đăng |
| 10 | Phase 2, mọi Track | Kích thước, hướng thay đổi giữa frame | Một Track một kích thước (trung vị), xe giữ một hướng, người theo hướng đi cả đoạn; frame hụt giữa Track nội suy, < 10 điểm thì Occluded | Đăng |
