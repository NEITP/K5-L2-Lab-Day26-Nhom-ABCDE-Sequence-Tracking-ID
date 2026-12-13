# Biên bản kiểm chéo · Day 26

**Nguyễn Công Quý** phụ trách tổng hợp biên bản. Cột phân công thể hiện vòng kiểm chéo trong [TEAM.md](TEAM.md). Các số liệu do AI kiểm tra lại trên tệp của nhóm bằng [ghep.py](tools/ghep.py). Hai bản gốc là hai tệp trong thư mục `goc/` của cùng phase.

| Phase | Phân công kiểm → chủ đoạn | Frame | Đối tượng | Kết quả ban đầu | Trạng thái trên bản ghép |
|---|---|---|---|---|---|
| P1 | Tiến → Vinh, Khoa kiểm kích thước | 3 | Hai người đi bộ và xe buýt | 3 dòng chênh, gồm 2 khối lệch kích thước trên 15% và 1 khối thừa | Khớp 17/17 cặp. Độ lệch kích thước lớn nhất giảm từ 18,04% xuống 1,11%. |
| P2 | Tiến → Vinh | 3 | 17 ID | 20 dòng chênh, gồm 17 khác ID, 2 lệch kích thước và 1 khối thừa | Khớp cả 17 ID theo đoạn của Tiến. |
| P1 | Vinh → Phong | 7–11 | Xe buýt, người ngoài mép ảnh và xe 16 | Tại frame 7, hai bản gốc lệch 8 dòng. Dùng bản đã đồng bộ của Vinh so với bản gốc của Phong còn 7 dòng. | Đoạn của Phong giảm từ 83 xuống 67 Shape. Frame 7 khớp 14/14 cặp. |
| P2 | Vinh → Phong | 7–11 | Xe 13 và người 17 | Hai bản gốc lệch 18 dòng ở frame 7, gồm 15 khác ID, 2 lệch kích thước và 1 khối thừa. | Khớp 15/15 cặp. Giữ Occluded cho xe 13 ở frame 7 (8 điểm) và người 17 ở frame 9 (3 điểm). |
| P1 | Phong → Quý | 11–16 | Hình học đoạn của Quý | Hai điểm nối 11 và 16 có 28 dòng chênh trên bộ gốc. Khi chỉ dùng bản gốc của Quý với các đoạn khác đã sửa, còn 23 dòng. | Bản phục hồi có 66 Shape, khớp 12 cặp ở frame 11 và 9 ở frame 16. Giữ nguyên tệp gốc. |
| P2 | Phong → Quý | 11–16 | Kiểu dữ liệu và ID 4 | Bản gốc có `points` là số nguyên và dùng ID 4 cho Car trong khi sổ ID ghi Pedestrian. Không thể ghép đủ năm đoạn gốc. | Bản phục hồi có 14 Track. Cả hai điểm nối đều khớp. |
| P1, P2 | Quý → Khoa | 16–24 | Người 18 và 19 | Hai người ở xa, còn 3 và 4 điểm khi bị che lần lượt ở frame 19 và 22. | Khớp 9/9 cặp tại frame 16. Đã giữ ID qua chỗ khuất. Cần rà lại 19 Shape vượt 40 m. |
| P1, P2 | Khoa → Tiến | 0–3 | Xe 16 và xe 13 | Ở frame 3, xe 16 có 9 điểm trong khối của Tiến và 13 điểm trong khối của Vinh. Chiều dài xe 13 thay đổi khoảng 0,29 m qua bốn frame. | Frame 3 khớp ID. Cần rà lại mép xe 16 và kích thước xe 13. |

## Cách đọc kết quả

Một cặp có thể sinh nhiều dòng chênh. Công cụ ghép kiểm tra tâm, lớp, kích thước, hướng và ID ở điểm nối. Các trường hợp vượt cự ly hoặc thiếu điểm vẫn cần xem trên ảnh và đám mây điểm dù kết quả ghép còn 0 dòng chênh.

[Sổ quyết định](QUYET_DINH.md) · [Sổ ID](SO_ID.csv) · [Báo cáo nhóm](report/team/group_report.md)
