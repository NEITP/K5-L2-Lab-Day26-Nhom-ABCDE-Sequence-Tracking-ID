# Sổ quyết định Day 26 · Trần Đình Quang Vinh

**Vinh phụ trách quy ước gán nhãn và sổ quyết định của nhóm.** Vinh đã đối chiếu kết quả đoạn 3–7. Phần kiểm chéo đoạn 7–11 được cập nhật ngày 13/12/2026.

**Nguồn ghi chép.** AI soạn 14 mục dưới đây từ dữ liệu CVAT và kết quả kiểm chéo. Các ID dùng số của STT 1. Số liệu toàn chuỗi lấy từ [bản ghép của Phong](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/tree/6e92a95ba67ff331db8ceddcd26d770734905b8d/nop_bai). Các đề xuất dưới đây chưa có biểu quyết của nhóm.

| # | Frame, vật | Câu hỏi | Cách xử lý và căn cứ | Người ghi |
|---:|---|---|---|---|
| 1 | 0 · hiệu chỉnh | Vì sao số khối khác nhau? | Bản đầu có 18 Shape. Bản ghép có 15, trong đó 11 người, 3 Car và 1 Cyclist. Ba khối chỉ có ở bản đầu là xe buýt tạm gán Truck, xe van xa và xe đỗ xa. Giữ mốc STT 1 để đối chiếu. | AI |
| 2 | 3 · nối STT 1 và 2 | Dùng dãy ID nào? | Giữ 17 ID theo bản STT 1 tại commit 8e4ac6c. Đối chiếu bằng lớp, tâm và vị trí trong ảnh. Không lấy số thứ tự hiển thị trong CVAT làm gid. | AI |
| 3 | 3 · người đi bộ 6 và 7 | Hai người có cùng vị trí dọc, làm sao tránh đảo ID? | Người 6 gần tường, người 7 gần dãy xe. Giữ hướng đi và điều chỉnh kích thước theo mốc frame 3. | AI |
| 4 | 3–7 · xe lớn có quảng cáo | Xe buýt có thuộc Truck không? | Bỏ nhãn Truck tạm thời vì hình dáng phù hợp xe buýt lớn. Guideline không có lớp Bus và tệp STT 1 không gán xe này. | AI |
| 5 | 4 và 6 · hai cặp người phía sau | Vì sao bốn người Vinh chỉ ra chưa có khối? | Bốn người nằm sau xe, ngoài ảnh camera trước. Bản P1 gốc có bốn khối bổ sung tại frame 4. Bản sau bỏ cả bốn theo tiêu chí về tầm nhìn. | AI |
| 6 | 3–7 · người đi xe đạp 14 | Có gộp người và xe không? | Người đang đạp xe ngược chiều được gán một khối Cyclist. Xe đạp dựng riêng bên phải không có người ngồi nên bỏ qua. | AI |
| 7 | 4 · người 17 và 7 · xe 13 | Xử lý khi còn dưới 10 điểm thế nào? | Bỏ Shape ở P1. Bản P2 giữ một Track qua chỗ khuất và bật Occluded. Đây là đề xuất cho tình huống còn ít điểm vì guideline chỉ nêu rõ trường hợp bị che hoàn toàn. | AI |
| 8 | 7 · nối STT 2 và 3 | Bàn giao những gì? | 14 Shape và 15 khối trên Track, trong đó ID 13 bị che. ID 4 và 5 đã ra khỏi ảnh. Xem bảng tọa độ trong báo cáo STT 2. | AI |
| 9 | 12 · hiệu chỉnh | Số vật và kích thước khác nhau ở đâu? | Bản đầu có 13 Shape. Bản ghép có 12 gồm 7 người, 3 Car, 1 Van và 1 Cyclist. Bỏ nhãn Truck trên xe buýt. Hai người ở x ≈ 24 m, y ≈ 8,1 và 8,6 m lệch kích thước trên 15% giữa hai bản. Dùng kích thước theo Track khi đối chiếu, tránh co khối theo phần thân nhìn thấy. | AI |
| 10 | 7 · kiểm chéo với Phong | Có phải đổi ID không? | Giữ nguyên. So với P1 gốc của Phong có 7 dòng lệch. Sau chỉnh còn 0. P2 khớp cả 15 cặp, gồm ID 13 bị che. | AI |
| 11 | 9 · người 17 | Có tách Track khi đi qua thân cây? | Giữ ID 17. P2 có 11, 3 và 103 điểm trong khối ở các frame 8, 9 và 10. Tại frame 9 bỏ Shape và giữ Occluded trên Track. | AI |
| 12 | 3–10 · xe 16 | Đo mốc 40 m từ đâu? | Tâm xe cách gốc PCD khoảng 40,28 m trong hai đoạn STT 2 và 3. Có ít nhất 10 điểm trong bán kính 40 m ở từng Shape của hai đoạn. Tạm giữ xe theo phần thân trong vùng. Nếu nhóm lấy tâm làm chuẩn thì phải rà lại cả hai đoạn. | AI |
| 13 | 3 · xe 16 trên bản ghép | Khối do đoạn trước đóng góp có đủ điểm không? | Khối STT 1 có 9 điểm, khối STT 2 có 13 điểm. Đề xuất đối chiếu hình học của khối STT 2 trước khi chốt. Chưa thay dữ liệu STT 1. | AI |
| 14 | 14–24 · người 18 và 19 | Hai người có nằm trong vùng gán không? | Cả 19 Shape có điểm gần nhất cách gốc PCD ít nhất 47,47 m. Đề xuất bỏ hai ID ngoài phạm vi sau khi nhóm xác nhận hệ tọa độ, rồi cập nhật cả hai phase và sổ ID. | AI |

Hai mốc hiệu chỉnh chỉ so sánh bản AI ban đầu với bản ghép. Chưa có năm kết quả độc lập của các thành viên. Khoảng cách tính trên mặt phẳng XY từ gốc tệp PCD. Điểm nằm trong khối có thể gồm nền hoặc vật khác.

[Bảng bàn giao frame 7](report/team/2A202603041_TranDinhQuangVinh.md) · [Hướng dẫn gán nhãn](GUIDELINE.md) · [Quy định về AI](RULES.md)
