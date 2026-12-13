# Hướng dẫn hoàn thành Day 26 · STT 3 (Trần Phạm Hoàng Phong)

- **MSSV:** `2A202603198`
- **STT (khớp tên tệp JSON):** `3` → `nop_bai/p1/3.json`, `nop_bai/p1/goc/3.json`, `nop_bai/p2/3.json`, `nop_bai/p2/goc/3.json`
- **Khúc frame phụ trách:** **`7–11`** (gối frame `7` với STT 2 (Vinh) và frame `11` với STT 4 (Quý); đóng góp frame `8, 9, 10, 11` vào bản ghép)
- **Kiểm chéo vòng tròn:** Kiểm khúc **`11–16 (STT 4 · Quý)`**
- **Vai trò chính:** Giữ sổ ID (`SO_ID.csv` — quản lý duy nhất dãy `gid` toàn nhóm)
- **Nhánh Git của bạn:** `feat/stt3-phong-so-id`
- **Tệp độc quyền trên nhánh (chống conflict):** `SO_ID.csv`, `nop_bai/p1/{3,goc/3}.json`, `nop_bai/p2/{3,goc/3}.json`, `report/team/2A202603198_TranPhamHoangPhong.md`, `docs/huong-dan/STT3_Phong.md`

> **QUY ĐỊNH LIÊM CHÍNH BẮT BUỘC (`RULES.md`):** Tuyệt đối **không** dùng nhãn KITTI gốc hay model dự đoán/auto-annotation thay cho gán tay trên CVAT (vi phạm bị **0 điểm**). **Không sửa tệp trong `goc/`** sau khi đã xuất bản gốc (chấm 30 điểm cá nhân). **Không sửa `nop_bai/p1/`** sau khi nhóm push commit `Phase 1`.

---

## Phút 0–20 · CP1: Mở CVAT 2.81.0, clone đúng nhánh và tạo task `P1`

### 1. Clone repo và chuyển sang nhánh của bạn

```powershell
git clone https://github.com/NEITP/K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID.git
cd K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID
git checkout feat/stt3-phong-so-id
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
3. Nếu frame `0` hoặc `12` không nằm trong khúc `7–11`, bạn có thể xóa cho gọn (để nguyên cũng được vì `tools/ghep.py` tự lọc theo khúc).

---

## Phút 40–130 · CP3: Phase 1 — Gán cuboid (`7–11`), kiểm chéo & nộp mốc `Phase 1`

1. **Gán cuboid chế độ `Shape` (phút 40–110):**
   - Gán đầy đủ mọi vật hợp lệ trong khúc **`7–11`** (gồm cả frame gối ở hai đầu). Lưu thường xuyên bằng `Ctrl+S`.
2. **Xuất `annotations.json` & lưu bản gốc cá nhân (C2 — 20 điểm):**
   - Ở trang **Tasks**, chọn menu của task `P1` → **Backup Task** → tải `.zip` ở trang **Requests**.
   - **Giải nén ở thư mục NGOÀI repo** (tránh lẫn `data/pointcloud/` vào Git), lấy tệp `annotations.json`.
   - Chép vào **2 vị trí giống hệt nhau**:
     - `nop_bai/p1/3.json` (bản sẽ sửa theo kiểm chéo)
     - **`nop_bai/p1/goc/3.json`** (**KHÔNG BAO GIỜ SỬA LẠI TỆP NÀY**)
3. **Kiểm chéo vòng tròn & xử lý `khac_biet_p1.csv` (phút 110–130):**
   - Bạn kiểm khúc **`11–16 (STT 4 · Quý)`**, gửi danh sách lỗi (Phase, Frame, Vật, Vấn đề, Trạng thái sửa) cho **STT 4 (Quý)** ghi tập trung vào `KIEM_CHEO.md`.
   - Chủ khúc tự sửa lỗi trong CVAT, xuất lại `annotations.json` và **chỉ ghi đè `nop_bai/p1/3.json`** (giữ nguyên `nop_bai/p1/goc/3.json`).
   - Phối hợp với hàng xóm ở frame gối để xử lý hết dòng liên quan trong `khac_biet_p1.csv` (lớp giống nhau, kích thước lệch ≤ 15%, hướng lệch ≤ 15°).
4. **Push Phase 1 trước phút 125** để STT 1 (Tiến) kịp ghép `nop_bai/p1/nhom.json`, chạy `kiem_tra.py --phase 1 --so-nguoi 5`, push commit `Phase 1` và nộp form trước phút 130:
   ```powershell
   git status --short
   git add nop_bai/p1/3.json nop_bai/p1/goc/3.json
   git commit -m "feat(stt3): submit Phase 1 cuboids (frames 7–11)"
   git push origin feat/stt3-phong-so-id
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
   - Trong khúc **`7–11`**, với mỗi vật xuất hiện `≥ 2` frame: bấm **`M`** (Merge — **không dùng `G` Group!**), chọn khối của vật ở **mọi frame** nó xuất hiện (`F`/`D` chuyển frame), bấm **`M`** lần nữa để chốt thành `CUBOID TRACK` (gộp nhầm thì tách bằng `Alt+M`).
   - Vật chỉ xuất hiện ở **1 frame** trong khúc (ví dụ ngay tại frame gối): giữ nguyên `CUBOID SHAPE`, vẫn mở `DETAILS` điền đúng `gid` chung của nhóm để `tools/ghep.py` tự nối Track!
   - Vật bị che khuất hẳn rồi hiện lại: giữ chung 1 Track, bật **Occluded (`Q`)** tại frame nội suy 0 điểm; ra khỏi vùng gán thì bật **Outside (`O`)**.
