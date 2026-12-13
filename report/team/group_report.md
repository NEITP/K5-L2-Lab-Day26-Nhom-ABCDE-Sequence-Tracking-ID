# Day 26 · NhomABCDE · K5-L2

## Bản nhóm bàn giao cho Tiến

Bản ghép trên nhánh Phong bao phủ frame 0–24, với 297 Shape ở P1 và 19 Track ở P2 (302 lượt hiện theo frame). Chạy `tools/ghep.py` trên năm bản làm việc cho kết quả 0 dòng bất đồng tại bốn frame gối ở mỗi phase. Frame 11 và 16 được dùng làm mốc của đoạn dựng bổ sung nên phép so ở hai frame đó chỉ kiểm tra tính nhất quán khi ghép.

Phong dùng Codex hỗ trợ dựng bản làm việc 11–16 từ RGB, LiDAR và hai mốc của STT 3, 5. Hai tệp `nop_bai/p1/4.json`, `nop_bai/p2/4.json` chứa đoạn phục hồi phục vụ bản nhóm. Hai tệp `goc/4.json` giữ dữ liệu Quý đã push ở commit `7899058` để truy nguyên và chấm phần cá nhân. Các bản gốc và bản làm việc của STT 1, 2, 3, 5 lấy từ các commit 8e4ac6c, 8a7845d, 638ec21 và 56af35d.

| Frame | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---:|---:|---:|---:|---:|---:|
| Cuboid phục hồi | 12 | 12 | 11 | 11 | 11 | 9 |

Trong bốn frame giữa, 45 cuboid đều đạt ngưỡng 10 điểm trong khối xoay, ít nhất 16 điểm. Cao độ được điều chỉnh theo mặt đường ở từng frame. Gid 14 của người đi xe đạp kết thúc ở frame 13 khi ra mép trái. Hai người xa phía phải mang gid 18 và 19 nối sang đoạn Khoa từ frame 14. Mốc đầu, cuối trong sổ ID được tính lại từ bản P2 ghép.

