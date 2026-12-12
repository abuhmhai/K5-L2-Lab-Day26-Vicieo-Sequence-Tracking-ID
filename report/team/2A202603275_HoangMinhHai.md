# Báo cáo cá nhân — HoangMinhHai-2A202603275

## 1. Thông tin thành viên

- Họ tên: Hoàng Minh Hải
- MSSV: 2A202603275
- Email: 26ai.haihm@vinuni.edu.vn (nhóm Vicieo)
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Thiết lập repo nhóm `K5-L2-DAY26-Vicieo-SequenceTrackingID`, chia khúc 5 người và cập nhật `TEAM.md`.
- Xây dựng pipeline tiền xử lý ICP chuẩn hóa hệ tọa độ cố định, chạy PointPillars 3D detection trên toàn bộ 25 frame LiDAR và chuyển đổi kết quả sang định dạng CVAT JSON.
- Phụ trách gán nhãn và cấp `gid` đầu tiên (`gid=1..15`) cho khúc frame 0–3, chạy `tools/ghep.py` ở Phase 1 và Phase 2, kiểm tra `tools/kiem_tra.py`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Thử nghiệm PointPillars trực tiếp trên frame 0 với nhiều mức `intensity` (`0.0`, `0.05`) và khôi phục hệ tọa độ ego bằng ICP qua 25 frame (mục #8 trong `QUYET_DINH.md`), thống nhất 14 vật xuất hiện ở frame 0 và các vật ở frame 12.
- **Phase 1 (cuboid):** Hoàn thiện khúc 0–3 gồm 59 cuboid ở bản gốc `nop_bai/p1/goc/1.json` và bản cuối `nop_bai/p1/1.json`, đối chiếu ảnh RGB để chốt hướng đầu/đuôi cho `Car 1` (`yaw=0`) và `Car 2` (`yaw=pi`), loại bỏ nhiễu tán cây và cột đèn.
- **Kiểm chéo & sửa lỗi:** Chạy `tools/ghep.py` phát hiện 2 dòng bất đồng Phase 1 và 4 dòng Phase 2 ban đầu; phối hợp cùng thành viên 2 chuẩn hóa nhãn `Truck` (`gid=4`) tại frame 3 và xác nhận 0 lỗi ở bản ghép cuối.
- **Phase 2 (tracking & `gid`):** Cấp chuỗi `gid=1..15` cho các đối tượng xuất hiện ở frame 0–3 (bao gồm `Car 1..4`, `Truck`, `Cyclist`, `Van`, 6 người đi bộ vỉa hè phải và đôi người đi bộ vỉa hè trái), xuất `nop_bai/p2/1.json` và bản ghép `nop_bai/p2/nhom.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

- Dữ liệu đã quy về hệ tọa độ cố định khiến các frame sau (đặc biệt f15–f24) thay đổi cao độ mặt đường rõ rệt; việc căn chỉnh lại về hệ quy chiếu ego trước khi đưa vào PointPillars là yếu tố quyết định giúp giữ độ nhạy phát hiện ổn định qua cả 25 frame.
- Khi dùng mô hình pretrained (KITTI PointPillars 3 lớp), luôn phải kết hợp hậu xử lý theo guideline (ánh xạ `Van`/`Truck`, chiếu camera lọc `<= 40 m` và `>= 10` điểm).

