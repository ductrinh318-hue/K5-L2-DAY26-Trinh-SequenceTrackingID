# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | Gia (4) → Trinh (1) | 0–4 | Car 1 (x≈15.6–15.7, y≈6.1) | Hướng mũi khối ngược ~180° (`rz=0.0`, ngược chiều 2 xe đỗ phía trước `rz≈3.14`) | Chưa |
| Phase 1 | Gia (4) → Trinh (1) | 4 | Car 3 (y≈6.3–6.5) | Xe đỗ nhảy tâm từ `x≈31.8–31.9` (frame 0–3) về `x=28.89` ở frame 4 (lệch ~3 m) | Chưa |
| Phase 1 | Gia (4) → Trinh (1) | 0–4 | Van (x≈40.2→37.4, y≈3.3–3.5) | Co chiều dài theo đám điểm (`L=2.76 m` ở frame 0–2, `3.54 m` ở frame 3, `4.00 m` ở frame 4; lệch >15% so với `4.50 m` ở frame 12) | Chưa |
| Phase 1 | Gia (4) → Trinh (1) | 0–4 | Cyclist (x≈29.6→26.6, y≈4.1) | Co chiều dài còn `L=0.95 m` cả 5 frame (chuẩn ~1.8 m); frame 4 lặp nguyên tọa độ frame 1 (`x=28.47`) | Chưa |
| Phase 1 | Gia (4) → Trinh (1) | 0–4 | 2 Pedestrian vỉa hè trái (x≈20.8–21.9, y≈8.0–8.6) | Chiều cao thấp/hơi nổi (`H≈1.31–1.48 m`, `z≈-0.33..-0.50` so với mặt đường ~`-1.0 m`) | Chưa |
| Phase 1 | Gia (4) → Trinh (1) | 0–4 | Các vật bị che khuất một phần | Toàn bộ khối đang để mặc định `occlusion=0`, `truncated=không`, `uncertain=không`; cần rà lại `occlusion=1/2` | Chưa |
| Phase 1 | Trinh (1) → Bách (2) | 4–9 | Pedestrian (nhiều người, ví dụ x≈13.6–15.0, y≈-5.0..-7.5 và x≈33–34.5, y≈-3.8/-5.2) | Kích thước của cùng một người đổi thất thường giữa các frame liền kề (`L` dao động 0.37–1.06 m, `W` 0.43–0.71 m; 31 chỗ lệch >15%). Car, Van, Cyclist ổn định, không thấy nhảy tâm, hướng hoặc kích thước vượt 15% | Chưa |
| Phase 1 | Đức (3) → Gia (4) | 15–24 | 2 Pedestrian vỉa hè bên trái (frame 15: x≈24.4–24.5, y≈8.3 và 8.8) | Thiếu vật: không gán ở frame nào trong khúc 15–24, trong khi hai người này có mặt liên tục ở frame 0–15 (đã gán trong khúc của Trinh, Bách, Đức) | Chưa (đã bổ sung frame 15 ở Phase 2: gid 11, 12) |
| Phase 2 | Gia (4) → Trinh (1) | 0–4 | Toàn bộ 15 Track (gid 1–15) | Đã gộp đủ 15 Track có gid 1–15 (0 Shape rời), nhưng nhiều Track giữ lại hướng mũi ngược so với Bách tại frame 4 (Car gid 1, 10, 13; Van gid 14; Pedestrian gid 11, 12) và còn dao động kích thước nội bộ trong Track (Car gid 10: L=3.73/4.48 m; Van gid 14: W=1.77/2.15 m; Pedestrian gid 5, 7) | Chưa |
| Phase 2 | Gia (4) → Trinh (1) | 4 | Cyclist (gid 15, x≈25.5 vs 28.5) | Tâm tại frame 4 lệch ~3.0 m so với bài của Bách (vượt ngưỡng 2 m của ghep.py nên tách thành 2 dòng không khớp) và chiều dài ngắn (L=1.10 m) | Chưa |
| Phase 2 | QC tổng hợp (`khac_biet_p2.csv`) | 15 | 6 vật ở frame 15 (gid 1, 7, 8, 9, 11, 16) | Khớp đủ vật và gid (0 lỗi thiếu gid / khác gid / tráo gid); còn 6 chỗ lệch kích thước >15% giữa Đức (3.json) và Gia (4.json) tại frame gối 15 (nhom.json lấy theo Đức tại frame 15) | Đã đối chiếu (giữ frame 15 theo bản ghép chuẩn) |
