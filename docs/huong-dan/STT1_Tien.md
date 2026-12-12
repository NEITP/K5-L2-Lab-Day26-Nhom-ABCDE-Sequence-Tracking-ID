# Hướng dẫn hoàn thành Day 26 · STT 1 (Đinh Quốc Tiến (Lead))

- **MSSV:** `2A202603028`
- **STT (khớp tên tệp JSON):** `1` → `nop_bai/p1/1.json`, `nop_bai/p1/goc/1.json`, `nop_bai/p2/1.json`, `nop_bai/p2/goc/1.json`
- **Khúc frame phụ trách:** **`0–3`** (gối frame `3` với STT 2 (Vinh); đóng góp frame `0, 1, 2, 3` vào bản ghép)
- **Kiểm chéo vòng tròn:** Kiểm khúc **`3–7 (STT 2 · Vinh)`**
- **Vai trò chính:** Trưởng nhóm (`TEAM.md`, ghép tệp `tools/ghep.py`, tự kiểm `tools/kiem_tra.py`, nộp form Phase 1, quản lý `main`)
- **Nhánh Git của bạn:** `feat/stt1-tien-lead`
- **Tệp độc quyền trên nhánh (chống conflict):** `nop_bai/p1/{1,goc/1,nhom}.json`, `nop_bai/p2/{1,goc/1,nhom}.json`, `TEAM.md`, `report/team/2A202603028_DinhQuocTien.md`, `docs/huong-dan/STT1_Tien.md`

> **QUY ĐỊNH LIÊM CHÍNH BẮT BUỘC (`RULES.md`):** Tuyệt đối **không** dùng nhãn KITTI gốc hay model dự đoán/auto-annotation thay cho gán tay trên CVAT (vi phạm bị **0 điểm**). **Không sửa tệp trong `goc/`** sau khi đã xuất bản gốc (chấm 30 điểm cá nhân). **Không sửa `nop_bai/p1/`** sau khi nhóm push commit `Phase 1`.

---

## Phút 0–20 · CP1: Mở CVAT 2.81.0, clone đúng nhánh và tạo task `P1`

### 1. Clone repo và chuyển sang nhánh của bạn

```powershell
git clone https://github.com/NEITP/K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID.git
cd K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID
git checkout feat/stt1-tien-lead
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
3. Nếu frame `0` hoặc `12` không nằm trong khúc `0–3`, bạn có thể xóa cho gọn (để nguyên cũng được vì `tools/ghep.py` tự lọc theo khúc).

---

## Phút 40–130 · CP3: Phase 1 — Gán cuboid (`0–3`), kiểm chéo & nộp mốc `Phase 1`

1. **Gán cuboid chế độ `Shape` (phút 40–110):**
   - Gán đầy đủ mọi vật hợp lệ trong khúc **`0–3`** (gồm cả frame gối ở hai đầu). Lưu thường xuyên bằng `Ctrl+S`.
2. **Xuất `annotations.json` & lưu bản gốc cá nhân (C2 — 20 điểm):**
   - Ở trang **Tasks**, chọn menu của task `P1` → **Backup Task** → tải `.zip` ở trang **Requests**.
   - **Giải nén ở thư mục NGOÀI repo** (tránh lẫn `data/pointcloud/` vào Git), lấy tệp `annotations.json`.
   - Chép vào **2 vị trí giống hệt nhau**:
     - `nop_bai/p1/1.json` (bản sẽ sửa theo kiểm chéo)
     - **`nop_bai/p1/goc/1.json`** (**KHÔNG BAO GIỜ SỬA LẠI TỆP NÀY**)
3. **Kiểm chéo vòng tròn & xử lý `khac_biet_p1.csv` (phút 110–130):**
   - Bạn kiểm khúc **`3–7 (STT 2 · Vinh)`**, gửi danh sách lỗi (Phase, Frame, Vật, Vấn đề, Trạng thái sửa) cho **STT 4 (Quý)** ghi tập trung vào `KIEM_CHEO.md`.
   - Chủ khúc tự sửa lỗi trong CVAT, xuất lại `annotations.json` và **chỉ ghi đè `nop_bai/p1/1.json`** (giữ nguyên `nop_bai/p1/goc/1.json`).
   - Phối hợp với hàng xóm ở frame gối để xử lý hết dòng liên quan trong `khac_biet_p1.csv` (lớp giống nhau, kích thước lệch ≤ 15%, hướng lệch ≤ 15°).
4. **Push Phase 1 trước phút 125** để STT 1 (Tiến) kịp ghép `nop_bai/p1/nhom.json`, chạy `kiem_tra.py --phase 1 --so-nguoi 5`, push commit `Phase 1` và nộp form trước phút 130:
   ```powershell
   git status --short
   git add nop_bai/p1/1.json nop_bai/p1/goc/1.json
   git commit -m "feat(stt1): submit Phase 1 cuboids (frames 0–3)"
   git push origin feat/stt1-tien-lead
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
   - Trong khúc **`0–3`**, với mỗi vật xuất hiện `≥ 2` frame: bấm **`M`** (Merge — **không dùng `G` Group!**), chọn khối của vật ở **mọi frame** nó xuất hiện (`F`/`D` chuyển frame), bấm **`M`** lần nữa để chốt thành `CUBOID TRACK` (gộp nhầm thì tách bằng `Alt+M`).
   - Vật chỉ xuất hiện ở **1 frame** trong khúc (ví dụ ngay tại frame gối): giữ nguyên `CUBOID SHAPE`, vẫn mở `DETAILS` điền đúng `gid` chung của nhóm để `tools/ghep.py` tự nối Track!
   - Vật bị che khuất hẳn rồi hiện lại: giữ chung 1 Track, bật **Occluded (`Q`)** tại frame nội suy 0 điểm; ra khỏi vùng gán thì bật **Outside (`O`)**.
