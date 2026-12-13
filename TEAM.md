# Team

## Thông tin nhóm

- Tên nhóm: NhomABCDE
- Lớp / Level: K5-L2
- Repo nhóm: `K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID` (`https://github.com/NEITP/K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID`)

## Thành viên

Số thứ tự (`STT`) trong bảng này khớp với tên tệp cá nhân `1.json`–`5.json` và khúc frame nhóm 5 người theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Đinh Quốc Tiến (Lead) | 2A202603028 | 101045359+NEITP@users.noreply.github.com | 0–3 | Trưởng nhóm (`TEAM.md`, ghép `tools/ghep.py`, `tools/kiem_tra.py`, nộp form Phase 1, quản lý `main`) |
|   2 | Trần Đình Quang Vinh | 2A202603041 | cap-nhat-khi-nop | 3–7 | Giữ guideline (`QUYET_DINH.md`, chốt ca khó & hiệu chỉnh frame 0, 12) |
|   3 | Trần Phạm Hoàng Phong | 2A202603198 | cap-nhat-khi-nop | 7–11 | Giữ sổ ID (`SO_ID.csv`, điều phối dãy `gid` nối tiếp qua các frame gối) |
|   4 | Nguyễn Công Quý | 2A202603149 | cap-nhat-khi-nop | 11–16 | QC (`KIEM_CHEO.md`, tổng hợp biên bản kiểm chéo vòng tròn) |
|   5 | Phùng Danh Khoa | 2A202603206 | cap-nhat-khi-nop | 16–24 | Viết báo cáo nhóm (`report/team/group_report.md`) kiêm Kiểm hướng và kích thước tại các frame gối (`3, 7, 11, 16`) |

## Cá nhân

Mỗi thành viên có báo cáo riêng trong `report/team/` (ví dụ `report/team/2A202603028_DinhQuocTien.md`), làm việc trên nhánh `feat/stt1-tien-lead` đến `feat/stt5-khoa-report`.

### DinhQuocTien-2A202603028

- **STT & khúc phụ trách:** STT `1` · frame `0–3` (gối frame `3` với STT 2; kiểm chéo khúc `3–7` của STT 2).
- **Vai trò & phần việc cụ thể:** Trưởng nhóm — dựng khung `TEAM.md` & 3 sổ gốc, chạy `tools/ghep.py` Phase 1/2 tạo `nop_bai/p1/nhom.json` & `nop_bai/p2/nhom.json`, xử lý `khac_biet_p1/p2.csv`, chạy `tools/kiem_tra.py --so-nguoi 5`, nộp form Phase 1, merge nhánh về `main`.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p2/1.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `report/team/2A202603028_DinhQuocTien.md`.

### TranDinhQuangVinh-2A202603041

- **STT & khúc phụ trách:** STT `2` · frame `3–7` (gối frame `3` với STT 1 và frame `7` với STT 3; kiểm chéo khúc `7–11` của STT 3).
- **Vai trò & phần việc cụ thể:** Giữ guideline — điều phối hiệu chỉnh frame 0 và frame 12, ghi và chốt các ca khó vào `QUYET_DINH.md`, gán cuboid & tracking khúc `3–7`.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p1/2.json`, `nop_bai/p2/goc/2.json`, `nop_bai/p2/2.json`, `QUYET_DINH.md`, `report/team/2A202603041_TranDinhQuangVinh.md`.

### TranPhamHoangPhong-2A202603198

- **STT & khúc phụ trách:** STT `3` · frame `7–11` (gối frame `7` với STT 2 và frame `11` với STT 4; kiểm chéo khúc `11–16` của STT 4).
- **Vai trò & phần việc cụ thể:** Giữ sổ ID — quản lý duy nhất `SO_ID.csv` (`gid`, lớp, mô tả, frame đầu/cuối, người cấp), bảo đảm dãy `gid` nguyên dương liên tiếp không trùng/không sót qua 4 frame gối, gán cuboid & tracking khúc `7–11`.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json`, `nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`, `SO_ID.csv`, `report/team/2A202603198_TranPhamHoangPhong.md`.

### NguyenCongQuy-2A202603149

- **STT & khúc phụ trách:** STT `4` · frame `11–16` (gối frame `11` với STT 3 và frame `16` với STT 5; kiểm chéo khúc `16–24` của STT 5).
- **Vai trò & phần việc cụ thể:** QC — quản lý duy nhất biên bản kiểm chéo `KIEM_CHEO.md` cho cả Phase 1 và Phase 2, theo dõi trạng thái sửa lỗi của các chủ khúc, gán cuboid & tracking khúc `11–16`.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`, `report/team/2A202603149_NguyenCongQuy.md`.

### PhungDanhKhoa-2A202603206

- **STT & khúc phụ trách:** STT `5` · frame `16–24` (gối frame `16` với STT 4; kiểm chéo khúc `0–3` của STT 1).
- **Vai trò & phần việc cụ thể:** Viết báo cáo nhóm (`report/team/group_report.md`) kiêm Kiểm hướng và kích thước tại 4 frame gối (`3, 7, 11, 16`) và trong `khac_biet_p1/p2.csv`, gán cuboid & tracking khúc `16–24`.
- **Bằng chứng:** `nop_bai/p1/goc/5.json`, `nop_bai/p1/5.json`, `nop_bai/p2/goc/5.json`, `nop_bai/p2/5.json`, `report/team/group_report.md`, `report/team/2A202603206_PhungDanhKhoa.md`.
