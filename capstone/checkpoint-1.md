# Checkpoint 1 · Data Governance Charter · Bài cá nhân

## Bằng chứng và tự đánh giá

| Phần | Bằng chứng | Tự đánh giá |
|---|---|---|
| Vai trò và RACI Ngày 2 | `capstone/bang-chung-ngay-2-4/ngay-02/lab-hoi-dong.md` | Có RACI 5 quyết định, mỗi dòng một A; nguồn là bài nhóm 7 có cá nhân tham gia. |
| Glossary và catalog Ngày 3 | `capstone/bang-chung-ngay-2-4/ngay-03/thuat-ngu.md`; `capstone/bang-chung-ngay-2-4/ngay-03/catalog.md`; `capstone/bang-chung-ngay-2-4/ngay-03/lineage.md`; `capstone/bang-chung-ngay-2-4/ngay-03/hop-dong-chuyen-di.md` | Đây là bài Ngày 3 của tôi trong nhóm ABCXYZ: TEAM.md ghi phần glossary và hợp đồng do PhiHoangNamRaymond phụ trách; catalog hiện có owner nháp 11/11 và nhãn dữ liệu cá nhân 11/11 nhưng mô tả đã duyệt 0/11. |
| Quy tắc, SLA, lineage Ngày 4 | `capstone/bang-chung-ngay-2-4/ngay-04/quy-tac-cde.md`; `capstone/bang-chung-ngay-2-4/ngay-04/sla.csv`; `capstone/bang-chung-ngay-2-4/ngay-04/lineage-cot.md` | Có quy tắc và lineage, SLA còn là đề xuất chưa duyệt. |
| Phân loại Ngày 5 | `ngay-05/phan-loai-truong.csv` | Đủ 20 trường; owner giá cước đã đồng bộ Ngày 2/4. |
| Ma trận Ngày 5 | `ngay-05/ma-tran-truy-cap.csv` | Đủ 4 vai trò × 4 lớp; Y07 được cấp cho đúng hai trường Hạn chế với ticket, trong ca và mục đích duyệt hồ sơ. |
| Lưu giữ Ngày 5 | `ngay-05/lich-luu-giu.csv` | Đủ 10 tập; thời hạn giả định còn cần Pháp chế xác nhận. |

## Soát chéo owner

| CDE | RACI Ngày 2 | Catalog Ngày 3 | owners.md Ngày 4 | Phân loại Ngày 5 | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành | Trưởng khối Vận hành (owner bảng chuyen_di, nháp) | Trưởng khối Vận hành | Trưởng khối Vận hành | Khớp; chờ owner duyệt catalog. |
| trang_thai | Trưởng khối Vận hành theo owner bảng chuyến đi | Trưởng khối Vận hành (nháp) | Trưởng khối Vận hành | Không thuộc danh mục 20 trường Ngày 5 | Khớp các nguồn áp dụng; chờ duyệt catalog. |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành theo owner bảng chuyến đi | Trưởng khối Vận hành (chuyen_di và tai_xe_ho_so, nháp) | Trưởng khối Vận hành | Hồ sơ tài xế: Trưởng khối Vận hành; tài khoản ngân hàng có owner Tài chính riêng | Khớp cho hồ sơ; tài khoản ngân hàng là CDE thanh toán riêng. |

## Điểm yếu nhất

Catalog Ngày 3 trong bài nhóm của tôi đã có owner nháp 11/11 nhưng mô tả đã duyệt vẫn 0/11. Steward cần đối chiếu 11 dòng với nguồn, owner nghiệp vụ duyệt và lưu bằng chứng trước khi tính độ phủ; sau đó soát lại toàn bộ CDE. Ma trận Ngày 5 đã giới hạn quyền Hạn chế theo trường; còn cần kiểm soát phạm vi từng tài xế trong hệ thống vận hành.
