# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Vicieo (`K5-L2-DAY26-Vicieo-SequenceTrackingID`)
- Số thành viên: 5 thành viên
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Thay vì vẽ thủ công từng khối trên giao diện CVAT, nhóm đã giải nén gói dữ liệu `cvat/d26_nhom_backup.zip` ra thư mục ngoài repo và chạy **tự động phát hiện 3D bằng mô hình PointPillars (trọng số KITTI pretrained)** trực tiếp trên toàn bộ 25 frame LiDAR (`000000.pcd`–`000024.pcd`):

1. **Chuẩn hóa hệ tọa độ cố định & suy luận PointPillars:** Do chuỗi `.pcd` đã được chuyển sang hệ tọa độ cố định (đặc biệt từ frame 15–24 cao độ `z` tăng dần lên `+0,54 m`), nhóm dùng ICP tuần tự để khôi phục quỹ đạo cảm biến LiDAR từng frame, đưa từng frame về hệ quy chiếu ego (mặt đường `z = -1,73 m`, trục tiến `+X`), chạy PointPillars với 4 góc xoay (360°) × 2 mức cường độ chuẩn hóa (`0.0` và `0.05`, vì dữ liệu `.pcd` gán `intensity = 1.0` đồng nhất), rồi biến đổi ngược các hộp 3D về hệ tọa độ gốc của từng tệp `.pcd`.
2. **Hiệu chỉnh & hậu xử lý chuẩn GUIDELINE:** Kết quả PointPillars thô (34–54 box/frame) được lọc theo 3 điều kiện bắt buộc: (i) nằm trong góc nhìn camera `rgb.jpg` (`1224 × 370`), (ii) khoảng cách tới xe ghi hình `<= 40 m`, (iii) số điểm LiDAR trong cuboid `>= 10` điểm (trừ các frame bị che khuất tạm thời ở Phase 2). Các ca đặc biệt như chuyển `Van` (`gid=15`), bổ sung `Truck` (`gid=4` từ cụm điểm đuôi xe > 460 điểm vì KITTI PointPillars chỉ có 3 lớp `Car/Pedestrian/Cyclist`), tách đôi người đi bộ vỉa hè trái (`gid=12, 13`), và loại bỏ FP cột đèn/tán cây/bãi xe đạp dựng được thống nhất trong `QUYET_DINH.md`.
3. **Chia khúc & ghép tự động:** Phân chia theo bảng 5 người (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`), lưu bản gốc `goc/` trước khi sửa theo kiểm chéo, và chạy `tools/ghep.py` cho cả Phase 1 (280 cuboid `Shape`) và Phase 2 (18 `Track`, `gid=1..18`).

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng trong báo cáo bất đồng khi ghép từ bản gốc (`goc/`) và sau khi xử lý dứt điểm bằng `tools/ghep.py`:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 2 | 0 | Khác lớp tại frame gối (`Truck / Van` ở frame 3 và `Van / Car` ở frame 7 do nhãn thô PointPillars) |
| Phase 2 (`khac_biet_p2.csv`) | 4 | 0 | Thiếu `gid` cho khối 1-frame (`gid=18` ở frame 11) và tráo `gid` giữa hai người đi bộ cạnh nhau (`17 / 18` ở frame 16) |

## 4. Ba ca khó nhất

1. **Frame 0–24, xe buýt/shuttle trắng-đỏ phía trước (`gid=4`, `Truck`):** Bộ 5 lớp của bài (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`) không có lớp `Bus`, đồng thời mô hình PointPillars (KITTI) không phát hiện được lớp xe cỡ lớn này và ở phần lớn frame LiDAR chỉ quét được mặt sau của xe (463–593 điểm). Hai thành viên 1 và 2 ban đầu gắn khác lớp (`Truck` vs `Van`) tại frame 3. Nhóm đối chiếu kích thước mặt sau (rộng 2,48 m, cao 2,68 m) và chiều dài ước lượng ~6,10 m vượt chuẩn `Van` nên chốt gán `Truck`, đánh dấu `uncertain=có`, bám sát mép sau thực tế để đặt tâm hộp.
2. **Frame 11–17 xe hatchback tối màu (`gid=14`) và Frame 17–20 xe SLK (`gid=3`) bị che khuất tạm thời:** Khi xe VW Van (`gid=15`) và người đi xe đạp (`gid=5`) đi ngược chiều ngang qua ở làn đối diện, tia LiDAR tới các xe đỗ sát lề trái bị chắn hoàn toàn (số điểm tụt xuống `0–2` điểm/frame) trước khi hiện lại rõ ở các frame sau (`33–477` điểm). Nhóm thống nhất không cấp `gid` mới khi tái xuất hiện mà giữ nguyên một Track (`gid=14` và `gid=3`) xuyên suốt, Phase 1 chỉ giữ các frame đủ `>= 10` điểm còn Phase 2 giữ liên tục một Track với đánh dấu `occluded` tại đoạn bị che.
3. **Frame 1–22 xe VW Transporter xanh dương (`gid=15`, `Van`) & đôi người đi bộ vỉa hè trái (`gid=12, 13`):** PointPillars phân loại xe VW Transporter thành `Car` (lệch lớp giữa người 2 và người 3 ở frame 7) và gộp đôi người đi bộ sát tường vỉa hè trái thành box nhiễu `Car`. Nhóm kiểm tra trên ảnh `rgb.jpg` kết hợp cụm điểm LiDAR: chuẩn hóa `gid=15` thành `Van` (kích thước `4,65 × 1,86 × 1,94 m`) và tách cụm điểm vỉa hè trái (`56–192` điểm) thành 2 `Pedestrian` riêng biệt (`gid=12` và `gid=13`) xuyên suốt từ frame 0 đến frame 18.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 5 tệp báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md`. Tổng kết quả ghép cuối cùng: **280 cuboid** (Phase 1) và **18 Track** (`gid=1..18`, Phase 2), đạt **0 lỗi** trên `tools/kiem_tra.py --phase 2 --so-nguoi 5`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. Bổ sung quy ước ánh xạ lớp rõ ràng trong `GUIDELINE.md` cho phương tiện đặc thù không có tên lớp trực tiếp (ví dụ minibus/shuttle bus cỡ vừa -> `Truck` hay `Van` dựa theo ngưỡng dài × rộng × cao).
2. Quy định chuẩn tiền xử lý khi dùng pre-label 3D (như PointPillars) trên dữ liệu đã chuyển hệ tọa độ cố định: cần chuẩn hóa độ cao mặt đường và cường độ `intensity`, đồng thời lọc hình chiếu camera ngay từ bước suy luận để tránh mất thời gian rà các box ngoài góc nhìn hoặc trên cột/tán cây.
3. Với `CUBOID SHAPE` chỉ xuất hiện đúng 1 frame ở biên khúc (ví dụ `gid=18` ở frame 11 trong khúc `7–11`), nhắc rõ trong checklist kiểm chéo phải mở `DETAILS` kiểm tra `gid` trước khi chạy `tools/ghep.py --track`.