3. **Quy trình cấp `gid` của riêng STT 3:**
   Nhận `gid` của các vật có mặt ở **frame gối `7`** từ **STT 2 (Vinh)** và giữ nguyên đúng các `gid` đó cho khúc `7–11`. Cấp số `gid` mới nối tiếp cho vật mới xuất hiện ở frame `8–11`, cập nhật ngay vào `SO_ID.csv` và bàn giao danh sách vật ở **frame gối `11`** cho **STT 4 (Quý)**.
4. **Kiểm tra màu & xuất Phase 2 (C4 — 10 điểm cá nhân):**
   - Bật **Color by → Instance**, tua toàn bộ khúc `7–11` kiểm tra mỗi vật giữ đúng 1 màu ổn định, không đổi lớp/méo kích thước.
   - `Ctrl+S` → **Backup Task** → giải nén **ngoài repo** → chép `annotations.json` vào **2 chỗ**:
     - `nop_bai/p2/3.json`
     - **`nop_bai/p2/goc/3.json`** (**KHÔNG BAO GIỜ SỬA LẠI TỆP NÀY**)
   - Nếu `khac_biet_p2.csv` báo lỗi ở frame gối của bạn (`thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp`), sửa trên CVAT và **chỉ ghi đè `nop_bai/p2/3.json`**.
   - Commit & push lên `feat/stt3-phong-so-id`:
     ```powershell
     git add nop_bai/p2/3.json nop_bai/p2/goc/3.json
     git commit -m "feat(stt3): submit Phase 2 tracks and gid (frames 7–11)"
     git push origin feat/stt3-phong-so-id
     ```

---

## Vai trò chuyên trách của STT 3 (Giữ sổ ID (`SO_ID.csv` — quản lý duy nhất dãy `gid` toàn nhóm))

1. **Sở hữu duy nhất `SO_ID.csv` (không ai khác sửa tệp này để tránh 100% conflict):**
   - Giữ nguyên đúng 6 cột tiêu đề theo `tools/kiem_tra.py`:
     `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`
   - Ví dụ 1 dòng chuẩn:
     `1,Car,sedan trang ben trai gan xe ghi hinh,0,24,1`
   - Quy tắc vàng cho `gid`: chỉ dùng **số nguyên dương liên tiếp** (`1`, `2`, `3`…), **không số 0 ở đầu** (`01` là sai!), **không khoảng trắng hay chữ cái**, không cấp 1 `gid` cho 2 vật khác nhau hoặc 2 lớp khác nhau!
2. **Điều phối chuỗi bàn giao `gid` ở Phase 2 (phút 140–200):**
   - Mở bảng theo dõi nhanh để STT 1 → 2 → 3 → 4 → 5 báo cáo `gid` mới ngay khi cấp, tránh hai người cấp trùng cùng một số `gid`.
   - Khi STT 1 (Tiến) chạy `tools/ghep.py ... --track` ra `nop_bai/p2/nhom.json`, rà lại lần cuối để **100% `gid` thực tế trong `nhom.json` đều có dòng tương ứng (đúng lớp, đúng `frame_dau`, `frame_cuoi`) trong `SO_ID.csv`**.
3. **Commit & push `SO_ID.csv` trước phút 220:**
   ```powershell
   git add SO_ID.csv
   git commit -m "feat(stt3): finalize SO_ID.csv matching all Phase 2 tracks"
   git push origin feat/stt3-phong-so-id
   ```

---

## Phút 225–240 · CP5: Hoàn thiện báo cáo cá nhân & nộp LMS

1. Mở `report/team/2A202603198_TranPhamHoangPhong.md`, điền đầy đủ **5 mục** và **xóa sạch mọi dấu `...`** (vì `tools/kiem_tra.py` sẽ báo lỗi nếu còn dòng `...` hoặc placeholder!). Cập nhật luôn email thật (hoặc GitHub noreply) nếu cần.
2. Push bản báo cáo cá nhân lên `feat/stt3-phong-so-id`:
   ```powershell
   git add report/team/2A202603198_TranPhamHoangPhong.md
   git commit -m "docs(stt3): complete individual report for Day 26"
   git push origin feat/stt3-phong-so-id
   ```
3. Sau khi STT 1 (Tiến) merge đủ 5 nhánh, chạy `python tools/kiem_tra.py --phase 2 --so-nguoi 5` đạt `0 lỗi` và push `main`:
   - Mở `https://github.com/NEITP/K5-L2L3-Lab-Day26-Nhom-ABCDE-Sequence-Tracking-ID` trong **cửa sổ ẩn danh** kiểm tra repo đang `public` và đủ tệp.
   - **Tự nộp link repo public này lên LMS bằng tài khoản cá nhân** trước hạn (ca sáng: `23:59` cùng ngày; ca chiều/tối: `11:59` ngày hôm sau).
