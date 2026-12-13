# Day 26 · Phùng Danh Khoa · 2A202603206

**STT 5 · Frame 16–24 · Nhánh `feat/stt5-khoa-report`**

Phụ trách đoạn cuối, kiểm chéo đoạn 0–3 của Tiến và tổng hợp [báo cáo nhóm](group_report.md). Frame 16 là điểm nối với Quý. Khi ghép, STT 5 đóng góp các frame 17–24.

## Nguồn và phương pháp

Bản làm có AI hỗ trợ tạo khối, nối track, kiểm tra và soạn báo cáo theo thông tin Khoa cung cấp về việc Coach cho phép dùng AI. Các đối tượng mang nguồn `auto`. Dữ liệu lấy từ ảnh và point cloud trong backup Day26, không dùng nhãn KITTI bên ngoài. Hai bản được nhập vào CVAT 2.81.0 và xuất lại qua Backup Task. P2 dựng trên đoạn cá nhân, còn chờ bản ghép P1 và sổ ID của nhóm.

Tại vùng đường x gần 20 m, |y| dưới 1 m, trung vị cao độ điểm là −1,735 m ở frame 0 và −1,830 m ở frame 12. Trong đoạn 16–24, cao độ mặt đường thay đổi mạnh hơn. Đáy khối được ước lượng riêng từng frame, có bù độ cao vỉa hè cho người đi bộ. Việc đếm điểm dùng tọa độ cục bộ của từng khối sau khi trừ tâm và xoay ngược góc yaw. Điểm nền lọt vào khối có thể làm số đếm cao hơn số điểm thực sự thuộc vật.

## Kết quả cá nhân

| Frame | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Khối P1 | 9 | 9 | 10 | 8 | 7 | 8 | 7 | 7 | 6 | 71 |
| Khối hiện trên P2 | 9 | 9 | 10 | 9 | 7 | 8 | 8 | 7 | 6 | 73 |

P1 gồm 49 lượt Pedestrian, 15 Car và 7 Van. Cả 71 khối có ít nhất 10 điểm bên trong. Xe buýt lớn ở giữa ảnh nằm ngoài danh sách năm lớp trong [guideline](../../GUIDELINE.md). Xe đạp đỗ không có người ngồi cũng được loại.

P2 có 11 track giữ nguyên kích thước trong đoạn. Mỗi khối P1 có đúng một khối P2 cùng frame, lớp và hình học. Hai khối bổ sung có cờ Occluded tại frame 19 và 22. Hai vị trí này chỉ có 3 và 4 điểm trong khối dự kiến, cần xác nhận che khuất khi nối đoạn.

| gid tạm | Đối tượng | Frame có khối P1 |
|---|---|---|
| 6, 7 | Hai người đi bên trái, sát tòa nhà | 16–18 và 16–19 |
| 8, 9, 10 | Ba người đi ngược chiều bên phải, lần lượt áo xanh, đen, kẻ | 16–24 |
| 12 | Xe tối màu đỗ bên trái bị van che | 16–19 |
| 13 | Xe thể thao đỗ bên trái | 21–24 |
| 15 | Van xanh đi về phía camera | 16–22 |
| 16 | Xe nhỏ đỗ xa hơn, đuôi hướng về camera | 18–24 |
| 18, 19 | Hai người ở xa trên vỉa hè phải | 16–18 và 20–24, 16–21 và 23 |

Các số 6–16 trong bảng dựa vào dấu hiệu nhận dạng từ đoạn Tiến. Số 18 và 19 là đề xuất cục bộ. Cần đối chiếu toàn bộ ID ở frame 16 với Quý và Phong trước khi ghép.

### Bàn giao frame 16 cho STT 4

Tọa độ và kích thước tính bằng mét. Góc yaw tính bằng độ quanh trục z. Số điểm được đếm trực tiếp trong từng khối xoay ở frame 16.

| gid tạm | Lớp | x / y / z | Dài × rộng × cao | Yaw (°) | Điểm |
|---:|---|---|---|---:|---:|
| 6 | Pedestrian | 24.68 / 9.04 / 0.47 | 0.64 × 0.56 × 1.80 | 1.1 | 90 |
| 7 | Pedestrian | 24.68 / 8.49 / 0.42 | 0.62 × 0.55 × 1.71 | 1.1 | 74 |
| 8 | Pedestrian | 30.40 / -3.29 / 0.45 | 0.73 × 0.61 × 1.76 | 176.5 | 113 |
| 9 | Pedestrian | 30.68 / -4.08 / 0.45 | 0.73 × 0.61 × 1.77 | 176.5 | 99 |
| 10 | Pedestrian | 30.65 / -4.75 / 0.50 | 0.73 × 0.61 × 1.87 | 176.5 | 112 |
| 12 | Car | 23.53 / 6.52 / 0.26 | 4.08 × 1.79 × 1.60 | 180.5 | 1169 |
| 15 | Van | 26.25 / 3.99 / 0.45 | 4.63 × 1.94 × 1.98 | 178.8 | 1197 |
| 18 | Pedestrian | 49.85 / -5.72 / 0.41 | 0.69 × 0.59 × 1.70 | 173.6 | 25 |
| 19 | Pedestrian | 49.94 / -6.56 / 0.47 | 0.70 × 0.61 × 1.80 | 176.5 | 22 |

Đối chiếu với frame 7 của Vinh (`8a7845d`), bảy ID 6, 7, 8, 9, 10, 12 và 15 trùng lớp và có cùng thứ tự ngang trong từng nhóm người. Hai người 6 và 7 có cùng x tại frame 16, nhưng người 6 sát tường hơn (y = 9,04 m so với 8,49 m). Với nhóm đi ngược chiều, thứ tự từ gần lòng đường ra phía ngoài là 8, 9, 10. Cần theo tiếp qua các frame 8–15 để xác nhận danh tính. Hai ID 18 và 19 chưa có ở frame 7, nên ưu tiên dùng số đã cấp ở đoạn giữa nếu tìm thấy cùng người.

## Kiểm chéo STT 1

Đối chiếu commit `8e4ac6c` cho thấy 66 khối P1 khớp hình học với 66 lượt hiện của 17 track P2. Không có ID lặp trong cùng frame. Hai vấn đề cần chuyển cho chủ khúc và QC cùng kiểm tra lại.

- Frame 3, Car gid 16 có 9 điểm nằm trong khối. Kiểm tra mép xe và các điểm sát mặt bên trước khi quyết định có đủ ngưỡng 10 hay không.
- Gid 13 có chiều dài lần lượt 4,06 / 4,03 / 3,85 / 4,14 m ở frame 0–3. Góc yaw ổn định khoảng 3,16 rad. Nên lấy kích thước từ frame thấy rõ nhất rồi giữ cố định. Các gid 11, 12, 14, 15, 16 cũng có biến động kích thước.

## Bằng chứng và giới hạn

- [Gốc P1](../../nop_bai/p1/goc/5.json) và [bản làm việc P1](../../nop_bai/p1/5.json)
- [Gốc P2](../../nop_bai/p2/goc/5.json) và [bản làm việc P2](../../nop_bai/p2/5.json)

Bản làm việc hiện trùng bản gốc, chờ kiểm chéo từ STT 4. Bài học từ đoạn này là cần kiểm tra cả ảnh và chuỗi điểm trước khi kết thúc track. Xe van đi qua có thể che xe đỗ trong vài frame. Chỉ dựa vào số điểm còn thấy dễ làm thay đổi kích thước hoặc cấp ID mới cho cùng một xe.
