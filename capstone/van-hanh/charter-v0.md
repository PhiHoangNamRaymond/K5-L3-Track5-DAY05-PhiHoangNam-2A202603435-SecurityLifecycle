# Charter quản trị dữ liệu CaseCo · v0 · Bài cá nhân

Tổng hợp từ bài Ngày 2 (nhóm 7), bài Ngày 3 của bạn trong nhóm ABCXYZ, bài Ngày 4 của Phi Hoàng Nam và Lab 5 hiện tại. TEAM.md và lab-catalog.md của repo Ngày 3 ghi PhiHoangNamRaymond phụ trách thuật ngữ, hợp đồng và tổng hợp. Glossary vẫn gắn nhãn AI chưa duyệt; catalog hiện có owner nháp nhưng mô tả vẫn chờ duyệt.

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

RACI dưới đây chép từ `ngay-02/lab-hoi-dong.md` của repo Ngày 2. Mỗi quyết định có một người chịu trách nhiệm cuối cùng (A).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C |  | R |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I |  | A | C | R |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | C | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | C | R | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C |  |  |  | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Glossary & catalog

Nguồn: repo Ngày 3 của bạn trong nhóm ABCXYZ, gồm `capstone/thuat-ngu.md`, `capstone/catalog/hop-dong-chuyen-di.md`, `capstone/catalog/README.md` và `TEAM.md`. Baseline catalog tại ngày 2026-12-02 là 0/11 dòng đủ owner, mô tả đã duyệt và nhãn dữ liệu cá nhân. Đây là baseline ngày 2026-12-02. Bản nháp ngày 2026-12-04 có owner 11/11 và nhãn dữ liệu cá nhân 11/11, nhưng mô tả đã duyệt vẫn 0/11 nên độ phủ đủ cả ba vẫn 0/11. Bằng chứng gói tại `capstone/bang-chung-ngay-2-4/`.

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu; steward giữ nội dung hằng ngày, Data Engineering vận hành công cụ. Đây là phân vai đề xuất, cần khớp RACI Ngày 2 trước duyệt.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): ngày 2026-12-02, owner 0/11, mô tả đã duyệt 0/11, dữ liệu cá nhân 3/11, đủ cả ba 0/11 = 0%. Đo bằng labkit trước chỉnh sửa; không tăng số phủ do mới bổ sung glossary hoặc hợp đồng.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, đủ cả ba 11/11 bộ dữ liệu trong phạm vi lab; 100% mô tả trong 11 dòng được steward đối chiếu schema và owner xác nhận, ghi ngày và bằng chứng duyệt. Kiểm lại toàn bộ 11 dòng mỗi tháng, mục tiêu 0 mô tả sai đơn vị, sai kỳ hoặc sai nguồn.
- Quy tắc mô tả do AI viết: luôn gắn [AI, chưa duyệt]; không tính vào độ phủ đã duyệt. Steward đối chiếu schema, SQL và ngoại lệ, owner chấp thuận trước khi bỏ nhãn; lưu dấu duyệt trong commit hoặc issue. Không đưa giá trị dữ liệu cá nhân vào prompt; AI chỉ đề xuất vai trò, người có trách nhiệm quyết định.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward soạn bản nháp; owner và bên dùng phản biện; thuật ngữ dùng một khối do trưởng khối ký, dùng nhiều khối do Chủ tịch hội đồng dữ liệu ký. Trạng thái: nháp → chờ duyệt → đã duyệt → ngừng dùng. Lưu sự kiện, cửa sổ thời gian, nguồn, ngoại lệ, phiên bản, ngày hiệu lực và người ký; thay đổi làm đổi số phải báo bên dùng trước 14 ngày, giữ lịch sử phiên bản.
- Nhịp rà lại catalog và glossary: rà hằng tuần trong lab, sau đó mỗi tháng; rà ngay khi schema, đơn vị, logic SQL hoặc owner đổi. Steward mở đợt rà; owner xác nhận kết quả và Data Engineering cập nhật công cụ. Trước mỗi lần nộp chạy labkit đúng mốc.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền chữ cho đủ ô, tự bỏ nhãn AI hoặc bỏ dòng khó khỏi mẫu để tăng tỷ lệ. Giữ mẫu số 11, kiểm bằng chứng duyệt và đối chiếu toàn bộ dòng với nguồn; báo riêng độ phủ, số nháp AI và số sai ngữ nghĩa. Labkit kiểm hình thức; owner chịu trách nhiệm chất lượng nội dung.

## Lineage và chất lượng dữ liệu

