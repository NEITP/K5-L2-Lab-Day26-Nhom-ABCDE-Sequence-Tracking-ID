# Day 26 — Gán cuboid và nối Track ở frame 0–3

## 1. Thông tin thành viên

| Họ tên | MSSV | STT | Vai trò |
| --- | --- | ---: | --- |
| Đinh Quốc Tiến | 2A202603028 | 1 | Trưởng nhóm ABCDE |

- Lớp K5-L2 · Nhánh `feat/stt1-tien-lead`
- Email GitHub (noreply) — `101045359+NEITP@users.noreply.github.com`

## 2. Phần việc phụ trách

Theo [phân công nhóm](../../TEAM.md), STT 1 phụ trách frame 0–3 và cấp dãy `gid` đầu tiên. Frame 3 là điểm nối với khúc 3–7 của Trần Đình Quang Vinh (STT 2). Trưởng nhóm cũng phụ trách kiểm chéo khúc của Vinh và ghép kết quả của năm thành viên.

## 3. Đóng góp cụ thể

### Phase 1 — 66 cuboid trên bốn frame

Tiến chỉnh sửa các cuboid trên CVAT và bổ sung một người đi bộ ở phía bên phải trong cả bốn frame. Sau chỉnh sửa, đoạn 0–3 có 66 khối, trong đó 44 khối thuộc lớp Pedestrian.

| Frame | Pedestrian | Car | Van | Truck | Cyclist | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 11 | 3 | 0 | 0 | 1 | **15** |
| 1 | 11 | 4 | 1 | 0 | 1 | **17** |
| 2 | 11 | 4 | 1 | 0 | 1 | **17** |
| 3 | 11 | 4 | 1 | 0 | 1 | **17** |
| **Tổng** | 44 | 15 | 3 | 0 | 4 | **66** |

### Phase 2 — 17 Track

Bản Phase 2 giữ nguyên tọa độ và kích thước của 66 cuboid sau chỉnh sửa ở Phase 1. Mỗi đối tượng có một Track và một `gid` xuyên suốt các frame mà đối tượng xuất hiện. Trong 17 đối tượng, 15 xuất hiện từ frame 0. Xe van xanh (`gid 15`) và ô tô đỗ xa bên trái (`gid 16`) xuất hiện từ frame 1. Người đi bộ được bổ sung ở Phase 1 mang `gid 17`.

### Bàn giao tại frame 3

Cả 17 đối tượng đều có mặt ở frame 3. Bảng dưới ghi tọa độ tâm trong hệ trục của point cloud, làm tròn đến 0,01 m. STT 2 có thể dùng các mốc này để đối chiếu từng vật trước khi cấp ID mới.

| gid | Lớp | Dấu hiệu nhận biết | Frame đầu | x (m) | y (m) |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | Pedestrian | Áo trắng, bên phải gần lòng đường | 0 | 13.04 | -5.03 |
| 2 | Pedestrian | Áo tối, cạnh người áo trắng | 0 | 12.80 | -6.00 |
| 3 | Pedestrian | Áo tối, giữa nhóm năm người | 0 | 12.91 | -6.82 |
| 4 | Pedestrian | Áo xám, cạnh người ngoài cùng | 0 | 12.88 | -7.47 |
| 5 | Pedestrian | Ngoài cùng bên phải, sát mép ảnh | 0 | 12.39 | -8.20 |
| 6 | Pedestrian | Bên trái, người cao phía tòa nhà | 0 | 21.72 | 8.56 |
| 7 | Pedestrian | Bên trái, người cạnh xe đỗ | 0 | 21.72 | 7.97 |
| 8 | Pedestrian | Nhóm ba người phía xa bên phải, gần đường | 0 | 34.97 | -3.78 |
| 9 | Pedestrian | Nhóm ba người phía xa bên phải, ở giữa | 0 | 35.22 | -4.72 |
| 10 | Pedestrian | Nhóm ba người phía xa bên phải, ngoài cùng | 0 | 35.17 | -5.23 |
| 11 | Car | Xe đỗ gần nhất bên trái, thấy đuôi | 0 | 15.91 | 6.18 |
| 12 | Car | Xe thứ hai bên trái, đầu hướng về camera | 0 | 23.74 | 6.15 |
| 13 | Car | Xe thấp phía sau xe thứ hai bên trái | 0 | 31.89 | 6.45 |
| 14 | Cyclist | Người đạp xe trên đường, đi ngược chiều | 0 | 26.76 | 4.20 |
| 15 | Van | Xe van xanh đi ngược chiều | 1 | 38.50 | 3.54 |
| 16 | Car | Xe đỗ xa bên trái, bị che một phần | 1 | 40.07 | 5.92 |
| 17 | Pedestrian | Người bên phải, sau nhóm năm người | 0 | 20.37 | -9.23 |

