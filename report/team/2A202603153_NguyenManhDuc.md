# Báo cáo cá nhân — NguyenManhDuc-2A202603153

## 1. Thông tin thành viên

- Họ tên: Nguyễn Mạnh Đức
- MSSV: 2A202603153
- Email: nguyenmanhduc17111@gmail.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 9–15 (gối frame 9 với Bách, frame 15 với Gia)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 và gộp Track, điền `gid` Phase 2 cho khúc frame 9–15.
- Giữ sổ ID: ghi `SO_ID.csv` (`gid`, lớp, mô tả, frame đầu/cuối, người cấp), điều phối việc nhận `gid` tại frame gối 9 (từ Bách) và 15 (sang Gia), cuối buổi đối chiếu sổ với `gid` thực tế trong `nop_bai/p2/nhom.json`.
- Kiểm chéo khúc của Gia (frame 15–24).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 (16 khối: 3 Car, 1 Van, 1 Cyclist, 11 Pedestrian) và frame 12 (18 khối) để so với nhóm. Khi đặt cạnh nhau, kết quả của các thành viên gần như giống nhau; ngoài ca xe bus ở frame 0 (nhóm chốt không gán, ghi trong `QUYET_DINH.md`), nhóm không có điểm bất đồng nào khác nên mình giữ nguyên cách gán khi sang Phase 1.
- **Phase 1 (cuboid):**
  - Gán 82 cuboid chế độ Shape trên frame 9–15 (12 / 12 / 12 / 18 / 10 / 9 / 9 khối theo từng frame), đủ `occlusion`, `truncated`, `uncertain`.
  - Tự soát trước khi nộp: phát hiện mặt đường ở frame 15 cao hơn frame 14 khoảng 0,7 m (đo trên point cloud), nên giữ cao độ khối frame 15 theo mặt đường của chính frame đó; hạ nhẹ 9 khối frame 15 cho đáy chạm đường; bỏ 6 khối ở x âm tại frame 14; đặt `truncated = có` cho 1 người đi bộ bị cắt mép ảnh.
  - Frame gối 9 với Bách: 12/12 khối khớp cặp, 7 chỗ lệch (6 kích thước > 15%, 1 hướng > 15°). Frame gối 15 với Gia: 6 vật chỉ mình gán, 8 vật chỉ Gia gán, 1 xe lệch kích thước và hướng. Nhóm quyết định giữ nguyên các khối ở hai frame gối, không sửa thêm.
