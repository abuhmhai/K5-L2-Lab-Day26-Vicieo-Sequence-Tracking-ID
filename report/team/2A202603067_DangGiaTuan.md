# Báo cáo cá nhân — DangGiaTuan-2A202603067

## 1. Thông tin thành viên

- Họ tên: Đặng Gia Tuấn
- MSSV: 2A202603067
- Email: danggiaTuan@vinuni.ai20k (nhóm Vicieo)
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Phụ trách gán nhãn Phase 1 và nối Track Phase 2 cho khúc frame 11–16 (`4.json`).
- Đảm nhiệm vai trò QC, lập biên bản kiểm chéo vòng tròn `1→2→3→4→5→1` vào `KIEM_CHEO.md` và theo dõi tiến độ sửa lỗi sau mỗi lần chạy `tools/ghep.py`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Kiểm tra cụ thể frame 12 (nằm ngay trong khúc 11–16 phụ trách), xác nhận vị trí người đi xe đạp (`gid=5`) ngay trước khi rời mép trái ở frame 14 và đôi người đi bộ vỉa hè trái (`gid=12, 13`).
- **Phase 1 (cuboid):** Hoàn thiện khúc 11–16; kiểm soát chất lượng khối của `Cyclist` (`gid=5` rời ở frame 13), người đi bộ `gid=6` (rời frame 12), `gid=11` (rời frame 14), và tạm ẩn khối `Car 4` (`gid=14`) trong đoạn bị che hoàn toàn ở f11–f16.
- **Kiểm chéo & sửa lỗi:** Ghi nhận toàn bộ 8 đầu mục kiểm chéo ở Phase 1 và Phase 2 vào `KIEM_CHEO.md`, xác minh việc bổ sung `gid=18` ở frame 11 (STT 3) và đổi lại đúng `gid=17/18` ở frame 16 (STT 5).
- **Phase 2 (tracking & `gid`):** Giữ liên tục các Track qua khúc 11–16 (`gid=2, 3, 4, 5, 11, 12, 13, 15, 16, 17, 18`), xuất `nop_bai/p2/goc/4.json` và `nop_bai/p2/4.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác (nếu có): `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Khúc 11–16 có nhiều sự kiện giao cắt động (xe đạp, xe Van ngược chiều, xe buýt phía trước, người đi bộ rời khung hình và xe đỗ bị che khuất), đòi hỏi kiểm tra chặt điều kiện `>= 10` điểm LiDAR ở từng frame.
- Chạy `tools/ghep.py` ngay sau khi có các tệp đầu tiên giúp phát hiện tức thì lỗi thiếu/tráo ID tại các frame nối.

