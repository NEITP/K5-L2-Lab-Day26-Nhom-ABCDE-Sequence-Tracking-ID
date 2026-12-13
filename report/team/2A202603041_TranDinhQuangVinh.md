# Day 26 · Trần Đình Quang Vinh · 2A202603041

**STT 2 · NhomABCDE · K5-L2 · Frame 3–7 · Phụ trách guideline và sổ quyết định**

> **Công khai việc sử dụng AI.** Đây là bản tham khảo có nhãn và báo cáo do AI tạo. AI đã phân tích ảnh và điểm LiDAR, dựng cuboid, nối Track, chỉnh kích thước và đối chiếu ID. Vinh xác nhận đã đối chiếu. Dữ liệu này không đáp ứng yêu cầu tự gán tay và tự viết báo cáo của [RULES.md](../../RULES.md).

## 1. Phạm vi và kết quả

Đoạn 3–7 có **79 cuboid và 17 Track**. Frame 3 dùng để nối với STT 1. Khi ghép theo quy tắc của đề, đoạn này đóng góp các frame 4–7. Frame 7 cũng là mốc bàn giao cho STT 3.

| Frame | Car | Van | Pedestrian | Cyclist | Cuboid P1 | Khối P2 kể cả bị che |
|---:|---:|---:|---:|---:|---:|---:|
| 3 | 4 | 1 | 11 | 1 | 17 | 17 |
| 4 | 4 | 1 | 10 | 1 | 16 | 17 |
| 5 | 4 | 1 | 10 | 1 | 16 | 16 |
| 6 | 4 | 1 | 10 | 1 | 16 | 16 |
| 7 | 3 | 1 | 9 | 1 | 14 | 15 |
| **Tổng** | **19** | **5** | **50** | **5** | **79** | **81** |

## 2. Đối chiếu dữ liệu

Hai bản trong `goc/` được trích từ sao lưu CVAT của đoạn 3–7 trước khi đồng bộ với nhánh trưởng nhóm. Các Track được giới hạn theo khúc, có mốc Outside sau lần xuất hiện cuối trong đoạn. Đây là bản xuất có nguồn AI. Bốn khối bổ sung thủ công ở frame 4 vẫn có trong bản P1 trước đối chiếu.

| Nội dung | Trước đồng bộ | Sau đồng bộ |
|---|---:|---:|
| Số Shape ở P1 | 88 | 79 |
| Số Track ở P2 | 18 | 17 |
| Dòng chênh lệch P1 tại frame 3 | 3 | 0 |
| Dòng chênh lệch P2 tại frame 3 | 20 | 0 |

Phép kiểm dùng hàm `so_sanh` của [ghep.py](../../tools/ghep.py) với dữ liệu STT 1 tại commit [8e4ac6c](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/commit/8e4ac6c). Tại frame 3, ghép được 17 cặp cùng lớp, độ lệch tâm trên mặt phẳng lớn nhất khoảng 0,29 m trước chỉnh. Bản đầu chênh hai kích thước người đi bộ, thêm một xe buýt và dùng 17 ID khác với STT 1. Bản sau khớp ID và nằm trong ngưỡng so sánh kích thước, hướng của công cụ tại frame 3.

Bốn người đi bộ ở phía sau xe ghi hình tại frame 4 nằm ngoài ảnh camera trước. Bản sau loại bốn khối này và năm khối xe buýt tạm gán Truck ở các frame 3–7. Xem [sổ quyết định](../../QUYET_DINH.md) để đối chiếu cách xử lý với nhóm.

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

Vinh xác nhận đã đối chiếu. Ở thời điểm lập báo cáo, nhánh STT 3 chưa có tệp `3.json` để chạy lại phép kiểm tự động tại frame 7. Kết quả 0 dòng chênh lệch chỉ áp dụng cho điểm nối với STT 1.

## 4. Tệp đối chiếu

| Phase | Trước đồng bộ | Sau đồng bộ |
|---|---|---|
| 1 | [88 Shape](../../nop_bai/p1/goc/2.json) | [79 Shape](../../nop_bai/p1/2.json) |
| 2 | [18 Track](../../nop_bai/p2/goc/2.json) | [17 Track](../../nop_bai/p2/2.json) |

## 5. Nhận xét kỹ thuật

Đếm riêng từng frame sẽ bỏ qua hai trường hợp vật hiện lại sau khi bị che. ID 17 ở frame 4 và ID 13 ở frame 7 có ít hơn 10 điểm trong vùng dự kiến. P1 bỏ Shape ở hai vị trí này. P2 giữ ID và đánh dấu Occluded dựa trên quan sát các frame liền kề. Đây là cách xử lý đề xuất cho trường hợp còn 1–9 điểm. Cần phân biệt với Outside khi vật thực sự rời vùng quan sát. Kết quả tự đánh giá của từng thành viên và số liệu kiểm chéo toàn nhóm không thể suy ra từ JSON.
