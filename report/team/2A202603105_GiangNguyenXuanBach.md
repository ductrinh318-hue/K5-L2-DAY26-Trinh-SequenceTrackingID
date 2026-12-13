# Báo cáo cá nhân — GiangNguyenXuanBach-2A202603105

## 1. Thông tin thành viên

- Họ tên: Giang Nguyễn Xuân Bách
- MSSV: 2A202603105
- Email: gnxuanbach@gmail.com
- STT trong nhóm (khớp `<số>.json`): 2 (`2.json`)
- Khúc phụ trách (frame): 4–9 (gối frame 4 với Trinh, frame 9 với Đức)
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Giữ và cập nhật `QUYET_DINH.md` từ buổi hiệu chỉnh frame 0 và 12 đến hết bài; chốt ca khó khi nhóm bất đồng.
- Gán cuboid Phase 1 (chế độ Shape) cho khúc frame 4–9.
- Gộp Track và điền `gid` Phase 2 cho khúc frame 4–9 theo `SO_ID.csv` (nhận `gid` ở frame 4 từ Trinh và chuyển giao `gid` ở frame 9 cho Đức).
- Kiểm chéo khúc frame 9–15 của Nguyễn Mạnh Đức.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 (23 cuboid) và frame 12 (23 cuboid) trong task `P1` để đối chiếu tiêu chuẩn với cả nhóm. Ghi quyết định chốt vào `QUYET_DINH.md` (ví dụ ca xe bus lớn ở `000000.pcd`: guideline chỉ đề cập minibus nên thống nhất không gán).
- **Phase 1 (cuboid):** gán 83 cuboid trong khúc frame 4–9 (frame 4: 14, frame 5: 15, frame 6: 15, frame 7: 14, frame 8: 13, frame 9: 12), giữ chế độ Shape, chưa tạo Track. Đã xuất `annotations.json` vào `nop_bai/p1/2.json` và lưu bản gốc `nop_bai/p1/goc/2.json` (commit `35a359f`).
- **Kiểm chéo & sửa lỗi:** đối chiếu trực tiếp frame gối 4 với Trinh và frame gối 9 với Đức. Theo biên bản `KIEM_CHEO.md`, Trinh kiểm chéo khúc 4–9 ghi nhận các lớp `Car`, `Van`, `Cyclist` ổn định (không nhảy tâm, hướng hoặc kích thước vượt 15%), riêng `Pedestrian` có dao động kích thước giữa các frame liền kề (31 chỗ lệch >15%). Các file `nop_bai/p1/` đã khóa sau commit `Phase 1`.
- **Phase 2 (tracking & `gid`):** tạo task `P2` từ `nhom_p1.zip` và gộp toàn bộ 16 Track trong khúc frame 4–9 (không còn `CUBOID SHAPE` lẻ; 84 lượt vật trên 6 frame). 15 vật xuất hiện từ frame 4 khớp 100% `gid` 1–15 với `nop_bai/p2/1.json` và `SO_ID.csv` của Trinh (`0` lỗi lệch `gid` ở frame 4). Một `Pedestrian` mới xuất hiện ở frame 5–7 (`x≈21.0, y≈-9.2`) được gắn `gid = 16` (cần báo Đức bổ sung vào `SO_ID.csv`). Bản export từ CVAT bị trống thuộc tính `gid` (lỗi tương tự máy của Trinh) nên các giá trị `gid` được điền lại trực tiếp vào `nop_bai/p2/2.json` và `nop_bai/p2/goc/2.json` theo đúng `SO_ID.csv` của nhóm; việc đối chiếu số liệu và rà soát báo cáo có dùng công cụ AI hỗ trợ.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`
- Commit Phase 1 cá nhân: `35a359f`

## 5. Tự đánh giá và bài học rút ra

- **Điều làm được:** Hoàn thành đúng hạn phần gán cuboid Phase 1 cho khúc 4–9 (83 cuboid), cập nhật `QUYET_DINH.md` trong buổi hiệu chỉnh và giữ nguyên bản gốc `nop_bai/p1/goc/2.json`. Đã gộp Track trên CVAT cho Phase 2.
- **Điều cần cải thiện:** Ở Phase 1, kích thước các khối `Pedestrian` còn thay đổi thất thường giữa các frame liền kề dù không phải do vật đổi kích thước thật. Ở Phase 2 cần kiểm tra kỹ file `annotations.json` sau khi Backup Task để chắc chắn mọi Track và shape lẻ đều đã có `gid` và không bỏ sót vật chưa Merge.
- **Bài học:** Khi gán chuỗi nhiều frame, nên cố định kích thước chuẩn của từng `Pedestrian` theo frame rõ nhất thay vì co giãn theo từng cụm điểm rời rạc. Ở Phase 2, luôn bật **Color by → Instance** và mở bảng `DETAILS` kiểm tra thuộc tính `gid` trước khi Backup Task.
