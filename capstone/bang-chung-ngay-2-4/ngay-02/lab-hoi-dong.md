# Ngày 2 · Lab 2 · Phiên hội đồng dữ liệu

Nhóm 7 · ngày 2026-12-01 · ví dụ hư cấu ở CaseCo, hồ sơ đề xuất MKT-07.

## Phân vai

| Vai | Người giữ vai |
| --- | --- |
| Chủ tịch hội đồng (trưởng văn phòng governance) | tqhungdl |
| Trưởng Marketing | double-n-021 |
| Trưởng khối Vận hành (owner dữ liệu chuyến đi) | chesschillchill |
| Steward dữ liệu chuyến đi | kite1143 |
| DPO (nhân sự bảo vệ dữ liệu cá nhân) | SonVinUni |
| Trưởng Data Engineering (custodian) | PhiHoangNamRaymond |
| Quan sát viên | anhphongtrng |

## Ghi chép phiên họp

- **Chủ tịch** (mở phiên, đọc nghị trình và quy chế): Mỗi quyết định chỉ được 1 người ký, phải xong cả 2
- **Trưởng Marketing** (trình bày hai phần của đề xuất): Dữ liệu trong công ty: gửi sms khuyến mãi, dữ liệu bao gồm điểm đón, điểm trả, giờ đi, sđt
Bên ngoài: gửi thông tin khách đi 2 lần mỗi tháng, dữ liệu bao gồm tên, sđt, ngày đón
Mục tiêu: tăng doanh thu
- **Steward** (dữ liệu có dùng được không): Dữ liệu có vấn đề về chất lượng.
Không đề xuất xuất bản dữ liệu thô
- **DPO** (căn cứ pháp lý cho từng phần): Đề nghị Marketing làm rõ mục đích, hành khách có đồng ý chưa. Đề nghị Steward và DE xác nhận nguồn dữ liệu.
  Đề xuất gửi tên, sđt, ngày đón đi sân bay cho đối tác, đề nghị làm rõ khoản tiền được trả để đổi lấy dữ liệu, đề nghị kiểm tra hồ sơ đánh giá.
- **Data Engineering** (phương án kỹ thuật): Có luồng SMS tự động định kỳ chưa, có lọc tách người từ chối nhận chưa, có log gửi định kỳ để kiểm tra tuân thủ và đối chiếu mục tiêu tăng 10% chuyến lặp lại quý I/2027 không.
Gửi ra ngoài cho đối tác có cần rõ kênh truyền API chưa hay nhập file thủ công, giới hạn trường định danh, cơ chế thu hồi xóa cùng log khi đối tác đã nhận các yêu cầu.
- **Owner (trưởng khối Vận hành)** (ý kiến của owner): Đồng ý và sẵn sàng ký, cho phép khách có lựa chọn nhận khuyến mãi hay không.
Theo quyết định của hội đồng dữ liệu, không đồng ý ký thay.
- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): Mục A: Trưởng khối vận hành đồng ý ký
Mục B: chủ tịch muốn DPO ký, DPO không đồng ý ký, vi phạm pháp luật
- **Chủ tịch chốt:** Phần A chấp thuận có điều kiện do Trưởng khối Vận hành ký và chịu trách nhiệm; Phần B từ chối do đưa dữ liệu ra ngoài kèm khoản trả 15.000 đồng/khách vi phạm khoản 6 Điều 7 Luật 91/2025/QH15 về cấm mua, bán dữ liệu cá nhân.

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C |  | R |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I |  | A | C | R |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | C | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | C | R | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C |  |  |  | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 2 |  |
| Mỗi quyết định một người ký | 2 |  |
| Căn cứ pháp lý cho Phần B | 2 |  |
| Điều kiện cho Phần A | 2 |  |
| RACI 5 quyết định | 2 |  |
| Tổng | 10/10 | |
