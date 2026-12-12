# Báo cáo cá nhân — Ngọ Đức Trinh-2A202603088

> NHÁP do Claude soạn từ các việc đã làm trong buổi lab. Trinh đọc, sửa cho đúng thực tế và tự viết lại mục 5 bằng lời của mình trước khi nộp.

## 1. Thông tin thành viên

- Họ tên: Ngọ Đức Trinh
- MSSV: 2A202603088
- Email: ductrinh318@gmail.com
- STT trong nhóm (khớp `<số>.json`): 1 (`1.json`)
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 và gộp Track, điền `gid` Phase 2 cho khúc frame 0–4.
- Trưởng nhóm: giữ `TEAM.md` và quản lý repo nhóm, chạy `tools/ghep.py` cho Phase 1 và Phase 2, push commit `Phase 1`, nộp form Phase 1.
- Kiểm chéo khúc của Bách (frame 4–9) và được Gia kiểm chéo khúc của mình.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và frame 12 trong task P1 theo hướng dẫn hiệu chỉnh của nhóm.
- **Phase 1 (cuboid):** gán cuboid ở chế độ Shape cho khúc frame 0–4 với 5 lớp (Car, Van, Truck, Pedestrian, Cyclist). Bản nộp `nop_bai/p1/1.json` có 78 cuboid ở frame 0–4 (frame 0: 16, frame 1: 15, frame 2: 16, frame 3: 16, frame 4: 15) và 22 cuboid ở frame 12. Frame 2–4 ban đầu được tạo bằng thao tác Propagate từ frame 1 rồi Trinh chỉnh lại từng khối và lưu. Thao tác Propagate đó do Claude thực hiện trên CVAT theo yêu cầu của Trinh.
- **Trưởng nhóm:** điền `TEAM.md`, tạo `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ thư mục `mau/`. Chạy `tools/ghep.py` ghép đủ 4 khúc thành 300 khối cho Phase 1, chép `nhom.json` và push commit `Phase 1` (`6a302e3`). `tools/kiem_tra.py --phase 1 --so-nguoi 4` báo 0 lỗi.
- **Kiểm chéo & sửa lỗi:** Gia kiểm chéo khúc 0–4 và ghi 6 nhóm lỗi trong `KIEM_CHEO.md` (hướng Car 1, Car 3 nhảy tâm ở frame 4, độ dài Van, độ dài Cyclist, chiều cao Pedestrian vỉa hè trái, `occlusion` mặc định). Đối chiếu với `1.json` thấy các điểm này khớp dữ liệu. Trinh kiểm chéo khúc 4–9 của Bách: Car, Van, Cyclist ổn định, riêng Pedestrian có 31 chỗ kích thước lệch hơn 15% giữa các frame liền kề, đã ghi vào `KIEM_CHEO.md`. Trạng thái sửa: ...
- **Phase 2 (tracking & `gid`):** tạo task P2 từ `nhom_p1.zip` và làm trên khúc frame 0–4 với 14 Track, cấp `gid` từ 1 đến 14 (người 1 cấp `gid` trước, ghi vào `SO_ID.csv`). Thao tác điền `gid` trên CVAT do Claude thực hiện theo yêu cầu của Trinh. Kết quả: `nop_bai/p2/1.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`
- Commit `Phase 1`: `6a302e3`

## 5. Tự đánh giá và bài học rút ra

> Trinh tự viết mục này bằng lời của mình. Gợi ý nội dung: điều làm được và chưa tốt, bài học khi phối hợp nhóm và cấp `gid` trước cho cả nhóm, và việc trong buổi lab có dùng Claude hỗ trợ thao tác CVAT (Propagate frame 2–4, điền `gid`) theo sự đồng ý của Coach theo lời Trinh. Trinh nên ghi rõ tên Coach và thời điểm được đồng ý.

...
