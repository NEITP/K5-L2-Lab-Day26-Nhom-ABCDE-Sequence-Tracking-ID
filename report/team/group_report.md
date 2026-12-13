# Day 26 · NhomABCDE · K5-L2

Năm thành viên phụ trách 25 frame. [Bản ghép P1](../../nop_bai/p1/nhom.json) có **297 Shape**. [Bản ghép P2](../../nop_bai/p2/nhom.json) có **19 Track** với 302 khối hiện diện, trong đó 5 khối bị che. Cả bốn điểm nối đều khớp theo công cụ. Nhóm còn cần rà các trường hợp sát ngưỡng 10 điểm, vượt 40 m và thay đổi kích thước xe.

## 1. Phân công và kết quả từng đoạn

Tên thành viên dẫn đến báo cáo cá nhân. Xem [TEAM.md](../../TEAM.md) để đối chiếu mã sinh viên và vai trò.

| Thành viên | Frame | Shape P1 gốc | Shape P1 sau sửa | Track P2 gốc | Track P2 sau sửa |
|---|---|---:|---:|---:|---:|
| [Đinh Quốc Tiến](2A202603028_DinhQuocTien.md) | 0–3 | 66 | 66 | 17 | 17 |
| [Trần Đình Quang Vinh](2A202603041_TranDinhQuangVinh.md) | 3–7 | 88 | 79 | 18 | 17 |
| [Trần Phạm Hoàng Phong](2A202603198_TranPhamHoangPhong.md) | 7–11 | 83 | 67 | 15 | 15 |
| [Nguyễn Công Quý](2A202603149_NguyenCongQuy.md) | 11–16 | 6 | 66 | 1 và 6 Shape rời | 14 |
| [Phùng Danh Khoa](2A202603206_PhungDanhKhoa.md) | 16–24 | 71 | 71 | 11 | 11 |

Đoạn 11–16 trên bản ghép dùng [bản phục hồi của Phong](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID/commit/6e92a95). Tệp gốc của Quý vẫn được giữ riêng. Mỗi đoạn đều có frame bàn giao nên cộng trực tiếp các dòng trên sẽ đếm trùng.

## 2. Hiệu chỉnh và nối đoạn

| Frame | Khối tham khảo | Khối bản ghép | Khác biệt chính |
|---:|---:|---:|---|
| 0 | 18 | 15 | Bỏ nhãn Truck trên xe buýt, một xe van xa và một xe đỗ xa. |
| 12 | 13 | 12 | Bỏ nhãn Truck trên xe buýt. Hai người đi bộ bên trái lệch kích thước trên 15% giữa hai bản. |

Đây là kết quả so hai bộ dữ liệu. Chưa có số đếm riêng của cả năm người ở hai frame này. Xem mục 1 và 9 trong [sổ quyết định](../../QUYET_DINH.md).

| Frame nối | Hai đoạn | Cặp P1 khớp | Cặp P2 khớp | Lệch tâm XY lớn nhất | Lệch hướng lớn nhất | Lệch kích thước lớn nhất P1 |
|---:|---|---:|---:|---:|---:|---:|
| 3 | Tiến và Vinh | 17/17 | 17/17 | 0,261 m | 8,29° | 1,11% |
| 7 | Vinh và Phong | 14/14 | 15/15 | 0,223 m | 9,20° | 14,15% |
| 11 | Phong và Quý | 12/12 | 12/12 | 0 m | 0° | 0% |
| 16 | Quý và Khoa | 9/9 | 9/9 | 0 m | 0° | 0% |

Ở frame 7, P2 giữ xe 13 qua lúc bị che. Hai đầu đoạn phục hồi dùng hình học từ đoạn liền kề, vì vậy độ lệch bằng 0 ở frame 11 và 16.

## 3. Chênh lệch trước và sau xử lý

Số dòng dưới đây được tính lại bằng [ghep.py](../../tools/ghep.py) từ các tệp gốc và bản sau sửa. Một cặp có thể có nhiều chênh lệch.

