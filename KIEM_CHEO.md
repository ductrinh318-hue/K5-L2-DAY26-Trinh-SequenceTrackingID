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
| Phase 1 | Đức (3) → Gia (4) | 15–24 | 2 Pedestrian vỉa hè bên trái (frame 15: x≈24.4–24.5, y≈8.3 và 8.8) | Thiếu vật: không gán ở frame nào trong khúc 15–24, trong khi hai người này có mặt liên tục ở frame 0–15 (đã gán trong khúc của Trinh, Bách, Đức) | Chưa |
