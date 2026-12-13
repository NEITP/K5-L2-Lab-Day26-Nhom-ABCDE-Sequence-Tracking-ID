# Day 26 · Trần Đình Quang Vinh · 2A202603041

**STT 2 · NhomABCDE · K5-L2 · Frame 3–7**

## 1. Phần việc của Vinh

| Thành viên | Phụ trách | Frame bàn giao | Đoạn kiểm chéo |
|---|---|---|---|
| Trần Đình Quang Vinh | Frame 3–7 và sổ quyết định | 3 với Tiến, 7 với Phong | 7–11 của Phong |

Vinh đã đối chiếu kết quả và chỉ ra bốn người chưa có khối trên đám mây điểm. Bốn người này nằm sau xe, ngoài góc nhìn của camera trước. Bản P1 ban đầu giữ các khối đó ở frame 4 để đối chiếu. Bản sau đã loại chúng theo tiêu chí về tầm nhìn.

Đoạn của Vinh có **79 cuboid và 17 Track**. Frame 3 nối với đoạn của Tiến, frame 7 nối với đoạn của Phong. Khi ghép, nhóm lấy frame 3 từ đoạn của Tiến và frame 4–7 từ đoạn của Vinh.

| Frame | Car | Van | Pedestrian | Cyclist | Cuboid P1 | Khối P2 kể cả bị che |
|---:|---:|---:|---:|---:|---:|---:|
| 3 | 4 | 1 | 11 | 1 | 17 | 17 |
| 4 | 4 | 1 | 10 | 1 | 16 | 17 |
| 5 | 4 | 1 | 10 | 1 | 16 | 16 |
| 6 | 4 | 1 | 10 | 1 | 16 | 16 |
| 7 | 3 | 1 | 9 | 1 | 14 | 15 |
| **Tổng** | **19** | **5** | **50** | **5** | **79** | **81** |

## 2. Đối chiếu dữ liệu

Hai bản trong `goc/` được trích từ sao lưu CVAT của đoạn 3–7 trước khi đồng bộ với nhánh trưởng nhóm. Các Track được giới hạn theo khúc, có mốc Outside sau lần xuất hiện cuối trong đoạn.

| Nội dung | Trước đồng bộ | Sau đồng bộ |
|---|---:|---:|
| Số Shape ở P1 | 88 | 79 |
| Số Track ở P2 | 18 | 17 |
| Dòng chênh lệch P1 tại frame 3 | 3 | 0 |
| Dòng chênh lệch P2 tại frame 3 | 20 | 0 |

Phép kiểm dùng hàm `so_sanh` của [ghep.py](../../tools/ghep.py) với dữ liệu STT 1 tại commit [8e4ac6c](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/commit/8e4ac6c). Tại frame 3, ghép được 17 cặp cùng lớp, độ lệch tâm trên mặt phẳng lớn nhất khoảng 0,29 m trước chỉnh. Bản đầu chênh hai kích thước người đi bộ, thêm một xe buýt và dùng 17 ID khác với STT 1. Bản sau khớp ID và nằm trong ngưỡng so sánh kích thước, hướng của công cụ tại frame 3.

Trong 9 Shape bị loại, ngoài 4 khối người đi bộ còn có 5 khối của cùng một xe buýt ở các frame 3–7. Bản đầu tạm gán xe này vào lớp Truck, nhưng quy ước của bài không xếp xe buýt vào lớp xe tải. Xem [sổ quyết định](../../QUYET_DINH.md) để đối chiếu cách xử lý với nhóm.

## 3. Bàn giao frame 7

Bảng ghi tọa độ tâm theo mét trong hệ của tệp PCD. Hai ID 4 và 5 đã ra khỏi ảnh trước frame 7. Các ID còn lại giữ số của STT 1. ID 13 được giữ qua khoảng che khuất.