Trong bản cá nhân, `Outside` ở frame 4 kết thúc phần hiển thị của STT 1. Khi ghép, các vật còn xuất hiện ở frame 4 sẽ tiếp tục theo dữ liệu của STT 2 với cùng `gid`.

### Hiệu chỉnh, kiểm chéo và ghép chuỗi nhóm

Sau khi cả 5 thành viên đẩy dữ liệu các đoạn `0–3`, `3–7`, `7–11`, `11–16`, `16–24`, nhóm đã hoàn tất đối chiếu trên cả 4 frame gối (`3, 7, 11, 16`), ghi nhận `14` quyết định vào [QUYET_DINH.md](../../QUYET_DINH.md), biên bản kiểm chéo vào [KIEM_CHEO.md](../../KIEM_CHEO.md) và `19` đối tượng vào [SO_ID.csv](../../SO_ID.csv):

- **Tại frame nối 3 (STT 1 ↔ STT 2):** `3` lỗi P1 gốc và `20` lỗi P2 gốc đã được xử lý về `0` lỗi ở cả hai phase (`17/17` cặp khớp `gid 1–17`, lệch kích thước tối đa giảm `18,04% → 1,11%`, chênh yaw `≤ 8,29°`).
- **Ghép toàn chuỗi 5 người (`tools/ghep.py`):**
  - **Phase 1 (`nop_bai/p1/nhom.json`, commit `Phase 1` `7ebc247`):** giảm từ `39` dòng bất đồng trên bộ `goc/` xuống **`0` dòng bất đồng**, tổng **`297` cuboid** trên `25` frame.
  - **Phase 2 (`nop_bai/p2/nhom.json`):** ghép `--track` thu được **`19` Track** (`317` keyframe, khớp `19/19` dòng trong `SO_ID.csv`), **`0` dòng bất đồng**.
- **Tự kiểm tra:** Cả `python tools/kiem_tra.py --phase 1 --so-nguoi 5` và `python tools/kiem_tra.py --phase 2 --so-nguoi 5` đều đạt **`0 lỗi, 0 cảnh báo`**.

## 4. Bằng chứng

| Phase | Bản xuất trước kiểm chéo | Bản làm việc | Bản ghép nhóm |
| --- | --- | --- | --- |
| 1 | [66 cuboid gốc](../../nop_bai/p1/goc/1.json) | [Cuboid](../../nop_bai/p1/1.json) | [297 cuboid ghép](../../nop_bai/p1/nhom.json) |
| 2 | [17 Track gốc](../../nop_bai/p2/goc/1.json) | [Track](../../nop_bai/p2/1.json) | [19 Track ghép](../../nop_bai/p2/nhom.json) |

## 5. Tự đánh giá và bài học rút ra

Phần cá nhân giữ chặt liên kết giữa `66` khối và `17` đối tượng trong đoạn `0–3`, làm mốc cấp `gid 1–17` cho toàn chuỗi 25 frame và đạt `0` dòng bất đồng khi ghép đủ 5 đoạn bằng `tools/ghep.py` ở cả Phase 1 và Phase 2.

Hai người đi bộ bên trái (`gid 6` và `gid 7`) có cùng tọa độ `x` sau khi làm tròn ở frame 3 nhưng cách nhau khoảng `0,59 m` theo trục `y`; nếu chỉ dựa vào khoảng cách phía trước sẽ rất dễ đổi ID. Ngoài ra, việc rà soát nhánh trước khi merge giúp loại bỏ hoàn toàn tệp rác giải nén CVAT (`temp_cvat/`, `nhom_p1.zip`) và bảo vệ nguyên vẹn `nop_bai/p1/` sau commit `Phase 1`.
