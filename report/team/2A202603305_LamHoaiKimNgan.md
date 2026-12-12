# Báo cáo cá nhân — LamHoaiKimNgan-2A202603305

## 1. Thông tin thành viên

- Họ tên: Lâm Hoài Kim Ngân
- MSSV: 2A202603305
- Email: lamhoaikimngan@vinuni.ai20k (nhóm Vicieo)
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 3–7
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`)

## 2. Phần việc phụ trách

- Phụ trách gán nhãn Phase 1 và nối Track Phase 2 cho khúc frame 3–7 (`2.json`).
- Ghi nhận đầy đủ các quy ước đồng thuận và các ca khó vào `QUYET_DINH.md`.
- Thực hiện kiểm chéo với khúc frame 7–11 (STT 3) ở cả hai phase.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu kết quả PointPillars và ảnh `rgb.jpg` tại frame 0 và 12; chốt 7 quy tắc xử lý tình huống khó trong `QUYET_DINH.md` (ánh xạ `Truck`/`Van`, tách đôi người đi bộ vỉa hè trái, bỏ qua xe đạp dựng không người, giữ ID khi bị che khuất).
- **Phase 1 (cuboid):** Hoàn thiện cuboid cho khúc frame 3–7, theo dõi 4 người đi bộ đi xa dần rời mép phải (`gid=7, 8, 9, 10`) và xe `Van` (`gid=15`) đi ngược chiều; xuất `nop_bai/p1/goc/2.json` và cập nhật `nop_bai/p1/2.json`.
- **Kiểm chéo & sửa lỗi:** Khắc phục lỗi khác lớp ở frame gối 3 (từ `Van` sang `Truck` cho `gid=4`) theo `khac_biet_p1_init.csv`, đồng thời rà lỗi `Van / Car` ở frame gối 7 với thành viên 3.
- **Phase 2 (tracking & `gid`):** Nhận `gid=1..15` từ frame gối 3, cấp mới `gid=16` (frame 5) và `gid=17` (frame 7) cho hai người đi bộ đi ngược chiều trên vỉa hè phải khi đủ `>= 10` điểm LiDAR; giữ nguyên `CUBOID SHAPE` 1-frame có `gid=10` tại frame 3.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

- Các đối tượng rời mép phải khung hình (như `gid=8, 9, 10`) và các đối tượng mới xuất hiện từ xa (`gid=16, 17`) rất dễ bị lệch ranh giới hoặc sai lớp nếu chỉ nhìn point cloud mà không đối chiếu trực tiếp ảnh RGB.
- Việc ghi sớm các quy ước ánh xạ lớp và ngoại lệ vào `QUYET_DINH.md` giúp giảm triệt để bất đồng ở các frame gối về sau.