| gid | Lớp | Nhận dạng | x | y | Trạng thái |
|---:|---|---|---:|---:|---|
| 1 | Pedestrian | Nhóm gần bên phải, áo trắng gần lòng đường | 14.42 | -5.05 | Hiện |
| 2 | Pedestrian | Nhóm gần bên phải, áo khoác tối | 14.16 | -6.09 | Hiện |
| 3 | Pedestrian | Nhóm gần bên phải, tóc dài | 14.19 | -6.75 | Hiện |
| 6 | Pedestrian | Vỉa hè trái, áo tối gần tường | 22.67 | 8.61 | Hiện |
| 7 | Pedestrian | Vỉa hè trái, áo sáng gần lòng đường | 22.68 | 8.05 | Hiện |
| 8 | Pedestrian | Nhóm ba người đi tới, áo xanh trơn gần lòng đường | 33.71 | -3.82 | Hiện |
| 9 | Pedestrian | Nhóm ba người đi tới, áo đen và quần kẻ | 34.00 | -4.59 | Hiện |
| 10 | Pedestrian | Nhóm ba người đi tới, áo kẻ bên phải | 33.90 | -5.22 | Hiện |
| 11 | Car | Hatchback xám đỗ gần nhất bên trái, đuôi hướng về camera | 15.87 | 6.13 | Hiện |
| 12 | Car | MPV đen bên trái, đầu hướng về camera | 23.80 | 6.09 | Hiện |
| 13 | Car | Xe thể thao đen đỗ sau MPV, đầu hướng về camera | 32.05 | 6.33 | Bị che |
| 14 | Cyclist | Người đạp xe ngược chiều sát dãy xe đỗ | 22.49 | 4.13 | Hiện |
| 15 | Van | Xe van xanh đi ngược chiều | 34.85 | 3.50 | Hiện |
| 16 | Car | Hatchback đen xa hơn trên dãy đỗ trái, thấy đuôi xe | 39.83 | 5.98 | Hiện |
| 17 | Pedestrian | Áo sáng ở xa hơn, sát hàng cây bên phải | 21.45 | -9.28 | Hiện |

Kết quả kiểm chéo ngày 13/12/2026 dựa trên [P1](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/blob/6e92a95ba67ff331db8ceddcd26d770734905b8d/nop_bai/p1/3.json) và [P2](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/blob/6e92a95ba67ff331db8ceddcd26d770734905b8d/nop_bai/p2/3.json) của Phong. Ở frame 7, cả 14 cặp Shape và 15 cặp theo Track đều khớp trong ngưỡng của công cụ. Độ lệch tâm XY lớn nhất là 0,223 m. Cả hai bên đều đánh dấu ID 13 bị che.

## 4. Kiểm chéo STT 3 · frame 7–11

Phép kiểm dùng ảnh camera, điểm PCD và khối 3D. Với mỗi khối, trừ tọa độ tâm, xoay các điểm về trục khối theo góc yaw rồi đếm các điểm nằm trong ba cặp mặt đối diện. Cột cuối lấy số điểm nhỏ nhất trong các Shape của frame.

| Frame | Shape P1 | Khối P2 | ID bị che và số điểm | Ít điểm nhất trong P1 |
|---:|---:|---:|---|---:|
| 7 | 14 | 15 | 13 · 8 điểm | 11 |
| 8 | 15 | 15 | — | 11 |
| 9 | 13 | 14 | 17 · 3 điểm | 16 |
| 10 | 13 | 13 | — | 12 |
| 11 | 12 | 12 | — | 49 |
| **Tổng** | **67** | **69** | **2 lần bị che** | **11** |

- **P1.** So với bản STT 2 sau đồng bộ, [P1 gốc của STT 3](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/blob/6e92a95ba67ff331db8ceddcd26d770734905b8d/nop_bai/p1/goc/3.json) có 7 dòng chênh tại frame 7. Thiếu xe 16, thừa một Truck và hai người, kích thước lệch ở hai người bên trái và người đi xe đạp. Bản P1 sau sửa còn 0 dòng chênh.
- **P2.** Tất cả 67 Shape đều ghép được với khối cùng lớp trên Track. Hai khối bổ sung bị che. Trong đoạn có 15 Track, kích thước ổn định và không trùng gid trong cùng frame. ID 13 hiện rõ hơn ở frame 8. ID 17 bị cây che ở frame 9 và xuất hiện lại ở frame 10.
- **Ranh giới 40 m.** Tâm xe 16 cách gốc PCD khoảng 40,28 m. Trong các Shape của Phong ở frame 7–10 lần lượt có 33, 13, 10 và 11 điểm trong bán kính 40 m. [Sổ quyết định](../../QUYET_DINH.md) ghi rõ giả định tạm giữ xe này.