Nguồn: repo Ngày 4 của Phi Hoàng Nam. Các số liệu và SLA dưới đây giữ đúng trạng thái đề xuất/chưa duyệt của bản gốc.

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Vận hành
- CDE trọng yếu và số quy tắc: gia_cuoc_vnd 3, trang_thai 2, tai_xe_id 2, kenh 1, so_tien 2, don_vi 1; bổ trợ chuyen_id 1, ket_thuc_luc 3, ghi_nhan_luc 2, dat_luc 1 (18 tổng cộng).
- Mức sự cố 1/2/3 và SLA khoanh vùng: 8/24/80 giờ làm việc tương ứng 1/3/10 ngày làm việc với 8 giờ/ngày; đồng hồ dừng ngoài giờ làm việc. Bản đề xuất, chưa phê duyệt. Xem `capstone/bang-chung-ngay-2-4/ngay-04/sla.csv`.
- Chặn mọi quy tắc trừ DQ-R02/R06/R12 chỉ cảnh báo vì ngưỡng/mẫu quan sát cần đối soát. Chặn bảo vệ doanh thu và thưởng, không xóa bản ghi nguồn.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: `capstone/bang-chung-ngay-2-4/ngay-04/lineage-cot.md`; đổi VND sang nghìn VND vẫn cùng kiểu integer.
- Hợp đồng với bên cung cấp: 14 ngày báo trước thay đổi kiểu, đơn vị, miền trạng thái; xem `capstone/chat-luong/hop-dong-chat-luong.md`.
- Chi phí 1-10-100 CaseCo: giả định 10.000 VND kiểm một lô ở nguồn, 100.000 VND đối soát lại trong kho, 1.000.000 VND xử lý chốt thưởng sai; là ước lượng minh họa, không phải chi phí thực tế đã đo.
- Nháp AI được duyệt: Codex ghi nguồn; owner xác nhận ngưỡng/ý nghĩa và nhóm đối chiếu bằng chứng SQL trước áp dụng. Skill incident không đóng sự cố khi chưa đủ dữ kiện. Chưa ghi nhận phê duyệt ở lần hoàn thiện này.
- Nhịp rà: chạy mỗi ngày 06:00 và trước bước 4 thứ Hai 07:00; rà ngưỡng mỗi tuần, kiểm thử hồi quy khi nguồn đổi hợp đồng.

## Phân loại, truy cập và vòng đời

- Bốn lớp CaseCo: Công khai được công bố; Nội bộ chỉ nhân sự có nhu cầu công việc; Mật giới hạn vai trò và mục đích; Hạn chế chỉ quyền được phê duyệt cho từng trường và trường hợp. Mọi lớp đều cần kiểm soát lưu, truyền, chia sẻ; dữ liệu cá nhân chưa được ẩn danh không dán vào AI công cộng.
- Lớp nội bộ là phân loại vận hành, còn `co_ban`/`nhay_cam` là phân loại pháp lý theo Nghị định 356/2025/NĐ-CP. Chúng không thay thế nhau. Dữ liệu quan trọng/cốt lõi theo Luật Dữ liệu cần đánh giá riêng, chưa kết luận trong Lab 5.
- Owner nghiệp vụ đề xuất lớp cho trường mới, DPO/Pháp chế rà dữ liệu cá nhân, hội đồng dữ liệu duyệt ngoại lệ. Mốc phê duyệt cụ thể chưa được thống nhất.
- Ma trận `ngay-05/ma-tran-truy-cap.csv` kết hợp RBAC theo vai trò/lớp với ABAC theo ticket, ca và mục đích. Mặc định từ chối. Script hỗ trợ danh sách trường cho phép trên từng dòng ma trận; chưa kiểm soát từng chủ thể/bản ghi hoặc phiếu phê duyệt của owner.
- Quyền Hạn chế cần owner nghiệp vụ và DPO phê duyệt trên ticket; nhịp rà quyền đề xuất mỗi quý, chưa được phê duyệt.
- Công khai: lưu theo chính sách công bố; Nội bộ: mã hóa truyền/lưu và tổng hợp khi phân tích; Mật: mã hóa, che hoặc token khi hiển thị/phân tích; Hạn chế: mã hóa, giới hạn trường và truy cập có log, chỉ xuất bản đã giảm thiểu/ẩn danh đúng cách.
- Khóa token và khóa mã hóa phải do custodian an ninh giữ trong kho bí mật, tách khỏi người nhận dữ liệu; lần lab dùng khóa token mẫu, không phải cấu hình vận hành. Bộ nhận diện hiện có thêm HO_TEN và DIA_CHI nhưng bản xuất vẫn cần kiểm tra thủ công trước khi chia sẻ.
- Lịch `ngay-05/lich-luu-giu.csv` có 10 tập. Owner nghiệp vụ ký lệnh xóa sau rà của Pháp chế; IT thực thi, lưu biên bản và log kiểm chứng trong kho bằng chứng có kiểm soát. Pháp chế đặt/gỡ giữ pháp lý bằng hồ sơ có thẩm quyền. Script ngày 2026-12-03 giữ pháp lý 1.989.000 dòng.
- Câu hỏi cần chuyển Pháp chế, chưa có bằng chứng đã gửi: với `chuyen_di`, văn bản/điều khoản nào quy định thời hạn và mốc bắt đầu; 36 tháng giả định có đủ không?

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
