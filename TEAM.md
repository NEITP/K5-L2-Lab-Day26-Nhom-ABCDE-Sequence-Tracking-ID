# NhomABCDE · Day 26 · K5-L2

[Kho mã nhóm](https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID) · [Báo cáo nhóm](report/team/group_report.md) · [Sổ quyết định](QUYET_DINH.md) · [Sổ ID](SO_ID.csv) · [Kiểm chéo](KIEM_CHEO.md)

## Phân công và báo cáo cá nhân

Chọn tên thành viên để xem báo cáo. STT cũng là số trong tên tệp JSON của từng người.

| STT | Họ tên | MSSV | Frame | Vai trò | Đoạn kiểm chéo |
|---:|---|---|---|---|---|
| 1 | [Đinh Quốc Tiến](report/team/2A202603028_DinhQuocTien.md) | 2A202603028 | 0–3 | Trưởng nhóm, ghép dữ liệu và kiểm tra hai phase | Vinh · 3–7 |
| 2 | [Trần Đình Quang Vinh](report/team/2A202603041_TranDinhQuangVinh.md) | 2A202603041 | 3–7 | Quy ước gán nhãn và sổ quyết định | Phong · 7–11 |
| 3 | [Trần Phạm Hoàng Phong](report/team/2A202603198_TranPhamHoangPhong.md) | 2A202603198 | 7–11 | Sổ ID và nối Track giữa các đoạn | Quý · 11–16 |
| 4 | [Nguyễn Công Quý](report/team/2A202603149_NguyenCongQuy.md) | 2A202603149 | 11–16 | Biên bản kiểm chéo | Khoa · 16–24 |
| 5 | [Phùng Danh Khoa](report/team/2A202603206_PhungDanhKhoa.md) | 2A202603206 | 16–24 | Báo cáo nhóm, kiểm tra hướng và kích thước | Tiến · 0–3 |


## Tệp đối chiếu

Mỗi cặp liên kết dẫn đến bản xuất ban đầu và bản dùng để ghép. Tên nhánh dưới đây dùng để tra lịch sử từng đoạn.

| Thành viên | Nhánh | P1 gốc | P1 sau kiểm | P2 gốc | P2 sau kiểm |
|---|---|---|---|---|---|
| Tiến | `feat/stt1-tien-lead` | [P1 gốc](nop_bai/p1/goc/1.json) | [P1 sau kiểm](nop_bai/p1/1.json) | [P2 gốc](nop_bai/p2/goc/1.json) | [P2 sau kiểm](nop_bai/p2/1.json) |
| Vinh | `feat/stt2-vinh-guideline` | [P1 gốc](nop_bai/p1/goc/2.json) | [P1 sau kiểm](nop_bai/p1/2.json) | [P2 gốc](nop_bai/p2/goc/2.json) | [P2 sau kiểm](nop_bai/p2/2.json) |
| Phong | `feat/stt3-phong-so-id` | [P1 gốc](nop_bai/p1/goc/3.json) | [P1 sau kiểm](nop_bai/p1/3.json) | [P2 gốc](nop_bai/p2/goc/3.json) | [P2 sau kiểm](nop_bai/p2/3.json) |
| Quý | `feat/stt4-quy-qc` | [P1 gốc](nop_bai/p1/goc/4.json) | [P1 sau kiểm](nop_bai/p1/4.json) | [P2 gốc](nop_bai/p2/goc/4.json) | [P2 sau kiểm](nop_bai/p2/4.json) |
| Khoa | `feat/stt5-khoa-report` | [P1 gốc](nop_bai/p1/goc/5.json) | [P1 sau kiểm](nop_bai/p1/5.json) | [P2 gốc](nop_bai/p2/goc/5.json) | [P2 sau kiểm](nop_bai/p2/5.json) |

Tiến phụ trách ghép [P1](nop_bai/p1/nhom.json), [P2](nop_bai/p2/nhom.json), kiểm tra cấu trúc và quản lý nhánh chính. Vinh phụ trách hai mốc hiệu chỉnh 0 và 12. Phong quản lý dãy ID và đã phục hồi đoạn 11–16 cho bản ghép. Quý phụ trách ghi nhận lỗi và theo dõi trạng thái sửa. Khoa tổng hợp kết quả và kiểm tra hướng, kích thước ở bốn frame gối.

**Nguồn thông tin.** Bảng phân công dựa trên bản nhóm `e08c0c8`. AI đã sắp xếp lại bảng và kiểm tra liên kết trên nhánh Vinh. Chi tiết nguồn nhãn và giới hạn kiểm tra nằm trong [báo cáo nhóm](report/team/group_report.md).
