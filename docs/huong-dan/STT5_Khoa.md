# Hướng dẫn hoàn thành Day 26 · STT 5 (Phùng Danh Khoa)

- **MSSV:** `2A202603206`
- **STT (khớp tên tệp JSON):** `5` → `nop_bai/p1/5.json`, `nop_bai/p1/goc/5.json`, `nop_bai/p2/5.json`, `nop_bai/p2/goc/5.json`
- **Khúc frame phụ trách:** **`16–24`** (gối frame `16` với STT 4 (Quý); đóng góp frame `17..24` vào bản ghép)
- **Kiểm chéo vòng tròn:** Kiểm khúc **`0–3 (STT 1 · Tiến)`**
- **Vai trò chính:** Viết báo cáo nhóm (`report/team/group_report.md`) kiêm Kiểm hướng và kích thước tại 4 frame gối (`3, 7, 11, 16`)
- **Nhánh Git của bạn:** `feat/stt5-khoa-report`
- **Tệp độc quyền trên nhánh (chống conflict):** `report/team/group_report.md`, `nop_bai/p1/{5,goc/5}.json`, `nop_bai/p2/{5,goc/5}.json`, `report/team/2A202603206_PhungDanhKhoa.md`, `docs/huong-dan/STT5_Khoa.md`

> **QUY ĐỊNH LIÊM CHÍNH BẮT BUỘC (`RULES.md`):** Tuyệt đối **không** dùng nhãn KITTI gốc hay model dự đoán/auto-annotation thay cho gán tay trên CVAT (vi phạm bị **0 điểm**). **Không sửa tệp trong `goc/`** sau khi đã xuất bản gốc (chấm 30 điểm cá nhân). **Không sửa `nop_bai/p1/`** sau khi nhóm push commit `Phase 1`.

---

## Phút 0–20 · CP1: Mở CVAT 2.81.0, clone đúng nhánh và tạo task `P1`

### 1. Clone repo và chuyển sang nhánh của bạn

```powershell
git clone https://github.com/NEITP/K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID.git
cd K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID
git checkout feat/stt5-khoa-report
```

*(Nếu Windows báo lỗi SSL `SEC_E_UNTRUSTED_ROOT`, chạy một lần: `git config --global http.sslBackend openssl`.)*

### 2. Khởi động CVAT 2.81.0 & tạo task `P1`
1. Mở Docker Desktop. Nếu máy đang ở CVAT bản khác (ví dụ 2.83 từ Day 25), thử mở `cvat/d26_nhom_backup.zip` trước; nếu báo lỗi định dạng backup thì quay về `v2.81.0`:
   ```bash
   git checkout v2.81.0
   docker compose up -d
   ```
2. Vào `http://localhost:8080` → **Tasks → + → Create from backup** → chọn `cvat/d26_nhom_backup.zip`.
3. Đổi ngay tên task mặc định `d26v2-nhom-25` thành **`P1`** (để không nhầm với `P2`).
4. Mở job kiểm tra: đủ point cloud + ảnh camera, 5 nhãn (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), 25 frame `0–24`, chưa có khối nào.

---

## Phút 20–40 · CP2: Hiệu chỉnh đồng thuận trên frame `0` và frame `12`

1. Gán độc lập **frame 0** và **frame 12** trong task `P1` theo `GUIDELINE.md`:
   - Chỉ gán vật **thấy trong ảnh camera**, cách xe ego **≤ 40 m**, có **≥ 10 điểm LiDAR**.
   - 5 lớp: `Car`, `Van`, `Truck` (không rơ-moóc rời), `Pedestrian` (gồm người **dắt** xe đạp), `Cyclist` (người **đang ngồi** trên xe đạp).
   - Soi đủ 3 góc (Top, Side, Front), đáy chạm mặt đường, ôm sát thân (không tính gương/ăng-ten), mũi chỉ đầu xe/mặt người; đặt `occlusion` (`0/1/2`), `truncated` (`có/không`), `uncertain` (`có/không`); **để trống `gid`**.
2. Cả 5 người đặt kết quả cạnh nhau so số vật, lớp, hướng, kích thước; mọi điểm chốt gửi cho **STT 2 (Vinh)** ghi tập trung vào `QUYET_DINH.md`.
3. Nếu frame `0` hoặc `12` không nằm trong khúc `16–24`, bạn có thể xóa cho gọn (để nguyên cũng được vì `tools/ghep.py` tự lọc theo khúc).

---

## Phút 40–130 · CP3: Phase 1 — Gán cuboid (`16–24`), kiểm chéo & nộp mốc `Phase 1`

