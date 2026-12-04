# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Các mô tả và owner dưới đây do AI đề xuất từ SQL và tài liệu hiện có, chờ steward đối chiếu và owner duyệt. Độ phủ mô tả đã duyệt vẫn là 0/11 cho tới khi có bằng chứng duyệt.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng `[AI, chưa duyệt]`. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung | [AI, chưa duyệt] Sự kiện đặt, nhận, hủy và kết thúc chuyến từ ứng dụng. | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id; loai; luc | Ứng dụng đặt xe |
| chuyen_di | [AI, chưa duyệt] Một dòng mỗi chuyến, gồm trạng thái, thời điểm, kênh và giá cước. | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id; trang_thai; tai_xe_id; gia_cuoc_vnd | Ứng dụng đặt xe |
| thanh_toan | [AI, chưa duyệt] Giao dịch thanh toán gắn chuyến, số tiền, đơn vị và trạng thái. | Trưởng khối Tài chính | Steward dữ liệu thanh toán | Trưởng Data Engineering | Có | thanh_toan_id; chuyen_id; so_tien; don_vi | Hệ thống thanh toán |
| stg_chuyen_di | [AI, chưa duyệt] Chuyến có trạng thái hoàn thành được chọn từ chuyen_di. | Trưởng khối Vận hành | Steward dữ liệu chuyến đi | Trưởng Data Engineering | Có | chuyen_id; ket_thuc_luc; gia_cuoc_vnd | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan | [AI, chưa duyệt] Thanh toán thành công được chọn từ thanh_toan. | Trưởng khối Tài chính | Steward dữ liệu thanh toán | Trưởng Data Engineering | Có | thanh_toan_id; chuyen_id; so_tien; don_vi | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh | [AI, chưa duyệt] Tổng số chuyến và tiền thanh toán theo ngày, kênh; SQL hiện chưa chuẩn hóa don_vi. | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | ngay; kenh; doanh_thu_vnd; so_chuyen | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu | [AI, chưa duyệt] Tổng số chuyến và doanh thu theo tuần, kênh cùng tỷ lệ thay đổi. | Trưởng khối Tài chính | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | tuan_bat_dau; kenh; doanh_thu_vnd; thay_doi_pct | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach | [AI, chưa duyệt] Tỷ trọng ngân sách theo doanh thu tuần mới nhất của từng kênh. | Trưởng Marketing | Steward dữ liệu doanh thu | Trưởng Data Engineering | Không | tuan_bat_dau; kenh; ty_le_ngan_sach_pct | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | [AI, chưa duyệt] Hồ sơ tài xế tự đăng ký trong ứng dụng, có thể có bản ghi trùng. | Trưởng khối Vận hành | Steward dữ liệu tài xế | Trưởng Data Engineering | Có | tai_xe_id; sdt; bien_so | Ứng dụng tài xế |
| tai_xe_ho_so | [AI, chưa duyệt] Hồ sơ giấy tờ và xác minh danh tính tài xế. | Trưởng khối Vận hành | Steward dữ liệu tài xế | Trưởng Data Engineering | Có | tai_xe_id; ho_ten; bien_so | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | [AI, chưa duyệt] Thông tin tài khoản nhận thanh toán của tài xế. | Trưởng khối Tài chính | Steward dữ liệu thanh toán | Trưởng Data Engineering | Có | tai_xe_id; tai_khoan_nhan_tien | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.