- **Kiểm chéo & sửa lỗi:** kiểm khúc frame 15–24 của Gia, phát hiện Gia không gán 2 người đi bộ trên vỉa hè bên trái (ở frame 15 nằm quanh x = 24,4–24,5, y = 8,3 và 8,8), trong khi hai người này có mặt liên tục từ frame 0 đến 15. Đã ghi vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):**
  - Tạo task `P2` từ `nhom_p1.zip` ghép đủ 4 tệp; gộp 12 Track và giữ 1 Shape (người đi bộ chỉ xuất hiện ở frame 9) trong khúc 9–15.
  - Đặt Outside cho 2 xe/người rời vùng gán ở frame 13 và Cyclist ở frame 14.
  - Thống nhất kích thước theo Track (11/12 Track giữ nguyên kích thước qua các frame).
  - Thêm keyframe ở frame 12–14 vì khối nội suy giữa frame 13 và 15 bị nâng lơ lửng (do mặt đường frame 15 cao hơn); số khối lệch > 0,15 m so với vị trí Phase 1 giảm từ 25 xuống 16.
  - Điền `gid` theo `SO_ID.csv`: nhận `gid` 1, 5–15 của Trinh qua khúc của Bách tại frame 9 (khớp 12/12 vật với bảng Bách gửi). Người đi bộ ở y ≈ −9 có trong khúc của Bách ở frame 5–7, bị che LiDAR ở frame 8–9 nên không có khối, rồi hiện lại từ frame 10 trong khúc của mình; theo guideline (bị che rồi hiện lại thì giữ nguyên một `gid`) mình dùng chung số mới 16 cho cả đoạn frame 5–15. Khúc 9–15 không phát sinh vật mới nào khác. Đã gửi bảng `gid` cho Bách và Gia để thống nhất ở frame gối.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`
- Commit: `847fc9b` (Phase 1 khúc 9–15), `b328e29` (Phase 2 khúc 9–15, bản tạm chưa có `gid`)
- Sử dụng AI: dùng Claude để tra thao tác CVAT (Merge/Split, keyframe, Occluded/Outside), chạy `tools/ghep.py` / `tools/kiem_tra.py`, thao tác Git đọc số liệu thống kê (vị trí, kích thước, số điểm LiDAR) từ tệp backup để tự soát, và soạn nháp câu chữ báo cáo này từ thông tin mình cung cấp. Toàn bộ cuboid, Track và `gid` do mình tự gán và sửa bằng tay trên CVAT.

## 5. Tự đánh giá và bài học rút ra

**Làm tốt**

- Tự soát kỹ trước khi nộp: đối chiếu cao độ khối với point cloud nên phát hiện mặt đường ở frame 15 cao hơn frame 14 khoảng 0,7 m, nhờ đó không hạ nhầm cả frame 15 xuống dưới mặt đường.
- Ở Phase 2, thống nhất được kích thước cho 11/12 Track và sửa các khối nội suy bị lơ lửng ở frame 14, giảm số khối lệch quá 0,15 m so với Phase 1 từ 25 xuống 16.
- Đặt Outside đúng frame cho các vật rời vùng gán (Car và Pedestrian ở frame 13, Cyclist ở frame 14).

**Chưa tốt**

- Ở Phase 1, kích thước của cùng một vật còn dao động giữa các frame (ví dụ Cyclist ở frame 10 dài 2,66 m trong khi các frame khác khoảng 2,1 m; người đi bộ cao từ 1,58 đến 1,97 m), nên sang Phase 2 phải chỉnh lại từng keyframe.
- Lúc Merge mình bỏ cách frame (keyframe chỉ ở frame 9, 11, 13, 15), khối ở các frame xen giữa do CVAT nội suy nên bị lệch, có khối ở frame 14 lơ lửng tới 0,63 m.
- Hiểu nhầm thao tác Split: tưởng phải bấm `M` để chốt nên vô tình mở chế độ Merge, mất thời gian tìm lỗi.
- Track người đi bộ ở khoảng (15,0; −5,2) còn sót lỗi: kích thước ở frame 12 chưa thống nhất và Track hiện lại ở frame 16 sau khi đã đặt Outside ở frame 13.
- Các chỗ lệch ở frame gối với Bách (7 chỗ ở frame 9) và với Gia (frame 15 lệch danh sách vật) chưa được xử lý.

**Ca khó nhất**

Người đi bộ ở y ≈ −9 (`gid` 16): có mặt ở frame 5–7 trong khúc của Bách, bị che LiDAR ở frame 8–9 nên không gán được khối, rồi hiện lại từ frame 10 trong khúc của mình. Khó ở chỗ phải xác định đây là cùng một người chứ không phải người mới; mình đối chiếu vị trí và hướng đi trước và sau đoạn bị che để giữ chung một `gid` theo guideline. Ngoài ra, mặt đường ở frame 15 cao hơn các frame trước nên khối nội suy giữa frame 13 và 15 bị nâng lên, phải đặt thêm keyframe để hạ khối xuống.

**Lần sau sẽ làm khác**

- Chốt một kích thước cho mỗi vật ngay từ Phase 1 (lấy ở frame thấy rõ nhất) và dùng lại cho mọi frame.
- Khi Merge chọn khối ở đủ mọi frame; gộp xong tua lại để kiểm tra ngôi sao keyframe.
- Luôn soát hình chiếu Side để xem đáy khối, nhất là khi sang frame có mặt đường thay đổi.
- Ngồi so frame gối với người khúc bên cạnh ngay sau khi gán xong, trước khi trưởng nhóm ghép.