1. **Gán cuboid chế độ `Shape` (phút 40–110):**
   - Gán đầy đủ mọi vật hợp lệ trong khúc **`16–24`** (gồm cả frame gối ở hai đầu). Lưu thường xuyên bằng `Ctrl+S`.
2. **Xuất `annotations.json` & lưu bản gốc cá nhân (C2 — 20 điểm):**
   - Ở trang **Tasks**, chọn menu của task `P1` → **Backup Task** → tải `.zip` ở trang **Requests**.
   - **Giải nén ở thư mục NGOÀI repo** (tránh lẫn `data/pointcloud/` vào Git), lấy tệp `annotations.json`.
   - Chép vào **2 vị trí giống hệt nhau**:
     - `nop_bai/p1/5.json` (bản sẽ sửa theo kiểm chéo)
     - **`nop_bai/p1/goc/5.json`** (**KHÔNG BAO GIỜ SỬA LẠI TỆP NÀY**)
3. **Kiểm chéo vòng tròn & xử lý `khac_biet_p1.csv` (phút 110–130):**
   - Bạn kiểm khúc **`0–3 (STT 1 · Tiến)`**, gửi danh sách lỗi (Phase, Frame, Vật, Vấn đề, Trạng thái sửa) cho **STT 4 (Quý)** ghi tập trung vào `KIEM_CHEO.md`.
   - Chủ khúc tự sửa lỗi trong CVAT, xuất lại `annotations.json` và **chỉ ghi đè `nop_bai/p1/5.json`** (giữ nguyên `nop_bai/p1/goc/5.json`).
   - Phối hợp với hàng xóm ở frame gối để xử lý hết dòng liên quan trong `khac_biet_p1.csv` (lớp giống nhau, kích thước lệch ≤ 15%, hướng lệch ≤ 15°).
4. **Push Phase 1 trước phút 125** để STT 1 (Tiến) kịp ghép `nop_bai/p1/nhom.json`, chạy `kiem_tra.py --phase 1 --so-nguoi 5`, push commit `Phase 1` và nộp form trước phút 130:
   ```powershell
   git status --short
   git add nop_bai/p1/5.json nop_bai/p1/goc/5.json
   git commit -m "feat(stt5): submit Phase 1 cuboids (frames 16–24)"
   git push origin feat/stt5-khoa-report
   ```
   *(Sau khi commit `Phase 1` đã push lên `main`, **tuyệt đối không sửa bất kỳ tệp nào trong `nop_bai/p1/`**.)*

---

## Phút 140–225 · CP4: Phase 2 — Tracking (`M`) và cấp `gid`

