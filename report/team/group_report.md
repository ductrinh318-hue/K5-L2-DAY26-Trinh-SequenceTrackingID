# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Trinh (Lớp/Level: `L2`, Repo: `K5-L2-DAY26-Trinh-SequenceTrackingID`)
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả 4 thành viên (`Ngọ Đức Trinh`, `Giang Nguyễn Xuân Bách`, `Nguyễn Mạnh Đức`, `Đặng Hoàng Gia`) thực hiện gán độc lập **frame 0** và **frame 12** trên task `P1` trong giai đoạn hiệu chỉnh (phút 20–40), sau đó đặt 4 bài cạnh nhau để đối chiếu số lượng vật, lớp, kích thước, hướng và thuộc tính:

- **Số lượng vật ban đầu ở frame 0 / frame 12:** Trinh (`16` / `22`), Bách (`23` / `23`), Đức (`16` / `18`), Gia (`17` / `17`).
- **Điểm bất đồng chính và quy ước đã chốt trong [QUYET_DINH.md](../../QUYET_DINH.md):** Tại `000000.pcd` xuất hiện một xe bus lớn nhìn thấy rõ, nhưng `GUIDELINE.md` chỉ đề cập `Van` (minibus cỡ nhỏ) và `Truck` (xe tải/đầu kéo). Nhóm thảo luận và Bách (Giữ guideline) chốt **không gán** xe bus tại ca này để giữ chuẩn chung.
- Sau khi chốt, nhóm chia 4 khúc gối nhau 1 frame (`0–4`, `4–9`, `9–15`, `15–24`), thực hiện Phase 1 (chốt commit `6a302e3`) và chuyển sang Phase 2 ghép chuỗi thành **21 Track** thống nhất `gid` từ `1` đến `21` trong `nop_bai/p2/nhom.json`.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi nhận trực tiếp từ `tools/ghep.py` ở `khac_biet_p1.csv` (Phase 1) và `khac_biet_p2.csv` (Phase 2 `--track`):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 40 | 40 (giữ nguyên hiện trạng frame gối để chốt mốc `Phase 1`; 0 lỗi ở `kiem_tra.py --phase 1`) | Thiếu khớp vật tại frame gối (`19` dòng `chỉ người k gán` ở frame 4 và 15) và `kích thước lệch quá 15%` (`16` dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 26 | 26 (0 lỗi ID: `0` thiếu `gid`, `0` khác `gid`, `0` trùng `gid`/lớp; còn lệch hình học ở frame 4 & 15) | `kích thước lệch quá 15%` (`18` dòng), `hướng lệch quá 15 độ` (`6` dòng), và lệch tâm `Cyclist gid=15` tại frame 4 (`2` dòng) |

## 4. Ba ca khó nhất

1. **Phân biệt xe bus lớn (`frame 0` và `frame 16–24`, `gid=17` ở `x≈39.9, y≈0.5`):**
   - *Ý kiến khác nhau:* `GUIDELINE.md` không có lớp `Bus`, chỉ có `Van` (minibus cỡ nhỏ) và `Truck` (xe tải/đầu kéo). Ở buổi hiệu chỉnh frame 0 (`000000.pcd`), một số thành viên phân vân có nên gán hay bỏ; đến cuối đoạn (frame 16–24), xe vào gần và có nhiều điểm hơn.
   - *Cách chốt & lý do:* Tại frame 0 chốt không gán trong `QUYET_DINH.md`; tại khúc `16–24`, Gia gán vào lớp `Truck` với `gid=17` và ghi chú rõ `(xe buyt)` trong `SO_ID.csv` để không bỏ sót vật thể lớn trong vùng quan sát.
2. **Thay đổi cao độ mặt đường tại frame `15` và cụm người đi bộ `gid=2..6` bị che khuất (`x≈15–19, y≈-4.5..-8.1`):**
   - *Ý kiến khác nhau:* Mặt đường tại frame 15 cao hơn frame 14 khoảng `0,7 m` theo point cloud (nhận xét của Đức), khiến khối nội suy giữa frame 13–15 dễ bị nâng lơ lửng; đồng thời cụm 5 người đi bộ bên phải bị che/gián đoạn ở khúc 9–15 nhưng hiện lại ở khúc 16–23.
   - *Cách chốt & lý do:* Dùng `Q` (`Occluded`) cho các frame bị che hoàn toàn ở khúc sau và `O` (`Outside`) khi khuất/rời vùng gán hẳn, giữ nguyên `gid 2–6` để bảo toàn tính liên tục của từng cá thể thay vì tạo ID mới.
3. **Nối `gid` khi vật bị gián đoạn qua frame gối `15` (`Car gid=10`, `Cyclist gid=15`) và bổ sung `gid=11, 12`:**
   - *Ý kiến khác nhau:* Ở `nop_bai/p2/3.json`, `Car gid=10` dừng ở frame 12 và `Cyclist gid=15` dừng ở frame 13 nên không có mặt tại frame gối 15 của Đức, trong khi vẫn xuất hiện ở `16–24` của Gia; ngoài ra Đức ghi nhận trong `KIEM_CHEO.md` việc Gia thiếu 2 người đi bộ vỉa hè trái (`gid=11, 12`) ở frame 15–24.
   - *Cách chốt & lý do:* Nhờ đối chiếu quỹ đạo và vị trí trong `SO_ID.csv`, nhóm giữ nguyên `gid=10` và `gid=15` ở khúc 16–24 để không làm vỡ Track; Gia bổ sung Shape 1-frame cho `gid=11, 12` tại frame 15 và đồng bộ lại `frame_cuoi` cho toàn bộ 21 dòng trong `SO_ID.csv`.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md` (`2A202603088_NgoDucTrinh.md`, `2A202603105_GiangNguyenXuanBach.md`, `2A202603153_NguyenManhDuc.md`, `2A202603065_DangHoangGia.md`).

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Bổ sung quy ước cho xe bus kích thước lớn ngay trong `GUIDELINE.md`:** Nêu rõ gộp vào `Truck` hay bỏ qua trong toàn bộ chuỗi 25 frame để tránh khác biệt giữa đầu đoạn và cuối đoạn.
2. **Chốt kích thước chuẩn từng vật ngay từ frame rõ nhất ở Phase 1:** Giảm tình trạng co hộp theo đám điểm thưa (nguyên nhân chính dẫn đến 16 lỗi lệch kích thước >15% ở Phase 1 và 18 lỗi ở Phase 2).
3. **Ngồi đối chiếu trực tiếp từng cặp tại 3 frame gối (`4`, `9`, `15`) trước khi push Phase 1:** Chạy `tools/ghep.py` sớm và xử lý dứt điểm `khac_biet_p1.csv` trước khi khóa thư mục `nop_bai/p1/` để tránh kéo theo sai lệch hướng/kích thước sang Phase 2.
