# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|

| P1 | QA hỗ trợ Phong → STT 3 | 7–11 | Xe buýt, nhóm người bên phải, xe đỗ xa | Đối chiếu RGB và PCD, 83 Shape còn 67. Frame 7 khớp 14 cặp với Vinh. | Đã xuất Task 2 |
| P2 | QA hỗ trợ Phong → STT 3 | 7 | Điểm nối với STT 2 | Đối chiếu 15 cặp theo Track bằng so_sanh, 0 dòng chênh lệch. | Đã xuất Task 3 |
| P1/P2 | STT 3 → STT 4 | 11–16 | Toàn khúc | Đã nhận commit 7899058. P1 có 23 bất đồng tại frame 11 và 16. P2 dừng vì points là số nguyên; gid 4 xung đột lớp. | Chờ backup CVAT của hai task đã gán |
| 1 | QC (STT 4) → STT 1,2,3,5 | 11–16 | Car/Van/Truck/Pedestrian/Cyclist | Quan sát qua file nop_bai/p1/4.json, nop_bai/p1/goc/4.json | Chưa có lỗi rõ ràng nhưng cần kiểm chéo qua khoá |
| 2 | QC (STT 4) → STT 3,5 | 11–16, 16–24 | Theo Track | Giữ ID liên suốt qua frame gối | Chưa kiểm tra |
| P1/P2 | Phong → bản nhóm | 11–16 | Đoạn phục hồi | Mốc từ Phong và Khoa, dựng 45 Shape tại 12–15. Bản P1 ban đầu có 23 bất đồng, P2 ban đầu dừng ở points. Sau phục hồi ghép đủ năm khúc, 0 bất đồng cả hai phase. | Đã lưu Task 4 và Task 5. Gốc STT 4 tại 7899058. |
