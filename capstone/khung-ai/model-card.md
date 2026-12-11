# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên. Thay mọi “…”.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: Duyệt nhanh hồ sơ tài xế — DriverFast (mã hệ thống `A10`), mô hình thử nghiệm giảm thiểu `v2` của đợt kiểm định ngày `2026-12-11` (trạng thái sổ đăng ký Ngày 9: `CHO_PHE_DUYET`, `kiem_dinh_gan_nhat = CHUA`; Nhóm Kiểm định Ngày 10 đề xuất `TRA_LAI`, chưa phê duyệt phát hành sản xuất; lưu ý phân biệt bản thử nghiệm kỹ thuật 3 đặc trưng này với phương án kinh doanh "DriverFast v2" tự động từ chối 18% hồ sơ điểm < 0.2 đã bị Hội đồng Ngày 9 trả lại).
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: Hồi quy logistic tuyến tính (huấn luyện bằng hạ gradient, ngưỡng điểm mặc định `0.50`, không dùng trọng số cân bằng mẫu và không áp ngưỡng riêng theo nhóm); chỉ sử dụng 3 đặc trưng liên quan trực tiếp đến công việc gồm `diem_bai_test` (điểm kiểm tra kỹ năng lái xe và luật, đóng góp toàn cục trung bình `0.79` log-odds), `so_vi_pham` (số lần vi phạm giao thông trong 3 năm gần nhất, đóng góp trung bình `0.22`) và `loai_xe` (phương tiện đăng ký chạy xe máy hoặc ô tô, đóng góp trung bình `0.06`). Đã loại bỏ 6 biến của v1 gồm `gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi` và `nam_kinh_nghiem` (do thiếu dữ liệu lệch theo giới trong datasheet Ngày 7).

## 2. Mục đích sử dụng

- Dùng cho: Hỗ trợ nhân viên tuyển dụng tại thị trường Việt Nam sơ loại hồ sơ ứng tuyển tài xế xe máy và ô tô trên nền tảng CaseCo (loại quyết định `HO_TRO`: chỉ gợi ý để nhân viên tuyển dụng xem xét và ra quyết định cuối cùng, sau khi hoàn tất các điều kiện khắc phục của Ủy ban Quản trị AI).
- Không được dùng cho: Không được dùng để tự động từ chối ứng viên mà không có con người xét duyệt cuối cùng; không dùng để chấm điểm an toàn, xếp hạng thưởng phạt, khóa tài khoản tài xế đang hoạt động (như `A08` SafeScore) hoặc đánh giá nhân sự ngoài tuyển dụng tài xế; không được đem mô hình huấn luyện trên dữ liệu Việt Nam triển khai trực tiếp cho thị trường nước ngoài (như Ba Lan/EU) khi chưa huấn luyện, kiểm định lại trên dữ liệu địa phương và hoàn tất hồ sơ tuân thủ hệ thống rủi ro cao theo EU AI Act Phụ lục III điểm 4(a).

## 3. Nhóm người được đánh giá