3. **Quy trình cấp `gid` của riêng STT 1:**
   Bạn là **Người 1 (khúc `0–3`)**: cấp `gid` đầu tiên theo số nguyên dương liên tiếp `1, 2, 3, ...` (không thêm số 0 ở đầu) cho mọi vật trong frame `0–3`, gửi ngay danh sách `gid` (đặc biệt các vật xuất hiện ở **frame gối `3`**) cho **STT 3 (Phong)** ghi vào `SO_ID.csv` và báo **STT 2 (Vinh)** nhận tiếp ở frame `3`.
4. **Kiểm tra màu & xuất Phase 2 (C4 — 10 điểm cá nhân):**
   - Bật **Color by → Instance**, tua toàn bộ khúc `0–3` kiểm tra mỗi vật giữ đúng 1 màu ổn định, không đổi lớp/méo kích thước.
   - `Ctrl+S` → **Backup Task** → giải nén **ngoài repo** → chép `annotations.json` vào **2 chỗ**:
     - `nop_bai/p2/1.json`
     - **`nop_bai/p2/goc/1.json`** (**KHÔNG BAO GIỜ SỬA LẠI TỆP NÀY**)
   - Nếu `khac_biet_p2.csv` báo lỗi ở frame gối của bạn (`thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp`), sửa trên CVAT và **chỉ ghi đè `nop_bai/p2/1.json`**.
   - Commit & push lên `feat/stt1-tien-lead`:
     ```powershell
     git add nop_bai/p2/1.json nop_bai/p2/goc/1.json
     git commit -m "feat(stt1): submit Phase 2 tracks and gid (frames 0–3)"
     git push origin feat/stt1-tien-lead
     ```

---

## Vai trò chuyên trách của STT 1 (Trưởng nhóm (`TEAM.md`, ghép tệp `tools/ghep.py`, tự kiểm `tools/kiem_tra.py`, nộp form Phase 1, quản lý `main`))

