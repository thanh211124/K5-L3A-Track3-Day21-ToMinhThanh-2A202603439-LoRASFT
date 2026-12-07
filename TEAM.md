# LAB 21 · Nhóm

Tên nhóm: cá nhân (nhóm 1 người) · Lớp: L3A · Repo: K5-L3A-Track3-Day21-ToMinhThanh-2A202603439-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Tô Minh Thành (trưởng nhóm) | 2A202603439 | Làm toàn bộ: mask audit, train, so sánh, export, báo cáo | chưa |

# Cá nhân

## ToMinhThanh-2A202603439

- Checkpoint đã làm: CP1 / CP2 / CP3 / CP4
- Đã làm gì: Dựng môi trường (Python 3.14 + PyTorch CUDA) trên laptop RTX 3050 4GB, chạy mask audit và đọc phần được tính loss, train LoRA (r=16, α=32, all-linear) live trên đường LogiX. Chạy so sánh base (zero/few) vs adapted trên cùng dev task IDs với k = 3, đo regression trên contract SQL, rồi export GGUF (f16, Q8_0, Q4_K_M) và chạy lại dev slice bằng llama-server.
- Đóng góp: 100%