- Ứng viên nộp hồ sơ đăng ký làm tài xế đối tác (xe máy, ô tô) của CaseCo tại Việt Nam; tác động trực tiếp đến cơ hội tiếp cận việc làm và thu nhập (mức tác động nội bộ `CAO`, cấp quản trị nội bộ `CAP_3`).
- Ba chiều nhân khẩu học và địa lý được tách riêng để kiểm định công bằng trên 977 hồ sơ: giới tính (`Nam` n = 855, `Nữ` n = 122), nhóm tuổi (`dưới 50` n = 937, `50 trở lên` n = 40 — nhóm nhỏ dưới 50 hồ sơ) và khu vực cư trú (`NOI_THANH` n = 427, `NGOAI_THANH` n = 358, `TINH_LAN_CAN` n = 192).

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: Chỉ số hiệu năng tham chiếu là độ chính xác kiểm định chéo 5 phần so với quyết định tuyển dụng lịch sử (v2 đạt `0.689`, tỷ lệ duyệt chung `0.551`, giảm `0.019` so với v1 `0.708`; lưu ý chỉ số này chỉ phản ánh mức khớp với quyết định nhân viên cũ chứ không đo chất lượng lái xe an toàn thực tế). Chỉ số công bằng chính được nhóm chọn trước khi giảm thiểu là tỷ số tỷ lệ duyệt `DI` (quy tắc bốn phần năm) với ngưỡng sàng lọc tối thiểu `0.80` trên từng chiều giới tính, nhóm tuổi và khu vực (v2 đạt `DI` giới tính `0.99`, nhóm tuổi `0.84`, khu vực `0.96`), đồng thời theo dõi bắt buộc `DP`, `EO` (chênh `TPR`), `EODDS` và `PP` (chênh `PPV`) để ghi nhận đầy đủ đánh đổi (`EO` nhóm tuổi tăng từ `0.03` lên `0.16`; `PP` khu vực tăng từ `0.01` lên `0.23`).

## 5. Dữ liệu đánh giá

- Bộ dữ liệu giả lập `du-lieu/ho-so-huan-luyen.csv` gồm `977` hồ sơ ứng tuyển tài xế nguồn `S1B_APP` giai đoạn 2025–2026 (lọc từ 2.600 hồ sơ ban đầu theo Datasheet Ngày 7 sau khi loại 900 `S1A_APP`, 450 `S2_MOI_GIOI`, 250 `S3_DOI_TAC` thiếu căn cứ đồng ý huấn luyện và 23 hồ sơ `S1B_APP` có `phan_doi_huan_luyen=co` theo `Y6`), đánh giá bằng kiểm định chéo 5 phần ngoài mẫu (`ket-qua/v2-du-doan.csv`: mỗi hồ sơ được dự đoán bởi mô hình huấn luyện trên 4 phần còn lại chưa thấy hồ sơ đó).
- Nhãn đánh giá `ket_qua` là quyết định duyệt/từ chối lịch sử của nhân viên tuyển dụng (tỷ lệ nhãn duyệt chênh mạnh theo khu vực: `0.38` ở `TINH_LAN_CAN` dù điểm test trung bình `73.0` so với `0.57` ở `NOI_THANH` và `NGOAI_THANH`; theo giới tính: `0.48` ở Nữ dù điểm test trung bình `75.4` so với `0.54` ở Nam điểm test trung bình `73.2`; theo tuổi: `0.42` ở nhóm từ 50 tuổi trở lên so với `0.54` ở nhóm dưới 50). Hiện chưa có tập kiểm thử độc lập đo bằng kết quả lái xe an toàn thực tế sau thử việc và chưa có dữ liệu ứng viên tại Ba Lan.

## 6. Dữ liệu huấn luyện

