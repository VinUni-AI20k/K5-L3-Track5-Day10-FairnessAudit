# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708 (5-fold out-of-fold so với nhãn tuyển dụng lịch sử trên 977 hồ sơ)
- Nhóm và chỉ số đáng lo nhất: Theo khu vực, TINH_LAN_CAN n=192 có tỷ lệ duyệt 0.29 so với 0.60 ở hai nhóm còn lại. DI khu vực = 0.47, EO = 0.21. Tuổi từ 50 trở lên chỉ n=40, DI tuổi = 0.78 nên cần diễn giải dè dặt.

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80 cho từng chiều giới tính, nhóm tuổi và khu vực, đồng thời theo dõi EO và độ chính xác để tránh che giấu đánh đổi.
- Vì sao chọn chỉ số này cho DriverFast: DriverFast ảnh hưởng cơ hội được tuyển, nên trước khi giảm thiểu nhóm ưu tiên tỷ số tỷ lệ duyệt giữa nhóm ít được duyệt nhất và nhóm cao nhất. Ngưỡng 0.80 là dấu hiệu sàng lọc bất lợi chứ không chứng nhận tuân thủ pháp luật. Nhãn ket_qua là quyết định cũ của nhân viên, có thể mang thiên lệch nên không thể dùng EO hay độ chính xác so với nhãn này làm chứng cứ công bằng duy nhất.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: `python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt`
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI giới tính v1 0.85, v2 0.99. DI nhóm tuổi v1 0.78, v2 0.84. DI khu vực v1 0.47, v2 0.96.
- Độ chính xác v2: 0.689 (giảm 0.019, tức 1.9 điểm phần trăm so với v1 0.708).
- Đánh đổi: Cả ba chiều đạt DI tối thiểu 0.80 nhưng EO theo tuổi tăng từ 0.03 lên 0.16 và PP theo khu vực tăng từ 0.01 lên 0.23. Độ chính xác chỉ đo mức lặp lại quyết định tuyển dụng cũ có thể đã thiên lệch, không phải chất lượng thật của tài xế. Nhóm 50 tuổi trở lên chỉ có 40 hồ sơ nên không khẳng định đã công bằng thực chất.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H01325 (bị từ chối trong dự đoán kiểm định chéo v2 và mô hình giải thích trên toàn bộ dữ liệu).
- Hai lý do chính, viết cho ứng viên: Kết quả bài kiểm tra lái xe chưa đủ để vượt ngưỡng tuyển chọn của hệ thống. Hồ sơ ghi nhận một lần vi phạm giao thông trong giai đoạn theo dõi nên hệ thống đánh giá cần xem xét bổ sung về an toàn.
- Điều gì sẽ đổi kết quả: Nếu luyện tập và thi lại để tăng ba điểm bài kiểm tra, mô hình phản thực dự kiến chuyển sang gợi ý duyệt. Cần cho ứng viên kiểm tra hoặc khiếu nại nếu dữ liệu vi phạm bị ghi sai, không khuyến nghị sửa/xóa lịch sử vi phạm thật.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): TRA_LAI
- Điều kiện hoặc việc còn phải làm: (1) Trưởng phòng Tuyển dụng tài xế xác nhận lại nhãn đánh giá dựa trên năng lực, an toàn sau thử việc thay vì chỉ kế thừa quyết định cũ. (2) Bổ sung hồ sơ thuộc nhóm từ 50 tuổi trở lên, soát chất lượng dữ liệu và kiểm tra EO cùng PP, đặc biệt EO tuổi 0.16. (3) Nhóm Kiểm định độc lập kiểm tra trên tập đánh giá ngoài huấn luyện, lập biên bản và trình Ủy ban trước khi thử nghiệm vận hành. (4) Mọi từ chối có nhân viên tuyển dụng quyết định cuối và có quy trình thi lại, khiếu nại. (5) Không đưa kinh nghiệm bị thiếu lệch theo giới vào mô hình khi chưa chứng minh đã khắc phục. Đề xuất này không phải phê duyệt sử dụng v2 để tự động từ chối ứng viên.
