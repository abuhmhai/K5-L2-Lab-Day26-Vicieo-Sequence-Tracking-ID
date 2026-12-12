# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 1 → 2 (Hải → Ngân) | 3 | `Truck` (`x=28.1, y=0.4`) | Khác lớp tại frame gối: bản gốc `2.json` gắn `Van`, bản `1.json` gắn `Truck` (`khac_biet_p1_init.csv`). | Đã sửa `2.json` thành `Truck` theo `QUYET_DINH.md` #1 |
| Phase 1 | 2 → 3 (Ngân → Hạnh) | 7 | `Van` (`x=34.5, y=3.6`) | Khác lớp tại frame gối: bản gốc `3.json` giữ nhãn thô `Car` từ PointPillars thay vì `Van`. | Đã sửa `3.json` thành `Van` theo `QUYET_DINH.md` #2 |
| Phase 1 | 3 → 4 (Hạnh → Tuấn) | 11–16 | `Pedestrian` (`gid=12, 13`), `Car` (`gid=14`) | Kiểm tra đôi người đi bộ vỉa hè trái tách đúng 2 khối và kiểm tra ngưỡng ≥ 10 điểm của `Car` (`gid=14`) bị che ở f11–f16. | Đã xác nhận chuẩn, không lệch kích thước/hướng |
| Phase 1 | 4 → 5 (Tuấn → Trang) | 16–24 | `Car` (`gid=3`), `Pedestrian` (`gid=16, 17, 18`) | Kiểm tra hướng đầu xe SLK (`yaw=pi`), khoảng nội suy f17–f20 khi bị Van che, và loại bỏ FP xe đạp dựng ở f24. | Đã hoàn tất, `khac_biet_p1.csv` = 0 dòng |
| Phase 1 | 5 → 1 (Trang → Hải) | 0–3 | 15 vật xuất hiện đầu chuỗi | Rà lại chiều mũi khối của `Car 1` (quay đi `yaw=0`) và `Car 2` (quay lại `yaw=pi`) theo ảnh camera, loại bỏ FP cột đèn & tán cây từ PointPillars. | Đã hoàn tất trước mốc Phase 1 |
| Phase 2 | 3 → 4 & 4 → 3 | 11 | `Pedestrian` 1-frame (`x=32.7, y=-4.7`, `gid=18`) | Bản gốc `3.json` thiếu `gid` cho khối `CUBOID SHAPE` chỉ xuất hiện 1 frame tại frame 11 (`khác gid: ? / 18`, `thiếu gid`). | Đã bổ sung `gid=18` vào `DETAILS` trong `nop_bai/p2/3.json` |
| Phase 2 | 4 → 5 (Tuấn → Trang) | 16 | `Pedestrian` (`gid=17`, `gid=18`) | Bản gốc `5.json` bị tráo `gid=17` và `gid=18` cho hai người đi bộ cạnh nhau trên vỉa hè phải (`khác gid: 17 / 18` và `18 / 17`). | Đã đổi lại đúng `gid=17` (quần sọc caro) và `gid=18` (áo sơ mi kẻ) trong `nop_bai/p2/5.json` |
| Phase 2 | 5 → 1 & cả nhóm | 0–24 | Toàn bộ 18 Track (`gid=1..18`) | Đối chiếu `nhom_p2.json` với `SO_ID.csv` và ảnh chiếu ngược RGB tại các frame nối 3, 7, 11, 16; xác nhận không đổi ID qua frame gối. | Đã hoàn tất, `khac_biet_p2.csv` = 0 dòng |
