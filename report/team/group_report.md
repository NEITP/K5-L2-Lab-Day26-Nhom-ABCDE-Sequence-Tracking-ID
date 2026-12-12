# Báo cáo nhóm

## Thông tin nhóm
- Tên nhóm: NhomABCDE
- Lớp: K5-L2
- Môn: CVAT 3D Tracking

## Thành viên
| STT | Tên | MSSV | Khúc frame |
| --: | ---- | ---- | --------- |
| 1 | Dinh Quoc Tien | 2A202603028 | 0-3 |
| 2 | Tran Dinh Quang Vinh | 2A202603041 | 3-7 |
| 3 | Tran Pham Hoang Phong | 2A202603198 | 7-11 |
| 4 | Nguyen Cong Quy | 2A202603149 | 11-16 |
| 5 | Phung Danh Khoa | 2A202603206 | 16-24 |

## Tóm tắt nhiệm vụ
- STT 1: Cuboid frame 0-3
- STT 2: Cuboid frame 3-7
- STT 3: Cuboid frame 7-11
- STT 4 (QC): Quan sát cuboid/tracking frame 11-16, KIEM_CHEO.md
- STT 5: Cuboid frame 16-24

## Kết quả Phase 1
- Tất cả file nop_bai/p1/* đã tạo xong.
- Kiem_tra.py pass: 0 lỗi, 1 cảnh báo (QUYET_DINH.md chua có dong).

## Kết quả Phase 2 (tentative)
- File nop_bai/p2/* đã tạo cho từng STT.
- SO_ID.csv đã định nghĩa gid cho 5 vật.
- Chờ ghép --track hoàn tất.

## Vấn đề cần sửa
- Chạy tools/ghep.py --track để nối Track qua các frame gối.
- Đảm bảo gid liên tục qua Phase 1 và Phase 2.
