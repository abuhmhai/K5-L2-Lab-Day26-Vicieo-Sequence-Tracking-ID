# Báo cáo cá nhân — TaNgocHuyenTrang-2A202603251

## 1. Thông tin thành viên

- Họ tên: Tạ Ngọc Huyền Trang
- MSSV: 2A202603251
- Email: tangochuyentrang@vinuni.ai20k (nhóm Vicieo)
- STT trong nhóm (khớp `<số>.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng/kích thước, viết báo cáo nhóm

## 2. Phần việc phụ trách

- Phụ trách gán nhãn Phase 1 và nối Track Phase 2 cho khúc frame 16–24 (`5.json`).
- Kiểm tra độ lệch hướng, kích thước giữa các khúc tại frame gối `3, 7, 11, 16` và đối chiếu ảnh chiếu ngược RGB.
- Tổng hợp báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia hiệu chỉnh chuẩn kích thước tham chiếu cho từng lớp và quy tắc đặt đáy hộp chạm mặt đường địa phương (do đoạn frame 16–24 cao độ đường dốc lên `+0,54 m`).
- **Phase 1 (cuboid):** Hoàn thiện khúc 16–24 gồm thời điểm tái xuất hiện của `Car 4` (`gid=14` từ frame 18), `Car 3` (`gid=3` từ frame 21 sau khi hết bị xe `Van` che), `Van` rời khung hình sau frame 22, và 3 người đi bộ vỉa hè phải (`gid=16, 17, 18`); lọc bỏ FP bãi xe đạp dựng tại frame 24.
- **Kiểm chéo & sửa lỗi:** Rà lại và sửa lỗi tráo cặp `gid=17` và `gid=18` tại frame gối 16 trong `nop_bai/p2/5.json` so với bản gốc `goc/5.json`; kiểm tra hướng và kích thước đồng nhất trên cả 25 frame.
- **Phase 2 (tracking & `gid`):** Duy trì đúng ID cho `gid=3` và `gid=14` sau khi hết bị che khuất, nối liên tục `gid=4, 15, 16, 17, 18`, tổng hợp đầy đủ số liệu và 3 ca khó vào `report/team/group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác (nếu có): `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- Ở đoạn cuối chuỗi (frame 16–24), thay đổi độ cao `z` và việc nhiều xe lớn đi qua làm che khuất các xe đỗ rất dễ gây tách nhầm Track mới nếu không kiểm tra vị trí tĩnh trong hệ tọa độ thế giới `world_0`.
- Việc chiếu ngược hộp 3D lên ảnh camera `rgb.jpg` là cách kiểm tra trực quan hiệu quả nhất để phát hiện sai lệch hướng, kích thước và các FP ngoài đường (như bãi xe đạp dựng).