1. **Tạo task `P2` từ bản ghép Phase 1:**
   - Đồng bộ `main` mới nhất (đã có đủ `nop_bai/p1/1.json`..`5.json`) và chạy lại lệnh ghép Phase 1 để tạo `nhom_p1.zip` trên máy (`.zip` bị `.gitignore` bỏ qua):
     ```powershell
     git fetch origin
     git merge origin/main
     python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
   - Vào CVAT → **Tasks → + → Create from backup** → chọn `nhom_p1.zip` → đổi tên ngay thành **`P2`**.
2. **Nối cuboid thành Track (phút 140–200):**
   - Trong khúc **`16–24`**, với mỗi vật xuất hiện `≥ 2` frame: bấm **`M`** (Merge — **không dùng `G` Group!**), chọn khối của vật ở **mọi frame** nó xuất hiện (`F`/`D` chuyển frame), bấm **`M`** lần nữa để chốt thành `CUBOID TRACK` (gộp nhầm thì tách bằng `Alt+M`).
   - Vật chỉ xuất hiện ở **1 frame** trong khúc (ví dụ ngay tại frame gối): giữ nguyên `CUBOID SHAPE`, vẫn mở `DETAILS` điền đúng `gid` chung của nhóm để `tools/ghep.py` tự nối Track!
   - Vật bị che khuất hẳn rồi hiện lại: giữ chung 1 Track, bật **Occluded (`Q`)** tại frame nội suy 0 điểm; ra khỏi vùng gán thì bật **Outside (`O`)**.
3. **Quy trình cấp `gid` của riêng STT 5:**
   Nhận `gid` của các vật có mặt ở **frame gối `16`** từ **STT 4 (Quý)** và giữ nguyên đúng các `gid` đó cho khúc `16–24`. Chỉ cấp số `gid` mới nối tiếp (xác nhận với STT 3 trong `SO_ID.csv`) cho vật mới xuất hiện từ frame `17` đến `24`.
4. **Kiểm tra màu & xuất Phase 2 (C4 — 10 điểm cá nhân):**
   - Bật **Color by → Instance**, tua toàn bộ khúc `16–24` kiểm tra mỗi vật giữ đúng 1 màu ổn định, không đổi lớp/méo kích thước.
   - `Ctrl+S` → **Backup Task** → giải nén **ngoài repo** → chép `annotations.json` vào **2 chỗ**:
     - `nop_bai/p2/5.json`
     - **`nop_bai/p2/goc/5.json`** (**KHÔNG BAO GIỜ SỬA LẠI TỆP NÀY**)
   - Nếu `khac_biet_p2.csv` báo lỗi ở frame gối của bạn (`thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp`), sửa trên CVAT và **chỉ ghi đè `nop_bai/p2/5.json`**.
   - Commit & push lên `feat/stt5-khoa-report`:
     ```powershell
     git add nop_bai/p2/5.json nop_bai/p2/goc/5.json
     git commit -m "feat(stt5): submit Phase 2 tracks and gid (frames 16–24)"
     git push origin feat/stt5-khoa-report
     ```

---

## Vai trò chuyên trách của STT 5 (Viết báo cáo nhóm (`report/team/group_report.md`) kiêm Kiểm hướng và kích thước tại 4 frame gối (`3, 7, 11, 16`))

1. **Kiêm Kiểm hướng và kích thước tại 4 frame gối (`3, 7, 11, 16`) & trong `khac_biet_p1/p2.csv`:**
   - Ngay khi STT 1 (Tiến) chạy `tools/ghep.py` ở Phase 1 và Phase 2, đọc ngay `khac_biet_p1.csv` và `khac_biet_p2.csv`.
   - Chú ý đặc biệt hai lỗi hay lặp ở chỗ nối: **`kích thước lệch quá 15%`** và **`hướng lệch quá 15 độ`** (ngoài ra kiểm luôn kích thước một Track có bị co giãn bất thường giữa các frame không).
   - Nhắc 2 thành viên hai bên frame gối thống nhất và gửi ghi nhận cho STT 4 (Quý) vào `KIEM_CHEO.md`.
2. **Sở hữu duy nhất `report/team/group_report.md` (phút 225–240):**
   - Hoàn thiện đủ 6 mục trong `report/team/group_report.md` (và **xóa sạch mọi dấu `...`** để qua `tools/kiem_tra.py --phase 2 --so-nguoi 5`):
     - Mục 1: Thông tin nhóm (`NhomABCDE`, 5 thành viên).
     - Mục 2: Tóm tắt buổi hiệu chỉnh frame 0 và frame 12 (lấy từ `QUYET_DINH.md` của STT 2).
     - Mục 3: Bảng số liệu bất đồng **trước và sau xử lý** từ `khac_biet_p1.csv` và `khac_biet_p2.csv` (lấy từ STT 1).
     - Mục 4: **3 ca khó nhất** (frame, vật/`gid`, ý kiến khác nhau, cách chốt, lý do).
     - Mục 6: Đề xuất bổ sung `GUIDELINE.md` / quy trình kiểm chéo nếu làm lại.
   - Commit & push trước phút 235:
     ```powershell
     git add report/team/group_report.md report/team/2A202603206_PhungDanhKhoa.md
     git commit -m "docs(stt5): finalize group_report.md and STT5 personal report"
     git push origin feat/stt5-khoa-report
     ```

---

## Phút 225–240 · CP5: Hoàn thiện báo cáo cá nhân & nộp LMS

1. Mở `report/team/2A202603206_PhungDanhKhoa.md`, điền đầy đủ **5 mục** và **xóa sạch mọi dấu `...`** (vì `tools/kiem_tra.py` sẽ báo lỗi nếu còn dòng `...` hoặc placeholder!). Cập nhật luôn email thật (hoặc GitHub noreply) nếu cần.
2. Push bản báo cáo cá nhân lên `feat/stt5-khoa-report`:
   ```powershell
   git add report/team/2A202603206_PhungDanhKhoa.md
   git commit -m "docs(stt5): complete individual report for Day 26"
   git push origin feat/stt5-khoa-report
   ```
3. Sau khi STT 1 (Tiến) merge đủ 5 nhánh, chạy `python tools/kiem_tra.py --phase 2 --so-nguoi 5` đạt `0 lỗi` và push `main`:
   - Mở `https://github.com/NEITP/K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID` trong **cửa sổ ẩn danh** kiểm tra repo đang `public` và đủ tệp.
   - **Tự nộp link repo public này lên LMS bằng tài khoản cá nhân** trước hạn (ca sáng: `23:59` cùng ngày; ca chiều/tối: `11:59` ngày hôm sau).