- Cùng nguồn `du-lieu/ho-so-huan-luyen.csv` (977 hồ sơ `S1B_APP` tại Việt Nam năm 2025–2026; Datasheet Ngày 7 hiện xếp `CHUA_DUNG_DUOC` cho vận hành thực tế nên chỉ dùng để phân tích thiên lệch và kiểm định nội bộ) chia theo 5 phần huấn luyện – kiểm định chéo.
- Ba cột đầu vào của v2 được mã hóa trong `scripts/_mo_hinh.py`: `diem_bai_test` chuẩn hóa theo `(điểm − 74) / 10`, `so_vi_pham` giữ số lần vi phạm giao thông trong 3 năm gần nhất, `loai_xe` mã hóa nhị phân (`XE_MAY` = 0, các loại ô tô `O_TO_4`/`O_TO_7` = 1). Các thuộc tính được bảo vệ (`gioi_tinh`, `tuoi`, `hon_nhan`), biến đại diện (`ten_dem` tách từ `ho_ten` có `V = 1.00`, `thiet_bi`, `khu_vuc`, `gio_nop`) và `nam_kinh_nghiem` (thiếu 25% ở Nữ so với 3% ở Nam, Cramér's V trạng thái thiếu với giới tính = `0.30`, chưa đạt ngưỡng `Y5` Ngày 7) đều không đưa vào huấn luyện v2; cột nhạy cảm chỉ lưu ở kho `KIEM_DINH` lớp `HAN_CHE` có kiểm soát truy cập để đo công bằng theo nhóm.

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---|---|---|---|
| Giới tính: Nam | 855 | 0.55 | 0.73 | Tỷ lệ nhãn duyệt 0.54, FPR 0.34, PPV 0.71; DI giới tính = 0.99, EO = 0.02 |
| Giới tính: Nữ | 122 | 0.56 | 0.71 | Tỷ lệ nhãn duyệt 0.48, FPR 0.42, PPV 0.60; chênh PPV theo giới PP = 0.11 |
| Nhóm tuổi: dưới 50 | 937 | 0.55 | 0.72 | Tỷ lệ nhãn duyệt 0.54, FPR 0.35, PPV 0.71; chiếm đa số hồ sơ đánh giá |
| Nhóm tuổi: 50 trở lên | 40 | 0.65 | 0.88 | Nhóm nhỏ (n = 40 < 50), sai số mẫu lớn; tỷ lệ nhãn duyệt 0.42, FPR 0.48, PPV 0.58, DI tuổi = 0.84 nhưng EO tuổi = 0.16 |
| Khu vực: NOI_THANH | 427 | 0.55 | 0.72 | Tỷ lệ nhãn duyệt 0.57, FPR 0.32, PPV 0.75 |
| Khu vực: NGOAI_THANH | 358 | 0.55 | 0.71 | Tỷ lệ nhãn duyệt 0.57, FPR 0.33, PPV 0.74; DI khu vực = 0.96, EO = 0.08 |
| Khu vực: TINH_LAN_CAN | 192 | 0.57 | 0.79 | Tỷ lệ duyệt tăng từ 0.29 (v1) lên 0.57 (v2), nhưng tỷ lệ nhãn duyệt cũ chỉ 0.38 nên FPR = 0.43, PPV = 0.52 (PP khu vực = 0.23) |

## 8. Cân nhắc đạo đức

- Rủi ro lặp lại thiên lệch lịch sử từ nhãn: vì `ket_qua` là quyết định cũ của nhân viên tuyển dụng vốn khắt khe hơn với ứng viên ở `TINH_LAN_CAN`, việc dùng `PPV` hay độ chính xác so với nhãn cũ để từ chối cải tiến công bằng sẽ duy trì bất lợi địa lý không gắn với kỹ năng lái xe.
- Đạt ngưỡng sàng lọc `DI >= 0.80` không đồng nghĩa mô hình công bằng tuyệt đối hay tự động hợp pháp theo Bộ luật Lao động 2019, Luật Trí tuệ nhân tạo 134/2025 và EU AI Act: v2 vẫn phát sinh đánh đổi ở `EO` nhóm tuổi (`0.16`) và `PP` khu vực (`0.23`), đồng thời cần tiếp tục kiểm tra các nhóm giao thoa (giới tính × khu vực) để không bỏ sót nhóm thiểu số kép.
- Xử lý dữ liệu nhạy cảm có giới hạn mục đích: giới tính, tuổi và tình trạng hôn nhân không được dùng làm căn cứ chấm điểm tuyển dụng mà chỉ lưu tách biệt có phân quyền để đo và sửa thiên lệch (phù hợp nguyên tắc bảo vệ dữ liệu cá nhân và tinh thần Điều 4a EU AI Act sửa đổi bởi Quy định 2026/1744); mọi quyết định ảnh hưởng đến việc làm phải giải thích được bằng lý do công việc cụ thể mà ứng viên có thể tự cải thiện.

## 9. Khuyến cáo và giới hạn

- Khuyến cáo triển khai hiện tại: Nhóm Kiểm định đề xuất `TRA_LAI` (giữ trạng thái `CHO_PHE_DUYET` trong sổ đăng ký AI), chưa đưa v2 vào vận hành chính thức và cấm dùng mô hình để tự động từ chối hồ sơ.
- Giới hạn dữ liệu và mô hình: nhóm từ 50 tuổi trở lên chỉ có `n = 40` hồ sơ nên kết quả theo tuổi chưa đủ độ chắc chắn thống kê; đặc trưng `nam_kinh_nghiem` đang phải loại tạm thời do khai thiếu lệch theo giới; mô hình mới kiểm định chéo trên 977 hồ sơ giả lập tại Việt Nam, không thay thế được kiểm định độc lập trên tập dữ liệu mới hay tại thị trường Ba Lan.
- Điều kiện bắt buộc trước khi trình Ủy ban Quản trị AI phê duyệt lại: (1) chuẩn hóa nhãn đánh giá dựa trên năng lực và an toàn lái xe sau thử việc, thu thập bổ sung mẫu nhóm từ 50 tuổi trở lên, xác minh nhật ký đồng ý/ẩn định danh `ho_ten` (`Y6`) và chỉ xem xét lại `nam_kinh_nghiem` khi chênh lệch tỷ lệ thiếu giữa Nữ và Nam `<= 5 điểm phần trăm` kèm `V < 0.20` (`Y5`); (2) bổ sung phân quyền mục đích `DriverFast` vào ma trận truy cập và lịch lưu giữ Ngày 5, đồng thời hoàn tất và ký đầy đủ gói bằng chứng `CAP_3` mà Hội đồng Ngày 9 yêu cầu (`EV-AIIA`, `EV-DPIA` riêng cho `A10`, `EV-DS`, `EV-KD` độc lập trên dữ liệu Việt Nam và Ba Lan nếu mở rộng, `EV-MC`, `EV-GS` với ngưỡng `PSI <= 0.20` theo `Y3`, `EV-CN` theo `Y4`, `EV-PC`); (3) đảm bảo 100% quyết định từ chối có nhân viên tuyển dụng ký duyệt cuối, gửi thông báo lý do công việc và xử lý khiếu nại/thi lại trong 05 ngày làm việc (`Y2`).

## 10. Tóm tắt cho ứng viên

Khi bạn nộp hồ sơ đăng ký làm tài xế tại CaseCo, công cụ hỗ trợ DriverFast phiên bản thử nghiệm chỉ xem xét ba thông tin gắn trực tiếp với công việc gồm kết quả bài kiểm tra kỹ năng lái xe và luật giao thông, số lần vi phạm giao thông trong ba năm gần nhất và loại phương tiện bạn đăng ký chạy (xe máy hoặc ô tô). Hệ thống không chấm điểm dựa trên giới tính, độ tuổi, tình trạng hôn nhân, khu vực cư trú hay loại điện thoại của bạn; các thông tin nhân khẩu học nếu có chỉ được giữ tách biệt để bộ phận kiểm định rà soát sự bình đẳng giữa các nhóm ứng viên. Công cụ này không tự động loại hồ sơ của bất kỳ ai: mọi gợi ý đều được nhân viên tuyển dụng trực tiếp xem xét và con người luôn là người đưa ra quyết định cuối cùng. Nếu hồ sơ chưa đạt yêu cầu, bạn sẽ được thông báo rõ lý do liên quan đến công việc, có thể ôn luyện để đăng ký thi lại bài kiểm tra lái xe, và luôn có quyền liên hệ bộ phận tuyển dụng để phản hồi, yêu cầu xem xét lại hoặc khiếu nại đính chính nếu thông tin vi phạm giao thông bị ghi nhận chưa chính xác.
