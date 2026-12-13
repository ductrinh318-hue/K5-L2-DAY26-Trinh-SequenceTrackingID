# Báo cáo cá nhân — DangHoangGia-2A202603065

## 1. Thông tin thành viên

- Họ tên: Đặng Hoàng Gia
- MSSV: 2A202603065
- Email: danggia2412@gmail.com
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC, kiêm viết báo cáo nhóm và kiểm hướng/kích thước

## 2. Phần việc phụ trách

- Gán cuboid 3D (Phase 1) và gộp Track, xử lý `Occluded` / `Outside`, điền `gid` (Phase 2) cho khúc frame `15–24` (gối frame `15` với Nguyễn Mạnh Đức).
- Kiểm chéo khúc `0–4` của Ngọ Đức Trinh (`STT 1`) ở cả Phase 1 và Phase 2.
- Giữ và cập nhật biên bản kiểm chéo `KIEM_CHEO.md`; rà lệch kích thước (`> 15%`) và hướng (`> 15°`) trong `khac_biet_p1.csv` và `khac_biet_p2.csv`.
- Tổng hợp và viết báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame `0` (`17` khối) và frame `12` (`17` khối) trong task Phase 1 (`#30`) để đối chiếu số vật, lớp và hướng với Trinh, Bách, Đức trước khi chia khúc.
- **Phase 1 (cuboid):** Gán `94` cuboid chế độ Shape trong khúc `15–24` (`38 Pedestrian`, `27 Car`, `10 Cyclist`, `10 Truck`, `9 Van`; tổng tệp `nop_bai/p1/4.json` gồm cả frame 0 & 12 hiệu chỉnh là `128` Shape, để trống `gid`). Đã lưu nguyên bản vào `nop_bai/p1/goc/4.json` và `nop_bai/p1/4.json` (commit `8ad2ebd`).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `0–4` của Trinh ở Phase 1 (`6` nhóm vấn đề về hướng Car 1, Car 3 nhảy tâm ở frame 4, độ dài Van/Cyclist, cao độ Pedestrian và `occlusion` mặc định) và Phase 2 (`15` Track có đủ `gid 1–15`, ghi nhận lệch hướng tại frame 4 và lệch tâm `Cyclist gid=15` so với Bách) vào `KIEM_CHEO.md`. Rà `40` dòng `khac_biet_p1.csv` và `26` dòng `khac_biet_p2.csv`; bổ sung `gid=11, 12` tại frame 15 ở Phase 2 theo góp ý kiểm chéo của Đức.
- **Phase 2 (tracking & `gid`):** Trên task `p2` (`#31`), gộp `14` Track và điền `gid` cho cả `7` Shape 1-frame trong khúc `15–24` (giữ nguyên `gid` nối từ khúc trước cho `1–16`, cấp mới `gid 17–21` cho `Truck` xe buýt, `Car` frame 23 và `3 Pedestrian` mới ở frame 20–24), xử lý `Occluded (Q)` và `Outside (O)`, cập nhật `SO_ID.csv` (`gid 17–21` và `frame_cuoi` đến frame `24`). Đã xuất nguyên bản sang `nop_bai/p2/goc/4.json` và `nop_bai/p2/4.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/group_report.md`
- Commit Phase 1 cá nhân: `8ad2ebd`
- Sử dụng AI: Toàn bộ cuboid, Track, đánh dấu `Occluded`/`Outside` và điền `gid` trong CVAT (`#30`, `#31`) do mình tự thao tác thủ công; công cụ AI hỗ trợ trích xuất tệp backup `annotations.json`, chạy `tools/ghep.py` / `tools/kiem_tra.py`, đối chiếu số liệu `khac_biet_*.csv` phục vụ kiểm chéo QC và soạn/rà lỗi trình bày báo cáo.

## 5. Tự đánh giá và bài học rút ra

- **Làm tốt:** Hoàn thành đầy đủ gán nhãn và tracking khúc `15–24`, nối đúng toàn bộ `gid` chuyển tiếp từ khúc trước (`0` lỗi `thiếu gid`, `0` lỗi `khác gid` hoặc trùng `gid` tại frame gối `15`), phát hiện sớm các sai lệch hướng/kích thước của nhóm trong `khac_biet_p1.csv` và `khac_biet_p2.csv` để ghi vào `KIEM_CHEO.md`.
- **Cần cải thiện:** Ở Phase 1 còn bỏ sót 2 người đi bộ vỉa hè trái (`gid=11, 12`) ở khúc `15–24` và có `1` xe đỗ ở frame 15 lệch hướng/chiều cao so với Đức; ở Phase 2 có `1` frame ở `gid=2` đặt nhầm `Outside` thay vì `Occluded` trước khi vật hiện lại ở frame 18.
- **Bài học:** Cần kiểm tra trực tiếp cùng người giữ khúc liền kề tại frame gối trước khi đóng Phase 1, và luôn dùng `Color by → Instance` tua đủ 25 frame trên bản ghép `nhom_p2.zip` để phát hiện nhanh các Track bị đứt hoặc sai trạng thái `Outside`/`Occluded`.