## 5. Kiểm tra bản ghép của nhóm

Công cụ `ghep.py` ghép lại năm đoạn từ [bản 6e92a95 của Phong](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/tree/6e92a95ba67ff331db8ceddcd26d770734905b8d/nop_bai). Hai JSON kết quả trùng dữ liệu với bản ghép đã lưu. P1 có 297 Shape. P2 có 19 Track với 302 khối kể cả 5 lần bị che. Cả 19 ID đều khớp lớp và frame đầu, cuối trong [sổ ID của bản này](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/blob/6e92a95ba67ff331db8ceddcd26d770734905b8d/SO_ID.csv).

Cả bốn frame gối 3, 7, 11 và 16 có 0 dòng chênh theo công cụ. Kiểm tra cấu trúc bằng `kiem_tra.py` cho năm người đạt cả hai phase. Kết quả này phụ thuộc vào đoạn 11–16 đã được phục hồi trên nhánh Phong. Dùng trực tiếp tệp STT 4 tại `7899058` cho 23 dòng chênh ở P1 và lỗi kiểu dữ liệu `points` ở P2.

**Các điểm cần nhóm xem lại** gồm xe 16 tại frame 3 do STT 1 đóng góp chỉ có 9 điểm, 19 Shape của ID 18 và 19 nằm ngoài 40 m, cùng thay đổi kích thước một số xe giữa các đoạn. Ví dụ chiều dài của xe 16 trong P2 dao động khoảng 0,36 m. Công cụ kiểm tra cấu trúc không đánh giá các trường hợp này. Bản kiểm chéo giữ nguyên nhãn của các thành viên.

## 6. Tệp đối chiếu

[Báo cáo nhóm](group_report.md) · [Biên bản kiểm chéo](../../KIEM_CHEO.md) · [Sổ ID](../../SO_ID.csv)

| Phase | Trước đồng bộ | Sau đồng bộ |
|---|---|---|
| 1 | [88 Shape](../../nop_bai/p1/goc/2.json) | [79 Shape](../../nop_bai/p1/2.json) |
| 2 | [18 Track](../../nop_bai/p2/goc/2.json) | [17 Track](../../nop_bai/p2/2.json) |

Sau khi bỏ frame 3 đã lấy từ đoạn của Tiến, phần đóng góp của Vinh gồm 62 Shape P1 và 64 khối P2.

## 7. Nhận xét kỹ thuật

Đếm riêng từng frame sẽ bỏ qua hai trường hợp vật hiện lại sau khi bị che. ID 17 ở frame 4 và ID 13 ở frame 7 có ít hơn 10 điểm trong vùng dự kiến. P1 bỏ Shape ở hai vị trí này. P2 giữ ID và đánh dấu Occluded dựa trên quan sát các frame liền kề. Đây là cách xử lý đề xuất cho trường hợp còn 1–9 điểm. Cần phân biệt với Outside khi vật thực sự rời vùng quan sát. Đối chiếu hai mốc 0 và 12 được ghi tại mục 1 và 9 của sổ quyết định. Chưa có số đếm độc lập của năm thành viên.

## 8. Nguồn dữ liệu và cách lập báo cáo

Vinh đã đối chiếu kết quả. AI tạo bản nhãn ban đầu, phân tích ảnh và điểm LiDAR, chỉnh cuboid, nối Track, đồng bộ ID, kiểm chéo và soạn báo cáo cùng sổ quyết định. Bản tham khảo này chưa đáp ứng yêu cầu tự gán nhãn và tự viết báo cáo trong [quy định của lớp](../../RULES.md).
