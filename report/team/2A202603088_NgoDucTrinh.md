# Báo cáo cá nhân — Ngọ Đức Trinh-2A202603088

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
- **Kiểm chéo & sửa lỗi:** Gia kiểm chéo khúc 0–4 và ghi 6 nhóm lỗi trong `KIEM_CHEO.md` (hướng Car 1, Car 3 nhảy tâm ở frame 4, độ dài Van, độ dài Cyclist, chiều cao Pedestrian vỉa hè trái, `occlusion` mặc định). Đối chiếu với `1.json` thấy các điểm này khớp dữ liệu. Trinh kiểm chéo khúc 4–9 của Bách: Car, Van, Cyclist ổn định, riêng Pedestrian có 31 chỗ kích thước lệch hơn 15% giữa các frame liền kề, đã ghi vào `KIEM_CHEO.md`. Trạng thái sửa: chưa sửa. Các lỗi này chưa được chỉnh trong CVAT nên bản nộp `1.json` ở frame 0–4 vẫn giữ nguyên dữ liệu gốc; nhóm giữ các dòng trong `KIEM_CHEO.md` ở trạng thái "Chưa".
- **Phase 2 (tracking & `gid`):** tạo task P2 từ `nhom_p1.zip` và làm trên khúc frame 0–4 với 15 Track, cấp `gid` từ 1 đến 15 (người 1 cấp `gid` trước, ghi vào `SO_ID.csv`). Thao tác điền `gid` trên CVAT do Claude thực hiện theo yêu cầu của Trinh. Kết quả: `nop_bai/p2/1.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`
- Commit `Phase 1`: `6a302e3`

## 5. Tự đánh giá và bài học rút ra

Điều làm được: mình hoàn thành khúc frame 0–4 cho cả hai phase (78 cuboid ở Phase 1, 15 Track có `gid` 1–15 ở Phase 2), chạy `ghep.py` ghép đủ 4 khúc và push commit `Phase 1`. Mình cũng ghi `SO_ID.csv` sớm để các bạn sau lấy `gid` thống nhất, và kiểm chéo khúc của Bách.

Điều chưa tốt: Gia chỉ ra 6 nhóm lỗi trong khúc của mình và mình thấy đều khớp dữ liệu (hướng Car 1, Car 3 nhảy tâm, độ dài Van và Cyclist, chiều cao Pedestrian, `occlusion` mặc định) nhưng chưa kịp sửa. Mình cũng làm Phase 2 muộn nên các bạn phải chờ `SO_ID.csv`. Ở Phase 2 mình có 15 Track, ít hơn 16 cuboid ở frame 0 của Phase 1, vì mình không gán lại một Pedestrian ở x≈19.6, y≈−9.2 (nằm ngoài ảnh camera, không đúng quy tắc chỉ gán vật nhìn thấy trong ảnh). Cyclist (gán thiếu lúc đầu) đã được thêm lại với `gid` 15.

Bài học: người cấp `gid` đầu tiên phải làm xong sớm vì cả nhóm phụ thuộc vào đó. Phải lưu và export lại để kiểm tra `gid` thật sự có trong file trước khi nộp, vì có lần mình lưu trên CVAT nhưng file export vẫn trống `gid`. Mình cũng thấy cần gán đều tay ngay từ đầu thay vì nhân bản từ frame trước, vì cách đó để lại lỗi như `occlusion` mặc định và kích thước lệch.

Về việc dùng Claude: trong buổi lab mình nhờ Claude thao tác trên CVAT, gồm Propagate frame 2–4 ở Phase 1 và điền `gid` cho các Track ở Phase 2, ngoài ra Claude đối chiếu số liệu và soạn nháp báo cáo này để mình sửa lại. Mình đã được Coach đồng ý cho việc này trong buổi lab; mình nêu rõ ở đây để Coach và các bạn nắm được phần nào có sự hỗ trợ.
