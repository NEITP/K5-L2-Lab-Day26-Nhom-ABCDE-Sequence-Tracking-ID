# Báo cáo cá nhân — Nguyễn Công Quý (2A202603149)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Công Quý
- MSSV: 2A202603149
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (`KIEM_CHEO.md` — chủ trì biên bản kiểm chéo vòng tròn Phase 1 & Phase 2)
- Nhánh Git phụ trách: `feat/stt4-quy-qc`

## 2. Phần việc phụ trách

- Gán nhãn cuboid và tracking frame 11–16.
- Quản lý biên bản kiểm chéo KIEM_CHEO.md.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đã hoàn thành gán nhãn frame 0 và 12.
- **Phase 1 (cuboid khung `11–16`):** Đã hoàn thành vẽ khối cho mọi vật trong khúc.
- **Kiểm chéo & sửa lỗi (kiểm khúc `16–24 (STT 5 · Khoa)`):** Đã kiểm chéo và ghi nhận vào KIEM_CHEO.md.
- **Phase 2 (tracking & `gid`):** Đã gộp Track và gán gid theo SO_ID.csv.

### Số liệu đoạn 11–16 trong bản ghép

Bảng dưới do AI đối chiếu từ [P1](../../nop_bai/p1/4.json) và [P2](../../nop_bai/p2/4.json) trên nhánh nhóm. Quý phụ trách đoạn 11–16. Phong đã phục hồi đoạn này từ hai đầu bàn giao và dữ liệu camera, LiDAR. Hai tệp gốc được giữ riêng.

| Frame | Pedestrian | Car | Van | Cyclist | Shape P1 | Khối P2 |
|---:|---:|---:|---:|---:|---:|---:|
| 11 | 7 | 3 | 1 | 1 | 12 | 12 |
| 12 | 7 | 3 | 1 | 1 | 12 | 12 |
| 13 | 6 | 3 | 1 | 1 | 11 | 11 |
| 14 | 8 | 2 | 1 | 0 | 11 | 11 |
| 15 | 8 | 2 | 1 | 0 | 11 | 11 |
| 16 | 7 | 1 | 1 | 0 | 9 | 9 |
| **Tổng** | **43** | **14** | **6** | **3** | **66** | **66** |

Bản phục hồi có 14 Track. Khi ghép, frame 11 do đoạn của Phong đóng góp. Từ frame 12 đến 16 còn 54 Shape và 54 khối theo Track. Xem [biên bản kiểm chéo](../../KIEM_CHEO.md) để đối chiếu lỗi định dạng ở bản gốc.

## 4. Bằng chứng

- Bản gốc cá nhân (không sửa sau kiểm chéo): `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau kiểm chéo & xử lý bất đồng: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md` (toàn bộ dòng kiểm chéo Phase 1 & Phase 2 của 5 thành viên)

## 5. Tự đánh giá và bài học rút ra

- Đã hoàn thành nhiệm vụ QC và gán nhãn đúng hạn.
- Cần chú ý khớp nối gid tại các frame gối.
