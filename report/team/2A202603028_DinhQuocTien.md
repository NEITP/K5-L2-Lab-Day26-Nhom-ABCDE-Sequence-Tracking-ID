# Day 26 — Gán cuboid và nối Track ở frame 0–3

## 1. Thông tin thành viên

| Họ tên | MSSV | STT | Vai trò |
| --- | --- | ---: | --- |
| Đinh Quốc Tiến | 2A202603028 | 1 | Trưởng nhóm ABCDE |

- Lớp K5-L2 · Nhánh `feat/stt1-tien-lead`
- Email GitHub (noreply) — `101045359+NEITP@users.noreply.github.com`

## 2. Phần việc phụ trách

Theo [phân công nhóm](../../TEAM.md), STT 1 phụ trách frame 0–3 và cấp dãy `gid` đầu tiên. Frame 3 là điểm nối với khúc 3–7 của Trần Đình Quang Vinh (STT 2). Trưởng nhóm cũng phụ trách kiểm chéo khúc của Vinh và ghép kết quả của năm thành viên.

## 3. Đóng góp cụ thể

### Phase 1 — 66 cuboid trên bốn frame

Tiến chỉnh sửa các cuboid trên CVAT và bổ sung một người đi bộ ở phía bên phải trong cả bốn frame. Sau chỉnh sửa, đoạn 0–3 có 66 khối, trong đó 44 khối thuộc lớp Pedestrian.

| Frame | Pedestrian | Car | Van | Truck | Cyclist | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 11 | 3 | 0 | 0 | 1 | **15** |
| 1 | 11 | 4 | 1 | 0 | 1 | **17** |
| 2 | 11 | 4 | 1 | 0 | 1 | **17** |
| 3 | 11 | 4 | 1 | 0 | 1 | **17** |
| **Tổng** | 44 | 15 | 3 | 0 | 4 | **66** |

### Phase 2 — 17 Track

Bản Phase 2 giữ nguyên tọa độ và kích thước của 66 cuboid sau chỉnh sửa ở Phase 1. Mỗi đối tượng có một Track và một `gid` xuyên suốt các frame mà đối tượng xuất hiện. Trong 17 đối tượng, 15 xuất hiện từ frame 0. Xe van xanh (`gid 15`) và ô tô đỗ xa bên trái (`gid 16`) xuất hiện từ frame 1. Người đi bộ được bổ sung ở Phase 1 mang `gid 17`.

### Bàn giao tại frame 3

Cả 17 đối tượng đều có mặt ở frame 3. Bảng dưới ghi tọa độ tâm trong hệ trục của point cloud, làm tròn đến 0,01 m. STT 2 có thể dùng các mốc này để đối chiếu từng vật trước khi cấp ID mới.

| gid | Lớp | Dấu hiệu nhận biết | Frame đầu | x (m) | y (m) |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | Pedestrian | Áo trắng, bên phải gần lòng đường | 0 | 13.04 | -5.03 |
| 2 | Pedestrian | Áo tối, cạnh người áo trắng | 0 | 12.80 | -6.00 |
| 3 | Pedestrian | Áo tối, giữa nhóm năm người | 0 | 12.91 | -6.82 |
| 4 | Pedestrian | Áo xám, cạnh người ngoài cùng | 0 | 12.88 | -7.47 |
| 5 | Pedestrian | Ngoài cùng bên phải, sát mép ảnh | 0 | 12.39 | -8.20 |
| 6 | Pedestrian | Bên trái, người cao phía tòa nhà | 0 | 21.72 | 8.56 |
| 7 | Pedestrian | Bên trái, người cạnh xe đỗ | 0 | 21.72 | 7.97 |
| 8 | Pedestrian | Nhóm ba người phía xa bên phải, gần đường | 0 | 34.97 | -3.78 |
| 9 | Pedestrian | Nhóm ba người phía xa bên phải, ở giữa | 0 | 35.22 | -4.72 |
| 10 | Pedestrian | Nhóm ba người phía xa bên phải, ngoài cùng | 0 | 35.17 | -5.23 |
| 11 | Car | Xe đỗ gần nhất bên trái, thấy đuôi | 0 | 15.91 | 6.18 |
| 12 | Car | Xe thứ hai bên trái, đầu hướng về camera | 0 | 23.74 | 6.15 |
| 13 | Car | Xe thấp phía sau xe thứ hai bên trái | 0 | 31.89 | 6.45 |
| 14 | Cyclist | Người đạp xe trên đường, đi ngược chiều | 0 | 26.76 | 4.20 |
| 15 | Van | Xe van xanh đi ngược chiều | 1 | 38.50 | 3.54 |
| 16 | Car | Xe đỗ xa bên trái, bị che một phần | 1 | 40.07 | 5.92 |
| 17 | Pedestrian | Người bên phải, sau nhóm năm người | 0 | 20.37 | -9.23 |

Trong bản cá nhân, `Outside` ở frame 4 kết thúc phần hiển thị của STT 1. Khi ghép, các vật còn xuất hiện ở frame 4 sẽ tiếp tục theo dữ liệu của STT 2 với cùng `gid`.

### Hiệu chỉnh và kiểm chéo

[Sổ quyết định](../../QUYET_DINH.md) chưa có kết quả hiệu chỉnh chung ở frame 0 và 12. Chưa có tệp của STT 2 để đối chiếu frame 3 và ghi kết quả kiểm chéo khúc 3–7 vào [biên bản](../../KIEM_CHEO.md).

## 4. Bằng chứng

| Phase | Bản xuất trước kiểm chéo | Bản làm việc |
| --- | --- | --- |
| 1 | [66 cuboid gốc](../../nop_bai/p1/goc/1.json) | [Cuboid](../../nop_bai/p1/1.json) |
| 2 | [17 Track gốc](../../nop_bai/p2/goc/1.json) | [Track](../../nop_bai/p2/1.json) |

## 5. Tự đánh giá và bài học rút ra

Phần cá nhân đã giữ được liên kết giữa 66 khối và 17 đối tượng trong đoạn 0–3. Khả năng giữ ID qua chỗ nối còn phụ thuộc vào kết quả đối chiếu với STT 2.

Hai người đi bộ bên trái (`gid 6` và `gid 7`) có cùng tọa độ x sau khi làm tròn ở frame 3, nhưng cách nhau khoảng 0,59 m theo trục y. Nếu chỉ dựa vào khoảng cách phía trước, hai người rất dễ bị đổi ID. Khi nối đoạn, cần so thêm vị trí ngang, phía tòa nhà hay phía xe đỗ, và hướng di chuyển ở các frame liền kề.
