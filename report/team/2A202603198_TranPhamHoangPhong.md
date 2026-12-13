# Báo cáo cá nhân — Trần Phạm Hoàng Phong (2A202603198)

## 1. Thông tin thành viên

- Họ tên: Trần Phạm Hoàng Phong
- MSSV: 2A202603198
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv` — quản lý duy nhất dãy `gid` toàn nhóm)
- Nhánh Git phụ trách: `feat/stt3-phong-so-id`

## 2. Phạm vi và nguồn

Đoạn phụ trách gồm 5 frame (7–11) trong chuỗi 25 frame LiDAR/RGB. Bản gốc lấy từ backup Task 1. Công việc rà ảnh, đo điểm, chỉnh cuboid và nối Track có Codex hỗ trợ. Số liệu dưới đây ghi nhận kết quả trên bản xuất CVAT, đã đối chiếu với bản STT 4 ở commit 7899058.

## 3. Cuboid và tracking

| Frame | P1 trước QA | P1 sau QA | P2 hiện diện, kể cả Occluded |
|---:|---:|---:|---:|
| 7 | 16 | 14 | 15 |
| 8 | 17 | 15 | 15 |
| 9 | 16 | 13 | 14 |
| 10 | 17 | 13 | 13 |
| 11 | 17 | 12 | 12 |
| **Tổng** | **83** | **67** | **69** |

Bản QA loại 5 nhãn Truck trên xe buýt và 15 khối người đi bộ ngoài mép camera, bổ sung xe đỗ xa gid 16 ở frame 7–10. Số điểm trong cuboid xe này lần lượt là 36, 17, 16, 12 và 7 ở frame 7–11. Frame 11 thiếu điểm để giữ Shape. Trong bản ghép, ID 16 hiện lại ở frame 18.

15 Track kế thừa ID từ bản bàn giao của Vinh, dùng kích thước cố định trong đoạn. Hai keyframe Occluded giữ ID 13 ở frame 7 (8 điểm) và ID 17 ở frame 9 (3 điểm). Đây là cách xử lý vùng dưới 10 điểm theo quyết định đã ghi của STT 2. Mốc Outside sau frame 11 giới hạn tệp cá nhân.

## 4. Bằng chứng và bàn giao

- [P1 gốc, 83 Shape](../../nop_bai/p1/goc/3.json) và [P1 sau QA, 67 Shape](../../nop_bai/p1/3.json).
- [P2 gốc](../../nop_bai/p2/goc/3.json) và [P2 làm việc](../../nop_bai/p2/3.json) xuất từ Task 3.
- [Task 1 gốc](http://localhost:8080/tasks/1), [Task 2 sau QA](http://localhost:8080/tasks/2), [Task 3 tracking](http://localhost:8080/tasks/3).
- [Sổ ID](../../SO_ID.csv) tổng hợp các đoạn có bản xuất. Frame đầu/cuối là hai mốc quan sát được trong các đoạn hiện có. Bản ghép dùng đoạn phục hồi ở frame 12–15. ID 18 và 19 khớp tại frame 16, còn cần kiểm tra cự ly.
- Frame 7 có 14 cặp Shape ở P1 và 15 cặp theo Track ở P2. Hàm so_sanh của nhóm trả 0 dòng bất đồng ở cả hai phase.
- Ở frame 11, các ID cần đối chiếu với Quý là 1, 6–15 và 17. Đã nhận bốn tệp STT 4 và kiểm chéo ngày 13/12/2026. Kết quả hiệu chỉnh độc lập của năm thành viên tại frame 0 và 12 chưa được cung cấp.

### Mốc bàn giao tại frame 11

Tâm khối trong hệ tọa độ PCD của bài, đơn vị mét. STT 4 có thể dùng lớp và vị trí này để ghép từng đối tượng ở frame gối.

| gid | Lớp | x | y | z |
|---:|---|---:|---:|---:|
| 1 | Pedestrian | 15.80 | -5.17 | -0.76 |
| 6 | Pedestrian | 23.65 | 8.71 | -0.72 |
| 7 | Pedestrian | 23.61 | 8.05 | -0.79 |
| 8 | Pedestrian | 32.50 | -3.81 | -0.82 |
| 9 | Pedestrian | 32.80 | -4.56 | -0.83 |
| 10 | Pedestrian | 32.56 | -5.00 | -0.85 |
| 11 | Car | 15.75 | 6.02 | -1.04 |
| 12 | Car | 23.68 | 6.01 | -0.94 |
| 13 | Car | 31.65 | 6.23 | -1.08 |
| 14 | Cyclist | 18.41 | 4.01 | -0.83 |
| 15 | Van | 31.29 | 3.50 | -0.78 |
| 17 | Pedestrian | 22.61 | -9.06 | -0.70 |

### Kết quả kiểm chéo bản ban đầu của STT 4

Đối chiếu commit [7899058 của Quý](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/commit/7899058) với bản xuất riêng của từng chủ khúc. P1 của Quý có một Car ở mỗi frame 11–16. Ở frame 11, hàm ghép không tìm được cặp nào giữa 12 Shape của Phong và một Shape của Quý. Ở frame 16, kết quả tương tự giữa một Shape của Quý và chín Shape của Khoa. Tổng cộng 23 dòng bất đồng. Cả sáu Shape STT 4 đều lưu 24 số theo tám đỉnh. Công cụ ghép của bài đọc tâm, góc quay và kích thước từ các vị trí đầu của mảng.

Ở P2 của Quý, keyframe đầu có `frame = 0` và `points = 11`. Công cụ ghép dừng khi nội suy vì cần mảng tọa độ. Ngoài ra, sáu Shape Car mang gid 4, trong khi sổ ID bàn giao đã cấp 4 cho Pedestrian. Backup gốc của đề ở nhánh STT 4 trống. Backup nhóm P1 trên cùng nhánh có đúng một Car ở mỗi frame. Các tệp này chưa cung cấp hình học và liên kết ID cần thiết để thay thế bản xuất cá nhân. Cần backup từ chính hai task đã gán frame 11–16 để đối chiếu và ghép lại.

### Bản phục hồi cho nhóm

Sau lần kiểm chéo trên, Phong dùng Codex hỗ trợ dựng đoạn 11–16 cho bản nhóm. Các gid ở frame 11 và 16 lấy từ bản bàn giao hai đầu. Bốn frame giữa được rà trên RGB và LiDAR, rồi nhập thành hai task CVAT riêng. Đã ghép 19 Track, cập nhật lại sổ ID và kiểm tra không có gid lặp trong cùng frame. [Số liệu và nguồn tệp bàn giao](group_report.md).

## 5. Nhận xét QA

Nhóm người đi sát mép phải vẫn có nhiều điểm LiDAR sau khi ra ngoài ảnh. Lấy số điểm làm điều kiện duy nhất sẽ kéo dài Track quá thời điểm thấy người. Ở phía trái, xe đỗ xa giữ gần nguyên tọa độ trong hệ cố định, trong khi số điểm giảm từ 36 xuống 7. Phải kiểm tra lại ảnh và ngưỡng điểm ở từng frame trước khi bàn giao ID.
