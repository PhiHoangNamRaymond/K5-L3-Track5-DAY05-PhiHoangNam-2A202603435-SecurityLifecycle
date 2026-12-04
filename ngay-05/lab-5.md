# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Bài cá nhân

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat

| Lần chạy | Bộ nhận diện | Precision | Recall | F1 | Ghi nhận |
|---|---|---:|---:|---:|---|
| Khởi đầu (tái chạy cấu hình gốc) | EMAIL, SDT đơn giản | 1,00 | 0,14 | 0,25 | 12 đúng, 0 báo nhầm, 72 bỏ sót. Đây là phép tái chạy, không phải log đã lưu từ đầu giờ. |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1,00 | 1,00 | 1,00 | 84 đúng, không báo nhầm/bỏ sót trên tập dev. |

Tám loại hiện đạt precision, recall, F1 bằng 1,00 trên 60 tin dev; đây chỉ là tập dev, không bảo đảm kết quả tập kiểm. Bộ nhận diện khó nhất là STK: độ dài có thể trùng CCCD và mã khiếu nại; cần ngữ cảnh phía trước và xử lý chồng lấn. Không cố ý chấp nhận báo nhầm nào trong lần chạy dev này. Regex do trợ lý AI đề xuất, sau đó đối chiếu từng lỗi trên tập dev và chỉnh ranh giới số, ngữ cảnh và phép kiểm tra Luhn. Tập kiểm có 180 tin, script phát hiện 217 vị trí; tập này không có nhãn nên chưa thể tính F1.

## Chặng 2 · Che theo người nhận

Người nhận dự kiến: nhà khoa học dữ liệu nội bộ cần nối chat với chuyến đi theo khách.

| Loại | Toán tử | Lý do |
|---|---|---|
| EMAIL | `thay:<EMAIL>` | Không cần địa chỉ thư thật để phân tích. |
| SDT | `token` | Token ổn định giúp nối bảng mà không hiện số gốc. |
| CCCD | `thay:<CCCD>` | Không cần số định danh thật. |
| BIEN_SO | `thay:<BIEN_SO>` | Không cần biển số thật trong bản phân tích này. |
| STK | `thay:<STK>` | Không cần số tài khoản thật. |
| THE | `thay:<THE>` | Không cần số thẻ thật. |
| HO_TEN | `thay:<HO_TEN>` | Che tên cá nhân trong bản phân tích. |
| DIA_CHI | `thay:<DIA_CHI>` | Che địa chỉ trong bản phân tích. |

`thay` dùng cùng một nhãn cho mọi giá trị nên không nối được các bản ghi cùng khách. Khóa `CASECO_KHOA_TOKEN` cần do bộ phận quản lý bí mật tách khỏi người nhận dữ liệu giữ; lần chạy lab hiện dùng khóa mẫu. Tổng đài viên chỉ nên thấy số thật khi có ticket hỗ trợ hợp lệ, đang trong ca và đúng mục đích gọi lại khách. Bản `ket-qua/chat_kiem_da_che.csv` không được dán vào trợ lý AI công cộng: vẫn có token liên kết và chưa có đánh giá thủ công rằng mọi dữ liệu cá nhân đã được che.

## Chặng 3 · Ma trận truy cập

Kết quả của `kiem_truy_cap.py` sau khi điền ma trận:

| Yêu cầu | Kết quả máy in | Đánh giá |
|---|---|---|
| Y01 | CẤP | Phù hợp với ticket, trong ca và mục đích gọi lại. |
| Y02 | TỪ CHỐI | Tổng đài không cần CCCD tài xế để gọi khách. |
| Y03 | CẤP | Chỉ cấp số liệu tổng hợp để huấn luyện giá. |
| Y04 | TỪ CHỐI | Lịch sử vị trí Hạn chế và mục đích nối bảng chưa được duyệt. |
| Y05 | TỪ CHỐI | Ma trận theo lớp không tách được email và cờ đồng ý; cần quyền theo trường và kiểm tra đồng ý trước khi triển khai gửi tin. |
| Y06 | CẤP | Chỉ số liệu tổng hợp về điểm kinh doanh. |
| Y07 | CẤP | Chỉ hai trường hồ sơ đã nêu, có ticket, trong ca và đúng mục đích duyệt hồ sơ; cần kiểm tra phạm vi từng tài xế ở hệ thống thật. |
| Y08 | TỪ CHỐI | Ngoài ca, không có ticket, dữ liệu sức khỏe Hạn chế. |
| Y09 | TỪ CHỐI | Ngoài ca, nội dung chat Hạn chế. |
| Y10 | CẤP | Chỉ số liệu doanh thu tổng hợp. |

