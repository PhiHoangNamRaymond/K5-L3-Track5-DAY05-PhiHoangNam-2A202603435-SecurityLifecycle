# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** ABCXYZ
**Ngày:** 02/12/2026

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | PhiHoangNamRaymond (thuật ngữ, hợp đồng); kite1143 (catalog, lineage vẽ tay, golden record) |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | SonVinUni |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Hai kênh: doanh_nghiep tuần 16/11 giảm 18,4% so với tuần trước; doi_tac tuần 23/11 giảm 18,9% theo dashboard hiện tại.
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - stg_thanh_toan → doanh_thu_theo_kenh → dashboard_doanh_thu → phan_bo_ngan_sach. Xem lineage tự động và SQL 02–05.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - doi_tac là lỗi đơn vị: tuần 23/11 có 67 giao dịch `nghin_VND` với tổng số thô 9.025; SQL 03 cộng thẳng `so_tien` vào `doanh_thu_vnd` mà không quy đổi `don_vi`. Nếu nhân 1.000, doanh thu đối tác tuần đó tăng từ 34.519.025 lên 43.535.000 VND. doanh_nghiep giảm 18,4% với số chuyến 205 xuống 172, chưa thấy lỗi đơn vị tương tự; xem là biến động nghiệp vụ trong dữ liệu mô phỏng, cần owner xác nhận.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Truy vấn A đếm chuyến `hoan_thanh` trong `chuyen_di`: 5.083; B đếm giao dịch thanh toán thành công không hoàn trong 7 ngày: 4.894; C đếm lượt đặt không hủy trong 2 phút: 5.247. Ba mẫu số và sự kiện khác nhau, không dùng chung tên chỉ số.

## Phiếu chấm của quan sát viên

> Điểm dưới đây là **tự chấm giả lập do AI**, không phải điểm quan sát viên hoặc điểm chính thức; thay bằng phiếu thật khi có.

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Hai định nghĩa có sự kiện, khoảng thời gian và nguồn; còn nhãn nháp. |
| Người duyệt đúng tầng | 0 | Có chức danh đề xuất nhưng chưa có chữ ký duyệt. |
| Catalog có owner nghiệp vụ | 20 | 11 dòng có owner chức danh; đều là bản nháp. |
| Lineage và lỗi | 10 | Có bằng chứng lỗi đơn vị và biến động; cạnh từ sự kiện app đến chuyến chưa được owner xác nhận. |
| Hợp đồng kiểm tra được | 20 | Có VND, ngưỡng số và báo trước 14 ngày; hợp đồng chưa duyệt. |
| Tổng | 70/100 | Tự chấm giả lập, không phải điểm quan sát viên. |