| Phase | Hai bản gốc | Sau xử lý | Lỗi thường gặp |
|---|---|---:|---|
| P1 | 39 dòng trên bốn điểm nối | 0 | 34 khối chỉ một bên gán và 5 dòng lệch kích thước trên 15%. |
| P2 | 38 dòng tại hai điểm nối đọc được. Không có tổng cho cả chuỗi gốc. | 0 | 32 dòng khác ID, 4 dòng lệch kích thước và 2 khối thừa ở hai điểm nối đầu. |

| Frame | P1 gốc | P1 sau sửa | P2 gốc | P2 sau sửa |
|---:|---:|---:|---:|---:|
| 3 | 3 | 0 | 20 | 0 |
| 7 | 8 | 0 | 18 | 0 |
| 11 | 18 | 0 | Không đọc được đoạn 4 | 0 |
| 16 | 10 | 0 | Không đọc được đoạn 4 | 0 |

Trong [P2 gốc của Quý](../../nop_bai/p2/goc/4.json), trường `points` chứa số nguyên ở vị trí cần mảng tọa độ. Hai điểm nối liên quan không thể tính trên bộ gốc. [Biên bản kiểm chéo](../../KIEM_CHEO.md) ghi rõ các lần kiểm trung gian.

## 4. Ba trường hợp cần lưu ý

| Frame và ID | Quan sát | Xử lý trong dữ liệu | Cần thống nhất |
|---|---|---|---|
| 3–10 · Xe 16 | Tâm cách gốc PCD khoảng 40,28–40,51 m. Frame 3 có 9 điểm trong khối của Tiến và 13 điểm trong khối của Vinh. | Bản ghép giữ khối từ đoạn của Tiến ở frame 3. | Xác định cách đo 40 m và rà lại mép xe. Độ dài xe thay đổi khoảng 0,36 m trong cả chuỗi. |
| 4, 7, 9 · Người 17 và xe 13 | Các khối lần lượt còn 5, 8 và 3 điểm. Vật hiện lại ở frame tiếp theo. | P1 bỏ Shape. P2 giữ ID, bật Occluded. | Quy định rõ cách xử lý vùng còn 1–9 điểm. |
| 14–24 · Người 18 và 19 | 19 Shape có điểm gần nhất cách gốc PCD ít nhất 47,47 m. | Bản ghép vẫn giữ hai Track. Người 18 bị che ở frame 19 và người 19 bị che ở frame 22. | Kiểm tra hệ tọa độ và phạm vi trước khi chốt hai ID. |

## 5. Số khối thực sự đóng góp vào bản ghép

Mỗi frame gối được lấy một lần từ đoạn trước. Cột P2 đếm số khối hiện diện theo frame, bao gồm khối bị che.

| Đoạn | Frame được lấy | Shape P1 | Khối P2 | Khối bị che |
|---|---|---:|---:|---:|
| Tiến | 0–3 | 66 | 66 | 0 |
| Vinh | 4–7 | 62 | 64 | 2 |
| Phong | 8–11 | 53 | 54 | 1 |
| Quý · bản phục hồi | 12–16 | 54 | 54 | 0 |
| Khoa | 17–24 | 62 | 64 | 2 |
| **Cả nhóm** | **0–24** | **297** | **302** | **5** |

P1 có 191 Pedestrian, 70 Car, 22 Van và 14 Cyclist. P2 có 317 keyframe gồm 302 khối hiện diện và 15 mốc Outside. Cả 19 Track khớp lớp và frame đầu, cuối với [sổ ID](../../SO_ID.csv).

## 6. Đề xuất cho lần sau

- Thống nhất cách đo khoảng cách trước khi chia đoạn, kèm ví dụ về xe nằm một phần trong bán kính 40 m.
- Tách ví dụ cho vật còn 1–9 điểm, vật bị che hoàn toàn và vật đã rời vùng quan sát.
- Kiểm tra kiểu dữ liệu của từng tệp trước khi ghép. Lưu kết quả lần đầu và lần cuối cùng mã commit để tránh nhầm số liệu.

**Nguồn và giới hạn.** AI biên tập báo cáo này từ bản nhóm `e08c0c8` và tính lại các bảng từ JSON. Một số đoạn có nhãn và báo cáo do AI tạo, như đã ghi trong báo cáo cá nhân. Kiểm tra cấu trúc và đối chiếu ID không xác nhận độ khít của mọi khối hay việc đáp ứng [quy định của lớp](../../RULES.md).