Tách nhiệm vụ: người duyệt quyền xem hồ sơ Hạn chế không đồng thời là người tự cấp quyền cho mình; mọi lượt xem cần có ticket, nhật ký và rà quyền định kỳ. Ma trận có danh sách trường cho vai trò vận hành tài xế, nhưng chưa kiểm soát bản ghi của từng tài xế hoặc phê duyệt của owner trong script.

## Chặng 4 · Lịch lưu giữ

Chạy `kiem_luu_giu.py` với ngày mô phỏng 2026-12-03:

| Việc | Tổng số dòng |
|---|---:|
| GIỮ | 98.935.000 |
| XOA | 223.124.000 |
| AN_DANH | 0 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

`du_lieu_gsht` có sàn 12 tháng và `hinh_anh_lai_xe` có sàn 3 tháng theo Điều 12 Thông tư 71/2024/TT-BCA đối với đơn vị cung cấp dịch vụ; Điều 11 cũng đặt các mức này cho đơn vị kinh doanh vận tải thuộc phạm vi điều chỉnh. `chuyen_di` hiện đặt 36 tháng; khoản 6 Điều 7 Nghị định 158/2024/NĐ-CP yêu cầu đơn vị kinh doanh vận tải hành khách theo hợp đồng lưu hợp đồng vận chuyển kèm danh sách hành khách tối thiểu 3 năm, nhưng chưa xác nhận CaseCo và `chuyen_di` thuộc đúng phạm vi này. `diem_gps_tho` là GPS từ ứng dụng tài xế, không phải dữ liệu của thiết bị GSHT nêu trên. Chứng từ thanh toán dùng ghi sổ đặt 120 tháng theo Điều 13 Nghị định 174/2016/NĐ-CP.

Câu hỏi cần gửi Pháp chế: Với mô hình đặt xe giả lập này, dữ liệu `chuyen_di` phải lưu theo văn bản, điều khoản và mốc bắt đầu nào; thời hạn 36 tháng có đủ không? Cũng cần xác nhận thời hạn chính sách của ảnh CCCD, ảnh khuôn mặt, chat, ghi âm, GPS app và log đăng nhập. Script tính từ cuối năm tạo dữ liệu; thực tế cần kiểm tra mốc tính theo từng nghĩa vụ.

Ba tập năm 2022 (`chat_ho_tro`, `ghi_am_tong_dai`, `du_lieu_gsht`) hết hạn nhưng vẫn được giữ do vụ kiện. Lệnh giữ chỉ được Pháp chế hoặc người được ủy quyền có hồ sơ gỡ sau khi vụ việc kết thúc. Owner nghiệp vụ ký quyết định xóa sau khi Pháp chế xác nhận không còn giữ; IT thực thi và lưu biên bản xóa, phạm vi, thời điểm, người duyệt và log kiểm chứng trong kho bằng chứng có kiểm soát truy cập.

**Kết luận:** Bài lab đã có bảng phân loại, sáu bộ nhận diện bắt buộc, chính sách che, ma trận quyền và lịch lưu giữ chạy được. Trước khi dùng bản đã che để chia sẻ hoặc ra lệnh xóa thật, cần kiểm tra thủ công bản đã che, kiểm soát quyền đến từng bản ghi và xác nhận các căn cứ lưu giữ còn ghi là giả định.

## Sáu tình huống chọn kỹ thuật bảo vệ

| Tình huống | Kỹ thuật đề xuất | Lý do |
|---|---|---|
| Lưu dữ liệu Mật trong kho | Mã hóa khi lưu | Giảm lộ dữ liệu nếu mất bản sao ổ đĩa. |
| Truyền hồ sơ tài xế | Mã hóa kênh truyền | Bảo vệ trên đường truyền; đầu nhận vẫn phải có quyền. |
| Tổng đài xem số khi gọi lại | Che động, chỉ mở đầy đủ khi có ticket trong ca | Giảm số người thấy giá trị gốc. |
| Nhà khoa học dữ liệu nối chat và chuyến | Token hóa số điện thoại | Giữ khả năng nối mà không lộ số; khóa do custodian giữ. |
| Cung cấp bản thử nghiệm cho bên phân tích | Che tĩnh các định danh | Bản xuất không chứa định danh trực tiếp. |
| Công bố báo cáo xu hướng | Tổng hợp rồi đánh giá ẩn danh | Chỉ công bố khi không còn khả năng nhận diện qua nhóm nhỏ hoặc kết hợp nguồn khác. |

Mã hóa không thay thế kiểm soát quyền: người có khóa vẫn đọc được dữ liệu gốc. Giả danh bằng token vẫn có thể liên kết trở lại chủ thể, nên không coi là ẩn danh.