1. **Ghép & nộp mốc Phase 1 (phút 110–130):**
   - Merge 5 nhánh (`feat/stt1..5`) vào `main` sau khi cả 5 bạn đã push `nop_bai/p1/<STT>.json` và `goc/<STT>.json` (cùng `QUYET_DINH.md` từ STT 2, `KIEM_CHEO.md` từ STT 4).
   - Chạy ghép đủ **5 tệp**:
     ```powershell
     python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
   - Mở `khac_biet_p1.csv` (ghi lại **số dòng bất đồng ban đầu** gửi STT 5 Khoa đưa vào `group_report.md`), điều phối 2 người liên quan ở mỗi dòng sửa trong CVAT rồi ghép lại cho đến khi sạch lỗi.
   - Chép `nhom_p1.json` thành **`nop_bai/p1/nhom.json`** (đúng tên `nhom.json`!):
     ```powershell
     Copy-Item nhom_p1.json nop_bai/p1/nhom.json -Force
     python tools/kiem_tra.py --phase 1 --so-nguoi 5
     ```
   - Đạt `0 lỗi` → kiểm `git status --short` (không stage `.zip`, `nhom_p1.json`, `khac_biet_p1.csv`) → commit với lời nhắn chính xác **`Phase 1`** và push `main` trước phút 130:
     ```powershell
     git add TEAM.md QUYET_DINH.md KIEM_CHEO.md nop_bai/p1
     git commit -m "Phase 1"
     git push origin main
     ```
   - Điền **[Form nộp Phase 1](https://docs.google.com/forms/d/e/1FAIpQLSfvNA5SqNbL5TdMYUgxN8H1xjijw7CXsfwfcQts3Ve3J_xxMA/viewform)** (họ tên & MSHV trưởng nhóm, MSHV 4 thành viên, link repo, 7 ký tự đầu commit `Phase 1`, tải lên `nop_bai/p1/nhom.json`).
2. **Ghép Phase 2 & nộp cuối (phút 200–240):**
   - Merge bản Phase 2 của 5 nhánh (kèm `SO_ID.csv` từ STT 3, `KIEM_CHEO.md` từ STT 4) vào `main`, rồi chạy ghép `--track`:
     ```powershell
     python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json nop_bai/p2/5.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
     ```
   - Ghi lại **số dòng bất đồng ban đầu** của `khac_biet_p2.csv` cho STT 5 Khoa, xử lý sạch lỗi `thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp`.
   - Mở `nhom_p2.zip` trong CVAT với **Color by → Instance**, tua đủ 25 frame kiểm tra 4 frame nối (`3, 7, 11, 16`).
   - Chép `nhom_p2.json` thành **`nop_bai/p2/nhom.json`**, merge đủ `report/team/group_report.md` và 5 báo cáo cá nhân, chạy:
     ```powershell
     Copy-Item nhom_p2.json nop_bai/p2/nhom.json -Force
     python tools/kiem_tra.py --phase 2 --so-nguoi 5
     ```
   - Đạt `0 lỗi` → kiểm `git status --short` → commit & push `main`!

---

## Phút 225–240 · CP5: Hoàn thiện báo cáo cá nhân & nộp LMS

1. Mở `report/team/2A202603028_DinhQuocTien.md`, điền đầy đủ **5 mục** và **xóa sạch mọi dấu `...`** (vì `tools/kiem_tra.py` sẽ báo lỗi nếu còn dòng `...` hoặc placeholder!). Cập nhật luôn email thật (hoặc GitHub noreply) nếu cần.
2. Push bản báo cáo cá nhân lên `feat/stt1-tien-lead`:
   ```powershell
   git add report/team/2A202603028_DinhQuocTien.md
   git commit -m "docs(stt1): complete individual report for Day 26"
   git push origin feat/stt1-tien-lead
   ```
3. Sau khi STT 1 (Tiến) merge đủ 5 nhánh, chạy `python tools/kiem_tra.py --phase 2 --so-nguoi 5` đạt `0 lỗi` và push `main`:
   - Mở `https://github.com/NEITP/K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID` trong **cửa sổ ẩn danh** kiểm tra repo đang `public` và đủ tệp.
   - **Tự nộp link repo public này lên LMS bằng tài khoản cá nhân** trước hạn (ca sáng: `23:59` cùng ngày; ca chiều/tối: `11:59` ngày hôm sau).