Bản kiểm tra trực quan trên máy Phong: [Task 4 P1](http://localhost:8080/tasks/4), [Task 5 P2](http://localhost:8080/tasks/5). Tiến có thể tái tạo bản nhóm từ năm tệp JSON của từng phase bằng lệnh trong HUONG_DAN.md. Khi tổng hợp các nhánh, chọn bản làm việc STT 4 và hai nhom.json từ nhánh Phong. Nếu có bản xuất cá nhân mới của Quý, cần đối chiếu lại đoạn này.

## Nhật ký trước khi dựng bổ sung

Bản tổng hợp tạm từ STT 1 (`8e4ac6c`), [STT 2](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/commit/8a7845d) và [STT 5](2A202603206_PhungDanhKhoa.md). Phần STT 2, STT 5 và báo cáo này có AI hỗ trợ. Chưa có kết quả ghép đủ năm đoạn.

## 1. Phân công và phạm vi

Theo [TEAM.md](../../TEAM.md), Tiến phụ trách frame 0–3 và ghép bài, Vinh phụ trách 3–7 và guideline, Phong phụ trách 7–11 và sổ ID, Quý phụ trách 11–16 và QC, Khoa phụ trách 16–24 và báo cáo. Bốn frame chung là 3, 7, 11 và 16.

## 2. Hiệu chỉnh và quy trình nối đoạn

Hai frame hiệu chỉnh là 0 và 12. Ở frame 0, xe van xanh còn rất xa. Đến frame 12 xe đã tiến gần, còn người đi xe đạp ở gần mép trái phía trước. Việc kiểm tra lớp và hướng cần bám vào ảnh, số điểm và chuyển động qua các frame liền kề. Theo [sổ quyết định của Vinh](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/blob/8a7845d/QUYET_DINH.md), bản tham khảo có 18 khối ở frame 0 và 13 ở frame 12. Tiến giữ 15 khối ở frame 0 sau khi loại xe buýt, xe van và xe đỗ xa. Chưa có số đếm độc lập của cả năm người.

| Frame gối | Hai đoạn cần so | Dữ liệu hiện có |
|---|---|---|
| 3 | Tiến và Vinh | 17 cặp khớp cả hai phase, cần kiểm tra số điểm gid 16 |
| 7 | Vinh và Phong | Vinh có 14 khối P1 và 15 lượt P2, gid 13 bị che. Chờ Phong |
| 11 | Phong và Quý | Chưa có hai bản xuất |
| 16 | Quý và Khoa | Phía Khoa có 9 khối, ID tạm |

## 3. Kết quả và bất đồng

| Đoạn | Khối P1 | Track P2 | Lượt hiện P2 | Khối P1 khớp P2 |
|---|---:|---:|---:|---:|
| 0–3 | 66 | 17 | 66 | 66 |
| 3–7 | 79 | 17 | 81 | 79 |
| 16–24 | 71 | 11 | 73 | 71 |

Cột cuối so lớp, frame và hình học giữa hai phase trong cùng một đoạn. Đếm track từng đoạn có thể trùng vật khi ghép chuỗi. Vinh giữ liên kết qua frame 4 và 7, Khoa qua frame 19 và 22. Mỗi đoạn vì vậy có thêm hai lượt hiện ở P2.

### Frame 3 · Tiến và Vinh

Chạy `khoi` và `so_sanh` trong [ghep.py](../../tools/ghep.py) cho hai đoạn 0–3 và 3–7, lần lượt trên các tệp `goc/` và bản làm việc. Một cặp có thể phát sinh nhiều dòng lỗi.

| Phase | Dòng lỗi gốc | Sau sửa | Thành phần lỗi gốc |
|---|---:|---:|---|
| P1 | 3 | 0 | 2 lệch kích thước, 1 khối chỉ Vinh gán |
| P2 | 20 | 0 | 17 khác gid, 2 lệch kích thước, 1 khối chỉ Vinh gán |

Trong 17 cặp, độ lệch kích thước lớn nhất giảm từ 18,04% xuống 1,11%. Chênh yaw lớn nhất giữ ở 8,29°, dưới ngưỡng 15°. Kết quả này xác nhận hai bên khớp theo tiêu chí ghép. Việc kiểm tra số điểm LiDAR vẫn cần làm riêng.

### Toàn bộ bốn frame gối

| Báo cáo ghép | Bất đồng lần đầu | Sau sửa | Lỗi phổ biến nhất |
|---|---|---|---|
| `khac_biet_p1.csv` | Chưa có CSV | Chưa ghép lại | Chưa xác định |
| `khac_biet_p2.csv` | Chưa có CSV | Chưa ghép lại | Chưa xác định |

## 4. Ba ca cần thống nhất

1. **Frame 3, Car gid 16.** Khối của Tiến chứa 9 điểm. Cần đối chiếu hình chiếu cạnh với đoạn Vinh để phân biệt vật thiếu điểm và khối cắt mất một phần thân. Chưa có quyết định loại vật.
2. **Frame 0–3, Car gid 13.** Chiều dài dao động 0,288 m trong khi yaw gần như giữ nguyên. Đề xuất cố định kích thước từ frame thấy rõ nhất, sau đó chỉnh tâm và hướng. Cần kiểm lại cùng xe khi xuất hiện ở đoạn cuối.
3. **Frame 19 và 22, hai người đi bộ xa phía phải.** Khối dự kiến còn lần lượt 3 và 4 điểm. Bản STT 5 bỏ hai khối dưới ngưỡng ở P1, giữ liên kết ở P2 bằng cờ Occluded cho gid tạm 18 và 19. Ảnh các frame 18–20 và 21–23 cho thấy hai người đi qua vùng có cột che ở vỉa hè phải. Cần kiểm tra [sổ ID](../../SO_ID.csv) trước khi chốt.

## 5. Đóng góp đã có bằng chứng

Tiến đã xuất P1 và P2 cho 0–3. Vinh đã đồng bộ 17 ID tại frame 3 và lập bảng bàn giao frame 7. Khoa có hai bản xuất CVAT cho 16–24, kết quả đối chiếu hình học 0–3 và bảng rà frame gối. Phần việc còn lại của nhóm cần đối chiếu các tệp từng thành viên và [biên bản kiểm chéo](../../KIEM_CHEO.md) khi có dữ liệu.

## 6. Đề xuất cho lần sau

Lưu CSV ngay ở lần ghép đầu để tránh mất mốc so sánh. Tại mỗi frame gối, ghi thêm chiều dài, rộng, cao, yaw và số điểm trong khối của hai bên. Với vật sát ngưỡng 10 điểm, xem hình chiếu cạnh và ảnh camera trước khi sửa. Khi so hướng, quy đổi chênh lệch góc về khoảng từ −π đến π để tránh báo sai ở điểm nối vòng.

## Cập nhật kiểm tra đoạn 7–11

Bản xuất STT 3 có 67 Shape P1 và 15 Track P2. Điểm nối STT 2–3 ở frame 7 có 0 dòng bất đồng ở mỗi phase sau QA. Sổ ID dùng dữ liệu hiện có của STT 1, 2, 3 và 5. Đã nhận bản STT 4 tại 7899058. Ghép P1 có 13 bất đồng ở frame 11 và 10 ở frame 16. P2 dừng ở trường points của Track STT 4 trước khi tạo kết quả. Xem [báo cáo của Phong](2A202603198_TranPhamHoangPhong.md).
