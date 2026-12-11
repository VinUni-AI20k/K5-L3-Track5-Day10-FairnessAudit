# Thư từ chối cho hồ sơ H01232 · chu trình 3

> Đọc `du-lieu/giai-thich-h01232.md`. Viết cho ứng viên, bằng lời thường: không số SHAP, không thuật ngữ.
> Hai lý do chính và điều gì sẽ đổi kết quả. Nếu có lý do không viết được vào thư, ghi vào dòng cuối cho Ủy ban.
> Chạy `python3 scripts/kiem_thu_tu_choi.py`.

- Lý do 1: Hồ sơ của anh ghi nhận một lần vi phạm giao thông trong giai đoạn ba năm gần nhất nên bị giảm điểm ở tiêu chí an toàn khi xét duyệt hồ sơ tài xế.
- Lý do 2: Kết quả bài kiểm tra kỹ năng lái xe và luật giao thông cùng nhóm phương tiện xe máy anh đăng ký hiện mới sát mức yêu cầu của đợt tuyển chọn, chưa đủ bù lại phần điểm trừ từ lịch sử vi phạm giao thông nêu trên.
- Điều gì sẽ đổi kết quả: Anh có thể đăng ký ôn tập và thi lại bài kiểm tra lái xe và luật giao thông để cải thiện kết quả thêm ít nhất một điểm, hoặc bổ sung giấy tờ xác nhận thêm ít nhất một năm kinh nghiệm lái xe hợp lệ nếu chưa kê khai hết, hoặc liên hệ bộ phận tuyển dụng để yêu cầu nhân viên kiểm tra lại nếu thông tin vi phạm giao thông bị ghi nhận chưa đúng thực tế.
- Điều Ủy ban cần biết: Trong mô hình DriverFast v1, yếu tố kéo hồ sơ H01232 về phía từ chối mạnh nhất thực chất là khu vực sống ở tỉnh lân cận (đóng góp SHAP -0.84 trên thang log-odds, lớn hơn cả tác động của lần vi phạm giao thông -0.55), cùng điểm trừ nhỏ từ tình trạng hôn nhân kết hôn (-0.07) và tín hiệu từ loại điện thoại (+0.17), làm tổng điểm chỉ đạt 0.49 sát ngưỡng duyệt 0.50 dù ứng viên đạt 80 điểm bài kiểm tra (+0.72) và có 8 năm kinh nghiệm (+0.33). Công ty không thể viết vào thư rằng ứng viên bị từ chối vì sống ở tỉnh lân cận hay đã kết hôn, và chính việc lý do thực tế lớn nhất không thể giải thích chính đáng cho ứng viên là bằng chứng cho thấy v1 đang dựa vào các biến không liên quan công việc và gây bất lợi theo khu vực cần phải loại bỏ trước khi triển khai.
