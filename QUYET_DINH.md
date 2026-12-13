# Sổ quyết định Day 26 · STT 2

Bản ghi do AI tổng hợp từ dữ liệu CVAT, xác nhận đối chiếu của Vinh và kết quả trên nhánh STT 1. ID bên dưới là `gid` sau đồng bộ với STT 1. Phạm vi áp dụng là đoạn 3–7. Chưa có số đếm độc lập của cả năm thành viên.

| # | Frame, vật | Câu hỏi | Cách xử lý và căn cứ | Người ghi |
|---:|---|---|---|---|
| 1 | 0 và 12 · hiệu chỉnh | Có những mốc nào để so? | Bản tham khảo ban đầu có 18 và 13 Shape. Tại frame 0 STT 1 có 15 Shape, không tính xe buýt, xe van và xe đỗ xa. Dùng hai frame để rà phạm vi camera, cự ly và các vật bị che. Chưa kết luận số đồng thuận toàn nhóm ở frame 12. | AI |
| 2 | 3 · nối STT 1 và 2 | Dùng dãy ID nào? | Giữ 17 ID theo bản STT 1 tại commit 8e4ac6c. Đối chiếu bằng lớp, tâm và vị trí trong ảnh. Không lấy số thứ tự hiển thị trong CVAT làm gid. | AI |
| 3 | 3 · người đi bộ 6 và 7 | Hai người có cùng vị trí dọc, làm sao tránh đảo ID? | Người 6 gần tường, người 7 gần dãy xe. Giữ hướng đi và điều chỉnh kích thước theo mốc frame 3. | AI |
| 4 | 3–7 · xe lớn có quảng cáo | Xe buýt có thuộc Truck không? | Bỏ nhãn Truck tạm thời vì hình dáng phù hợp xe buýt lớn. Guideline không có lớp Bus và tệp STT 1 không gán xe này. | AI |
| 5 | 4 và 6 · hai cặp người phía sau | Có đủ điểm LiDAR thì có gán không? | Không gán khi không thấy trong ảnh camera trước. Bốn Shape được thêm ở frame 4 nằm sau xe. Giữ ở bản xuất đầu và loại khỏi bản sau đối chiếu. | AI |
| 6 | 3–7 · người đi xe đạp 14 | Có gộp người và xe không? | Người đang đạp xe ngược chiều được gán một khối Cyclist. Xe đạp dựng riêng bên phải không có người ngồi nên bỏ qua. | AI |
| 7 | 4 · người 17 và 7 · xe 13 | Xử lý khi còn dưới 10 điểm thế nào? | Bỏ Shape ở P1. Bản P2 giữ một Track qua chỗ khuất và bật Occluded. Đây là đề xuất cho tình huống còn ít điểm vì guideline chỉ nêu rõ trường hợp bị che hoàn toàn. | AI |
| 8 | 7 · nối STT 2 và 3 | Bàn giao những gì? | 14 Shape và 15 khối trên Track, trong đó ID 13 bị che. ID 4 và 5 đã ra khỏi ảnh. Xem bảng tọa độ trong báo cáo STT 2. | AI |

[Bảng bàn giao frame 7](report/team/2A202603041_TranDinhQuangVinh.md) · [Hướng dẫn gán nhãn](GUIDELINE.md) · [Quy định về AI](RULES.md)
