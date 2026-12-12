# Báo cáo cá nhân — Trịnh Vinh Khánh

## 1. Thông tin thành viên

- **Họ tên:** Trịnh Vinh Khánh
- **MSSV:** 2A202603220
- **Email:** 26ai.khanhtv2@vinuni.edu.vn
- **STT trong nhóm:** 2
- **Khúc phụ trách:** Frame 3–7
- **Vai trò trong nhóm:** Giữ guideline (`QUYET_DINH.md`).

## 2. Phần việc phụ trách

Tôi phụ trách gán nhãn và xây dựng dữ liệu 3D Bounding Box (Cuboid) cho các đối tượng trong đoạn frame 3–7 của chuỗi dữ liệu LiDAR kết hợp camera.

Bên cạnh công việc annotation, tôi đảm nhận vai trò giữ guideline, chịu trách nhiệm ghi nhận các trường hợp khó, những điểm chưa thống nhất trong quá trình gán nhãn và cập nhật phương án xử lý vào `QUYET_DINH.md` để đảm bảo các thành viên áp dụng cùng một quy chuẩn.

Các nhiệm vụ chính:

- Tham gia hiệu chỉnh và thống nhất cách gán nhãn tại frame 0 và frame 12.
- Gán cuboid cho các đối tượng thuộc frame 3–7 trong Phase 1.
- Kiểm tra lớp đối tượng, kích thước, vị trí, hướng và các thuộc tính của cuboid.
- Phối hợp với các thành viên để xử lý những sai lệch được phát hiện trong quá trình kiểm chéo.
- Tham gia Phase 2, xây dựng Track và gán `gid` cho các đối tượng trong đoạn frame phụ trách.
- Ghi nhận các quyết định về guideline để duy trì tính nhất quán của dữ liệu toàn nhóm.

## 3. Đóng góp cụ thể

### 3.1. Hiệu chỉnh frame 0 và frame 12

Tham gia quá trình hiệu chỉnh dữ liệu ban đầu nhằm thống nhất quy tắc gán nhãn giữa các thành viên.

Đóng góp được ghi nhận trong `QUYET_DINH.md`:

- Tại frame 0, trường hợp xe bus được đưa ra thảo luận về cách phân loại.
- Sau khi thống nhất, nhóm quyết định gán đối tượng này vào lớp `Car`.
- Tôi trực tiếp ghi nhận quyết định này trong sổ quyết định của nhóm.

Việc thống nhất sớm các trường hợp đặc biệt giúp hạn chế tình trạng một đối tượng bị phân loại thành các lớp khác nhau giữa các frame.

### 3.2. Phase 1 – Gán nhãn Cuboid

Thực hiện gán nhãn 3D Bounding Box cho các đối tượng thuộc khúc frame 3–7.

Các công việc bao gồm:

- Xác định đối tượng cần gán nhãn dựa trên ảnh camera và dữ liệu điểm LiDAR.
- Phân loại đối tượng theo các lớp `Car`, `Van`, `Cyclist` và `Pedestrian`.
- Xác định vị trí tâm, kích thước và hướng của cuboid.
- Kiểm tra độ khớp của cuboid với đối tượng trong point cloud.
- Cập nhật các thuộc tính `occlusion`, `truncated` và `uncertain`.

Tệp JSON cá nhân ghi nhận tổng cộng 89 cuboid trong bản gốc và 99 cuboid trong bản sau sửa, bao gồm cả dữ liệu hiệu chỉnh ở frame 0 và frame 12.

### 3.3. Kiểm chéo và sửa lỗi

Trong quá trình kiểm tra chéo, khúc frame 3 của tôi được Hoàng Hải Đăng kiểm tra.

Theo `KIEM_CHEO.md`, có hai đối tượng Car đỗ tại vị trí xấp xỉ (15,7; 6,1) và (24; 6,1) có kích thước cuboid sai lệch trên 15% so với quy chuẩn so sánh của nhóm.

Các sai lệch này được ghi nhận và xác nhận đã sửa.

Tôi cũng được phân công kiểm chéo khúc frame 7–11 của thành viên Trình theo quy trình phối hợp của nhóm.

### 3.4. Phase 2 – Tracking và gán gid

Tham gia giai đoạn tracking bằng cách liên kết các cuboid của cùng một đối tượng qua các frame trong phạm vi phụ trách.

Dữ liệu Phase 2 cá nhân hiện ghi nhận:

- 16 Track.
- Các ID từ `gid=1` đến `gid=16`.
- Mỗi Track có dữ liệu tại frame 3–7.
- Track `gid=15` có hai shape được đánh dấu Occluded.

Việc sử dụng `gid` thống nhất giúp nhận diện cùng một đối tượng xuyên suốt chuỗi frame, hạn chế nhầm lẫn hoặc thay đổi ID giữa các frame.

## 4. Bằng chứng

Các tệp minh chứng trong repository:

- **Bản gốc Phase 1:** `nop_bai/p1/goc/2.json`
- **Bản sau sửa Phase 1:** `nop_bai/p1/2.json`
- **Bản gốc Phase 2:** `nop_bai/p2/goc/2.json`
- **Bản sau sửa Phase 2:** `nop_bai/p2/2.json`
- **Sổ quyết định:** `QUYET_DINH.md`
- **Biên bản kiểm chéo:** `KIEM_CHEO.md`
- **Sổ quản lý ID:** `SO_ID.csv`
- **Quy định phối hợp:** `PHOI_HOP.md`

## 5. Tự đánh giá và bài học rút ra

Qua bài lab, tôi hiểu rõ hơn quy trình xây dựng dữ liệu 3D Bounding Box từ LiDAR kết hợp camera, đặc biệt là yêu cầu đảm bảo tính nhất quán của nhãn và hình dạng cuboid giữa nhiều frame liên tiếp.

Trong quá trình thực hiện, tôi nhận thấy việc gán nhãn không chỉ yêu cầu xác định đúng đối tượng mà còn phải chú ý đến kích thước thực tế, vị trí đáy, hướng của vật thể và mức độ che khuất. Những sai lệch nhỏ ở một frame có thể ảnh hưởng đến chất lượng dữ liệu khi ghép thành chuỗi tracking.

Vai trò giữ guideline giúp tôi rèn luyện khả năng ghi nhận vấn đề, phân tích các trường hợp chưa thống nhất và xây dựng quy tắc chung để các thành viên cùng áp dụng.

Bài học quan trọng nhất là cần lưu giữ bản gốc trước khi hiệu chỉnh, kiểm tra kỹ các frame gối và thống nhất `gid` giữa các thành viên trước khi ghép dữ liệu toàn nhóm.

Tôi cũng nhận thấy cần cải thiện việc cập nhật sổ quyết định, sổ ID và biên bản kiểm chéo ngay khi phát sinh thay đổi để đảm bảo mọi đóng góp đều có bằng chứng rõ ràng, thuận tiện cho việc kiểm tra và đánh giá sau này.