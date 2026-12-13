# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- **Tên nhóm:** NhomABCDE (Lớp K5-L2)
- **Repo nhóm:** `K5-L2-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID`
- **Số thành viên:** 5 (STT 1 `0–3`, STT 2 `3–7`, STT 3 `7–11`, STT 4 `11–16`, STT 5 `16–24`; 4 frame gối: `3, 7, 11, 16`)
- **Thành viên, MSSV, khúc frame và vai trò:** xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả nhóm làm việc trên một repo fork công khai theo 5 nhánh độc lập (`feat/stt1-tien-lead` … `feat/stt5-khoa-report`), phân chia đúng bảng 5 người trong `PHOI_HOP.md` và giao quyền sở hữu duy nhất từng tệp sổ (`QUYET_DINH.md` → STT 2, `SO_ID.csv` → STT 3, `KIEM_CHEO.md` → STT 4, `group_report.md` → STT 5, ghép `tools/ghep.py` & kiểm tra `tools/kiem_tra.py` → STT 1).

Tại bước hiệu chỉnh **frame 0 và frame 12**, bản tham khảo ban đầu có `18` khối ở frame 0 và `13` khối ở frame 12; sau khi đối chiếu theo `GUIDELINE.md` (loại xe buýt không thuộc lớp `Truck`, loại xe van/xe đỗ quá xa hoặc ngoài góc camera), bản ghép chốt `15` khối ở frame 0 (`11` Pedestrian, `3` Car, `1` Cyclist) và `12` khối ở frame 12 (`7` Pedestrian, `3` Car, `1` Van, `1` Cyclist). Toàn bộ `14` điểm chốt về phạm vi 40 m, ngưỡng 10 điểm, phân biệt `Pedestrian`/`Cyclist`, và xử lý `Occluded` khi bị che tạm thời được ghi chi tiết trong [QUYET_DINH.md](../../QUYET_DINH.md).

| Frame gối | Hai đoạn nối | Kết quả đối chiếu sau sửa |
|---:|---|---|
| 3 | STT 1 (Tiến) ↔ STT 2 (Vinh) | Khớp `17/17` cặp ở cả P1 và P2 (`0` lỗi); lệch kích thước tối đa giảm từ `18,04%` xuống `1,11%`, chênh yaw `≤ 8,29°`. |
| 7 | STT 2 (Vinh) ↔ STT 3 (Phong) | Khớp `14/14` Shape P1 và `15/15` cặp Track P2 (gồm `gid 13` đánh dấu `Occluded`), lệch tâm XY tối đa `0,223 m` (`0` lỗi). |
| 11 | STT 3 (Phong) ↔ STT 4 (Quý) | Sau phục hồi đoạn `11–16` (giữ nguyên `goc/4.json`), khớp toàn bộ `12/12` cặp ở P1 và P2 (`0` lỗi). |
| 16 | STT 4 (Quý) ↔ STT 5 (Khoa) | Khớp toàn bộ `9/9` cặp ở P1 và P2 (`0` lỗi), liên thông `gid` (kể cả `gid 18, 19`) trong [SO_ID.csv](../../SO_ID.csv). |

## 3. Số liệu bất đồng trước và sau xử lý

### Thống kê 5 đoạn trên bản ghép cuối

| STT | Khúc (frame) | Khối P1 gốc (`goc/`) | Khối P1 sau sửa | Track P2 gốc (`goc/`) | Track P2 sau sửa |
|---:|---|---:|---:|---:|---:|
| 1 (Tiến) | 0–3 | 66 | 66 | 17 | 17 |
| 2 (Vinh) | 3–7 | 88 | 79 | 18 | 17 |
| 3 (Phong) | 7–11 | 83 | 67 | 15 | 15 |
| 4 (Quý) | 11–16 | 6 | 66 | 1 (+6 shape) | 14 |
| 5 (Khoa) | 16–24 | 71 | 71 | 11 | 11 |
| **Bản ghép nhóm (`nhom.json`)** | **0–24 (25 frame)** | **270 khối (ghép `goc/`)** | **297 khối** | — | **19 Track (317 keyframe)** |

### So sánh `khac_biet_p1.csv` và `khac_biet_p2.csv`

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 39 *(f3: 3, f7: 8, f11: 18, f16: 10 trên `goc/`)* | 0 | Khối chỉ một bên gán (thiếu/thừa vật ở frame gối, nhãn `Truck` trên xe buýt, người ngoài mép ảnh) và kích thước lệch > 15% |
| Phase 2 (`khac_biet_p2.csv`) | 20 tại frame 3 + lỗi định dạng `points` & xung đột lớp `gid 4` tại đoạn 11–16 | 0 | Khác `gid` giữa hai đoạn trước khi đồng bộ theo `SO_ID.csv` (`17` dòng tại frame 3), lỗi xuất `points` ở bản P2 gốc của STT 4 |

