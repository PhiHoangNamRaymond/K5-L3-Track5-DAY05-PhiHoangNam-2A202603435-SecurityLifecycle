# Lineage · Doanh thu theo kênh

> Bản vẽ tay được dựng lại từ `du-lieu/sql/01_*.sql` đến `05_*.sql` và mô tả nguồn ứng dụng. Các phép biến đổi đã có SQL; quan hệ sự kiện ứng dụng → chuyến đi là giả định nghiệp vụ cần xác nhận.

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
|---|---|---|---|---|
| Nguồn | su_kien_ung_dung | Ghi sự kiện đặt và trạng thái chuyến | Có | Trưởng khối Vận hành |
| Nguồn | chuyen_di | Lưu một dòng mỗi chuyến | Có | Trưởng khối Vận hành |
| Nguồn | thanh_toan | Ghi thanh toán và đơn vị tiền | Có | Trưởng khối Tài chính |
| 1 | stg_chuyen_di | Chỉ chọn `trang_thai = hoan_thanh` | Có | Trưởng khối Vận hành, Trưởng khối Tài chính |
| 2 | stg_thanh_toan | Chỉ chọn `trang_thai = thanh_cong` | Có | Trưởng khối Tài chính |
| 3 | doanh_thu_theo_kenh | JOIN theo `chuyen_id`, cộng `so_tien` theo ngày/kênh | Có | Trưởng khối Tài chính, Trưởng Marketing |
| 4 | dashboard_doanh_thu | Cộng theo tuần và tính phần trăm thay đổi | Có | Trưởng khối Tài chính, Trưởng Marketing |
| 5 | phan_bo_ngan_sach | Chia tỷ trọng theo doanh thu tuần mới nhất | Có | Trưởng Marketing |

## Phân tích tác động

Nếu `thanh_toan` đổi, `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu` và `phan_bo_ngan_sach` bị ảnh hưởng. Báo trước cho Trưởng khối Tài chính, Trưởng khối Vận hành, Trưởng Marketing và Trưởng nhóm Phân tích kinh doanh theo hợp đồng `chuyen_di` và tác động thực tế.

## Kết quả của mảng kỹ thuật

- `03_doanh_thu_theo_kenh.sql` cộng `t.so_tien` vào cột tên `doanh_thu_vnd` nhưng không dùng `t.don_vi`; đổi từ VND sang nghìn VND có thể làm sai số mà kiểu dữ liệu vẫn hợp lệ.
- JOIN theo `chuyen_id` có thể nhân bản chuyến nếu có nhiều thanh toán thành công cho một chuyến; cần kiểm cardinality trước khi tin `COUNT(*)` và `SUM`.

## So với lineage tự động

- Bản vẽ tay có cạnh `su_kien_ung_dung --> chuyen_di` theo luồng nghiệp vụ, trong khi `lineage-tu-dong.md` chỉ suy ra các cạnh được SQL nêu trực tiếp nên không thấy quan hệ này. Cạnh bổ sung cần owner xác nhận trước khi coi là lineage đã duyệt.
