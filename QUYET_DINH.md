# Sổ quyết định · Day 26

**Trần Đình Quang Vinh** phụ trách sổ quyết định và quy ước gán nhãn. Vinh đã đối chiếu đoạn 3–7 và chỉ ra bốn người phía sau xe ở frame 4.

**Nguồn ghi chép.** AI tổng hợp 14 mục từ ảnh, điểm LiDAR, dữ liệu CVAT và kết quả kiểm chéo. Tên trong bảng chỉ người phụ trách đoạn hoặc nội dung liên quan theo [phân công](TEAM.md). Các đề xuất về khoảng cách vẫn cần nhóm thống nhất.

## Hiệu chỉnh frame 0 và 12

| Mục | Frame | Bản tham khảo | Bản ghép | Khác biệt | Phụ trách |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 18 | 15 | Bản đầu có thêm một xe buýt gán Truck, một xe van xa và một xe đỗ xa. Bản ghép giữ 11 người, 3 Car và 1 Cyclist. | Tiến · Vinh |
| 9 | 12 | 13 | 12 | Bản đầu có thêm một xe buýt gán Truck. Kích thước của hai người ở x ≈ 24 m và y ≈ 8,1 m, 8,6 m lệch trên 15%. Bản ghép giữ 7 người, 3 Car, 1 Van và 1 Cyclist. | Vinh · Quý |

Các số trên so sánh bản tham khảo đầu tiên với [bản ghép P1](nop_bai/p1/nhom.json). Chưa có năm bản đếm độc lập để tính mức đồng thuận của từng thành viên.

## Gán nhãn và nối ID

| Mục | Frame và đối tượng | Vấn đề | Cách xử lý và căn cứ | Phụ trách |
|---:|---|---|---|---|
| 2 | 3 · nối STT 1 và 2 | Dùng dãy ID nào? | Giữ 17 ID theo bản STT 1 tại commit 8e4ac6c. Đối chiếu bằng lớp, tâm và vị trí trong ảnh. Không lấy số thứ tự hiển thị trong CVAT làm gid. | Tiến · Vinh |
| 3 | 3 · người đi bộ 6 và 7 | Hai người có cùng vị trí dọc, làm sao tránh đảo ID? | Người 6 gần tường, người 7 gần dãy xe. Giữ hướng đi và điều chỉnh kích thước theo mốc frame 3. | Tiến · Vinh |
| 4 | 3–7 · xe lớn có quảng cáo | Xe buýt có thuộc Truck không? | Bỏ nhãn Truck tạm thời vì hình dáng phù hợp xe buýt lớn. Guideline không có lớp Bus và tệp STT 1 không gán xe này. | Vinh |
| 5 | 4 · hai cặp người sau xe | Vì sao bốn người Vinh chỉ ra chưa có khối? | Bốn người nằm sau xe, ngoài ảnh camera trước. Bản P1 gốc có bốn khối bổ sung tại frame 4. Bản sau bỏ cả bốn theo tiêu chí về tầm nhìn. | Vinh |
| 6 | 3–7 · người đi xe đạp 14 | Có gộp người và xe không? | Người đang đạp xe ngược chiều được gán một khối Cyclist. Xe đạp dựng riêng bên phải không có người ngồi nên bỏ qua. | Vinh |
| 7 | 4 · người 17 và 7 · xe 13 | Xử lý khi còn dưới 10 điểm thế nào? | Bỏ Shape ở P1. Bản P2 giữ một Track qua chỗ khuất và bật Occluded. Đây là đề xuất cho tình huống còn ít điểm vì guideline chỉ nêu rõ trường hợp bị che hoàn toàn. | Vinh |
| 8 | 7 · nối STT 2 và 3 | Bàn giao những gì? | 14 Shape và 15 khối trên Track, trong đó ID 13 bị che. ID 4 và 5 đã ra khỏi ảnh. Xem bảng tọa độ trong báo cáo STT 2. | Vinh · Phong |
| 10 | 7 · kiểm chéo với Phong | Có phải đổi ID không? | Giữ nguyên ID. Hai bản P1 gốc lệch 8 dòng. Đối chiếu bản đã đồng bộ của Vinh với bản gốc của Phong còn 7 dòng. Bản cuối khớp 14 cặp P1 và 15 cặp P2, kể cả xe 13 bị che. | Vinh · Phong |
| 11 | 9 · người 17 | Có tách Track khi đi qua thân cây? | Giữ ID 17. P2 có 11, 3 và 103 điểm trong khối ở các frame 8, 9 và 10. Tại frame 9 bỏ Shape và giữ Occluded trên Track. | Phong |

## Trường hợp cần nhóm xem lại

Khoảng cách tính từ gốc PCD trên mặt phẳng XY. Số điểm trong khối có thể bao gồm điểm nền.

| Mục | Frame và đối tượng | Vấn đề | Số liệu và đề xuất | Phụ trách |
|---:|---|---|---|---|
| 12 | 3–10 · xe 16 | Đo mốc 40 m từ đâu? | Tâm xe cách gốc PCD khoảng 40,28 m trong hai đoạn STT 2 và 3. Có ít nhất 10 điểm trong bán kính 40 m ở từng Shape của hai đoạn. Tạm giữ xe theo phần thân trong vùng. Nếu nhóm lấy tâm làm chuẩn thì phải rà lại cả hai đoạn. | Tiến · Vinh · Phong |
| 13 | 3 · xe 16 trên bản ghép | Khối do đoạn trước đóng góp có đủ điểm không? | Khối STT 1 có 9 điểm, khối STT 2 có 13 điểm. Đề xuất đối chiếu hình học của khối STT 2 trước khi chốt. Chưa thay dữ liệu STT 1. | Tiến · Vinh |
| 14 | 14–24 · người 18 và 19 | Hai người có nằm trong vùng gán không? | Cả 19 Shape đều nằm ngoài 40 m. Điểm gần nhất cách gốc PCD khoảng 47,48 m. Bản ghép còn giữ hai Track. Cần xác nhận mốc đo trước khi thay đổi cả hai phase và sổ ID. | Quý · Khoa |

[Bảng bàn giao frame 7](report/team/2A202603041_TranDinhQuangVinh.md) · [Hướng dẫn gán nhãn](GUIDELINE.md) · [Quy định về AI](RULES.md)
