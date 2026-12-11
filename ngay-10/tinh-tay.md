# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.625 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có công bằng theo thước đo tỷ lệ duyệt ngang nhau (DP = 0.00, DI = 1.00), vì cả nhóm Nam (n = 10) và nhóm Nữ (n = 10) đều có đúng 5 ứng viên được duyệt, đạt cùng tỷ lệ duyệt 0.50. Tuy nhiên, thước đo này không xét đến tỷ lệ thực sự đủ điều kiện sau 3 tháng lái thử nên che khuất việc nhóm Nữ có tới 8/10 người đủ điều kiện so với 5/10 ở nhóm Nam.
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không công bằng theo cơ hội ngang nhau (EO = 0.375, chênh 37.5 điểm phần trăm), vì toàn bộ ứng viên Nam đủ điều kiện đều được duyệt (5/5, TPR = 1.00) trong khi nhóm Nữ có 8 người đủ điều kiện nhưng chỉ 5 người được duyệt (TPR = 5/8 = 0.625, còn 3 ứng viên đủ điều kiện U16, U17, U18 bị từ chối nhầm). Khi tỷ lệ gốc đủ điều kiện giữa hai nhóm khác nhau (0.50 so với 0.80), việc giữ tỷ lệ duyệt ngang nhau ở mức 0.50 tất yếu buộc nhóm có tỷ lệ đủ điều kiện cao hơn phải chịu tỷ lệ bỏ sót lớn hơn.
