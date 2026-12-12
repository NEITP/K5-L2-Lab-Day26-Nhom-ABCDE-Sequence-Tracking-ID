# Day 26 · NhomABCDE · K5-L2

Bản tổng hợp tạm từ STT 1 (`8e4ac6c`) và [STT 5](2A202603206_PhungDanhKhoa.md). Phần STT 5 và báo cáo này có AI hỗ trợ. Chưa có kết quả ghép đủ năm đoạn.

## 1. Phân công và phạm vi

Theo [TEAM.md](../../TEAM.md), Tiến phụ trách frame 0–3 và ghép bài, Vinh phụ trách 3–7 và guideline, Phong phụ trách 7–11 và sổ ID, Quý phụ trách 11–16 và QC, Khoa phụ trách 16–24 và báo cáo. Bốn frame chung là 3, 7, 11 và 16.

## 2. Hiệu chỉnh và quy trình nối đoạn

Hai frame hiệu chỉnh là 0 và 12. Ở frame 0, xe van xanh còn rất xa. Đến frame 12 xe đã tiến gần, còn người đi xe đạp ở gần mép trái phía trước. Việc kiểm tra lớp và hướng cần bám vào ảnh, số điểm và chuyển động qua các frame liền kề. [Sổ quyết định](../../QUYET_DINH.md) chưa có biên bản thống nhất hoặc số bất đồng đầu buổi.

| Frame gối | Hai đoạn cần so | Dữ liệu hiện có |
|---|---|---|
| 3 | Tiến và Vinh | Phía Tiến có 17 khối, cần rà gid 16 |
| 7 | Vinh và Phong | Chưa có hai bản xuất |
| 11 | Phong và Quý | Chưa có hai bản xuất |
| 16 | Quý và Khoa | Phía Khoa có 9 khối, ID tạm |

## 3. Kết quả và bất đồng

| Đoạn | Khối P1 | Track P2 | Lượt hiện P2 | Khối P1 khớp P2 |
|---|---:|---:|---:|---:|
| 0–3 | 66 | 17 | 66 | 66 |
| 16–24 | 71 | 11 | 73 | 71 |

Cột cuối so lớp, frame và hình học giữa hai phase trong cùng một đoạn. Đếm track từng đoạn có thể trùng vật khi ghép chuỗi. Hai lượt bổ sung ở đoạn cuối là các khối đánh dấu che khuất.

| Báo cáo ghép | Bất đồng lần đầu | Sau sửa | Lỗi phổ biến nhất |
|---|---|---|---|
| `khac_biet_p1.csv` | Chưa có CSV | Chưa ghép lại | Chưa xác định |
| `khac_biet_p2.csv` | Chưa có CSV | Chưa ghép lại | Chưa xác định |

## 4. Ba ca cần thống nhất

1. **Frame 3, Car gid 16.** Khối của Tiến chứa 9 điểm. Cần đối chiếu hình chiếu cạnh với đoạn Vinh để phân biệt vật thiếu điểm và khối cắt mất một phần thân. Chưa có quyết định loại vật.
2. **Frame 0–3, Car gid 13.** Chiều dài dao động 0,288 m trong khi yaw gần như giữ nguyên. Đề xuất cố định kích thước từ frame thấy rõ nhất, sau đó chỉnh tâm và hướng. Cần kiểm lại cùng xe khi xuất hiện ở đoạn cuối.
3. **Frame 19 và 22, hai người đi bộ xa phía phải.** Khối dự kiến còn lần lượt 3 và 4 điểm. Bản STT 5 bỏ hai khối dưới ngưỡng ở P1, giữ liên kết ở P2 bằng cờ Occluded cho gid tạm 18 và 19. Cần rà ảnh trước và sau cột che, đồng thời kiểm tra [sổ ID](../../SO_ID.csv) trước khi chốt.

## 5. Đóng góp đã có bằng chứng

Tiến đã xuất P1 và P2 cho 0–3. Khoa có hai bản xuất CVAT cho 16–24, kết quả đối chiếu hình học 0–3 và bảng rà frame gối. Phần việc còn lại của nhóm cần đối chiếu các tệp từng thành viên và [biên bản kiểm chéo](../../KIEM_CHEO.md) khi có dữ liệu.

## 6. Đề xuất cho lần sau

Lưu CSV ngay ở lần ghép đầu để tránh mất mốc so sánh. Tại mỗi frame gối, ghi thêm chiều dài, rộng, cao, yaw và số điểm trong khối của hai bên. Với vật sát ngưỡng 10 điểm, xem hình chiếu cạnh và ảnh camera trước khi sửa. Khi so hướng, quy đổi chênh lệch góc về khoảng từ −π đến π để tránh báo sai ở điểm nối vòng.
