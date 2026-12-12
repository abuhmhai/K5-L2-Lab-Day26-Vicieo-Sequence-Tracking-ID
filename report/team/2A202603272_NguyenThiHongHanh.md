# Báo cáo cá nhân — NguyenThiHongHanh-2A202603272

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thị Hồng Hạnh
- MSSV: 2A202603272
- Email: nguyenthihonghanh@vinuni.ai20k (nhóm Vicieo)
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Phụ trách gán nhãn Phase 1 và nối Track Phase 2 cho khúc frame 7–11 (`3.json`).
- Quản lý sổ ID chung `SO_ID.csv`, đối chiếu đầy đủ `gid`, lớp, mô tả, frame đầu/cuối và người cấp với tệp ghép `nop_bai/p2/nhom.json`.
- Thực hiện kiểm chéo với khúc frame 11–16 (STT 4).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia hiệu chỉnh độc lập frame 0 và 12, thống nhất cách mô tả ngắn gọn và phân biệt rõ hai nhóm người đi bộ trên vỉa hè phải (nhóm đi cùng chiều rời khung hình và nhóm đi ngược chiều tiến vào).
- **Phase 1 (cuboid):** Gán và kiểm tra cuboid cho khúc frame 7–11, xử lý điểm chuyển tiếp của `Car 4` (`gid=14`) khi bắt đầu bị `Van` che khuất từ frame 11 (giảm xuống dưới 10 điểm LiDAR).
- **Kiểm chéo & sửa lỗi:** Cập nhật lại nhãn `Van` cho `gid=15` tại frame 7 (sửa từ nhãn thô `Car` của PointPillars trong `goc/3.json`), và bổ sung `gid=18` cho khối `CUBOID SHAPE` chỉ xuất hiện 1 frame tại frame 11 trong `nop_bai/p2/3.json`.
- **Phase 2 (tracking & `gid`):** Nhận `gid` qua frame gối 7, cấp mới `gid=18` tại frame 11 (người đi bộ áo sơ mi kẻ caro), tổng hợp và kiểm khớp toàn bộ 18 dòng trong `SO_ID.csv` với `nop_bai/p2/nhom.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác (nếu có): `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Đối tượng chỉ xuất hiện đúng 1 frame ở biên khúc (như `gid=18` tại frame 11) không tạo Track được trên CVAT nên rất dễ quên điền `gid` ở dạng `CUBOID SHAPE`; cần kiểm tra riêng nhóm Shape còn sót trong Phase 2.
- Đối chiếu tự động `SO_ID.csv` với JSON ghép giúp đảm bảo khung thời gian xuất hiện `frame_dau`/`frame_cuoi` khớp chính xác 100%.