- Bản ghép cuối [nop_bai/p1/nhom.json](../../nop_bai/p1/nhom.json) (`297` Shape) và [nop_bai/p2/nhom.json](../../nop_bai/p2/nhom.json) (`19` Track khớp đủ `19/19` dòng trong [SO_ID.csv](../../SO_ID.csv)) đều đạt **`0 lỗi, 0 cảnh báo`** khi chạy `python tools/kiem_tra.py --phase 1 --so-nguoi 5` và `--phase 2 --so-nguoi 5`.

## 4. Ba ca khó nhất

1. **Frame 3–10, `Car` `gid 16` (ranh giới 40 m và ngưỡng 10 điểm LiDAR):** Tâm xe cách gốc PCD khoảng `40,07–40,28 m`; tại frame 3, khối của STT 1 chứa `9` điểm trong khi khối của STT 2 chứa `13` điểm (còn ở đoạn STT 3 frame 7–10 có `10–33` điểm nằm trong bán kính 40 m). Nhóm chốt tạm giữ `gid 16` theo phần thân xe nằm trong vùng 40 m để tránh đứt Track và ghi rõ giả định vào mục 12–13 của `QUYET_DINH.md`.
2. **Frame 4 (`Pedestrian` `gid 17`), frame 7 (`Car` `gid 13`) và frame 9 (`Pedestrian` `gid 17`) — vật bị che còn dưới 10 điểm rồi hiện lại:** Tại các frame này số điểm LiDAR giảm xuống `3–8` điểm do bị xe hoặc thân cây che khuất tạm thời. Nhóm thống nhất bỏ `Shape` ở Phase 1 tại các frame dưới 10 điểm, nhưng ở Phase 2 **giữ nguyên một Track và bật cờ `Occluded`** xuyên qua frame khuất thay vì cắt làm hai `gid` (mục 7 & 11 của `QUYET_DINH.md`).
3. **Frame 14–24, hai người đi bộ xa bên phải (`gid 18` và `gid 19`):** Hai người đi qua vùng cột che ở vỉa hè phải (frame 19 và 22 chỉ còn `3–4` điểm) và theo kiểm tra của STT 2, các Shape của hai đối tượng này nằm ở rìa xa (`> 47 m` từ gốc PCD). Nhóm giữ nhất quán liên kết Track bằng cờ `Occluded` tại frame 19 và 22, đồng bộ đầy đủ vào `SO_ID.csv` để đạt `0` lỗi nối tại frame 16, đồng thời ghi đề xuất rà lại chuẩn đo cự ly vào mục 14 của `QUYET_DINH.md`.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp và tệp bằng chứng của từng thành viên nằm trong [TEAM.md](../../TEAM.md), [KIEM_CHEO.md](../../KIEM_CHEO.md) và 5 báo cáo cá nhân:
- STT 1 (`0–3`, Trưởng nhóm): [2A202603028_DinhQuocTien.md](2A202603028_DinhQuocTien.md)
- STT 2 (`3–7`, Giữ guideline): [2A202603041_TranDinhQuangVinh.md](2A202603041_TranDinhQuangVinh.md)
- STT 3 (`7–11`, Giữ sổ ID): [2A202603198_TranPhamHoangPhong.md](2A202603198_TranPhamHoangPhong.md)
- STT 4 (`11–16`, QC): [2A202603149_NguyenCongQuy.md](2A202603149_NguyenCongQuy.md)
- STT 5 (`16–24`, Báo cáo nhóm & Kiểm hướng/kích thước): [2A202603206_PhungDanhKhoa.md](2A202603206_PhungDanhKhoa.md)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Làm rõ chuẩn đo cự ly 40 m trong `GUIDELINE.md`:** Quy định cụ thể đo 40 m theo tâm khối 3D hay theo điểm gần nhất của thân vật, đồng thời bổ sung quy tắc cho xe buýt (loại hẳn hay gộp lớp) để tránh lệch số vật ngay từ bước hiệu chỉnh frame 0 và 12.
2. **Bổ sung quy tắc cho vật bị che tạm thời còn 1–9 điểm:** Nêu rõ ở Phase 1 bỏ hay giữ Shape, và ở Phase 2 cho phép đặt `Occluded` khi điểm giảm dưới 10 nhưng vật vẫn đi tiếp ở frame liền sau.
3. **Siết quy trình kiểm tra sớm trước khi ghép:** Bắt buộc mỗi thành viên chạy thử `tools/ghep.py` cặp kề nhau ở frame gối và kiểm tra không giải nén `.zip` backup trong thư mục repo (tránh lộ `temp_cvat/` hay `nhom_p1.zip`), đồng thời lưu lại bản chụp `khac_biet_p1/p2.csv` lần ghép đầu làm bằng chứng so sánh trước/sau.
