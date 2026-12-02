# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** FTS4
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | @bngcVu (Role A: thuật ngữ, charter), @LETHESHIYING (Role B: catalog, hợp đồng dữ liệu) |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | @emvuthosan (Role C: pipeline, tìm lỗi, lineage vẽ tay), @kienHD03 (Role D: lineage tự động, quan sát viên & tích hợp) |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có 2 kênh: `doanh_nghiep` giảm 18,4% ở tuần 2026-11-16 (24.801.000đ so với 30.393.000đ tuần trước), và `doi_tac` giảm 18,9% ở tuần cuối tháng 11, 2026-11-23 (34.519.025đ so với 42.556.000đ tuần trước). Nguồn: `du-lieu/ket-qua/dashboard_doanh_thu.csv`, chạy từ `scripts/chay_pipeline.py`.
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - 4 bảng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach` (kết quả `python3 scripts/lineage.py --tac-dong thanh_toan`).
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - Mức giảm 18,9% của `doi_tac` là **lỗi dữ liệu**: cột `don_vi` trong `du-lieu/raw/thanh_toan.csv` có 67 dòng ghi `nghin_VND` thay vì `VND`, toàn bộ rơi vào 23–29/11/2026 và toàn bộ thuộc kênh `doi_tac` (đối chiếu qua `chuyen_di.kenh`). Pipeline cộng thẳng `so_tien` mà không đổi đơn vị, nên doanh thu tuần đó bị thiếu 9.015.975đ (9.025đ tính sai thành ~9.025.000đ nếu nhân 1000 cho đúng đơn vị). Nếu cộng lại đúng đơn vị, doanh thu `doi_tac` tuần đó là 43.535.000đ — **tăng** 2,3% so với tuần trước, không phải giảm. Mức giảm 18,4% của `doanh_nghiep` là **dao động thật**: không có dòng `nghin_VND` nào trong các thanh toán của kênh này (717 dòng đều `VND`), tỷ lệ thất bại thanh toán bình thường (14/717).
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - 5.083 = Định nghĩa A: tài xế bấm kết thúc chuyến (bảng `chuyen_di`), 2/11–29/11/2026. 4.894 = Định nghĩa B: thanh toán thành công, trừ hoàn tiền trong 7 ngày (bảng `thanh_toan`). 5.247 = Định nghĩa C: lượt đặt không bị hủy trong 2 phút đầu (nhật ký `su_kien_ung_dung`). Nguồn: output `du-lieu/sql/phan-tich/` khi chạy `scripts/chay_pipeline.py`.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Cả *Chuyến hoàn thành* và *Doanh thu theo kênh* (cùng 10 thuật ngữ mở rộng trong `capstone/thuat-ngu.md`) đều nêu rõ sự kiện kích hoạt, mốc và khoảng thời gian theo giờ Việt Nam, hệ thống nguồn và trường hợp không tính, khớp SQL pipeline. |
| Người duyệt đúng tầng | 20 | Thuật ngữ dùng chung nhiều khối đều ghi một chức danh cụ thể đúng thẩm quyền (`Giám đốc Dữ liệu (CDO)`), không ghi "hội đồng" hay "ban lãnh đạo", khớp luồng duyệt trong `capstone/van-hanh/charter-v0.md`. |
| Catalog có owner nghiệp vụ | 20 | Đủ 11/11 dòng trong `capstone/catalog/README.md` có owner là chức danh nghiệp vụ (`Giám đốc vận hành`, `Giám đốc tài chính`, `Giám đốc marketing`), tách bạch với steward và custodian (`Data Engineering`, `IT`, `Nhóm Phân tích kinh doanh`), cột dữ liệu cá nhân ghi rõ `Có`/`Không` và đủ CDE. |
| Lineage và lỗi | 20 | Sơ đồ trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md` đủ 7 cạnh thật (gồm cạnh ngoài SQL `su_kien_ung_dung --> chuyen_di`), mọi bảng đều có trong catalog; phân biệt đúng lỗi dữ liệu ở `doi_tac` (−18,9% do 67 dòng `don_vi = nghin_VND` trong `thanh_toan.csv` chưa quy đổi ở `doanh_thu_theo_kenh`, sửa lại là 43.535.000đ, +2,3%) với dao động thật ở `doanh_nghiep` (−18,4%, toàn bộ 717 dòng `VND`); khớp 3 định nghĩa 5.083 / 4.894 / 5.247. |
| Hợp đồng kiểm tra được | 20 | `capstone/catalog/hop-dong-chuyen-di.md` ghi rõ đơn vị tiền `VND` cho `gia_cuoc_vnd`, 3 ngưỡng chất lượng là con số kiểm được (`99,5%`, `99,5%`, `100%`) kèm cách đo, báo trước `14` ngày khi đổi cấu trúc, người duyệt `Giám đốc vận hành` và đủ 4 bên dùng. |
| Tổng | 100/100 | Hoàn thành đủ 5/5 tiêu chí theo `RUBRIC.md` và vượt qua kiểm tra hình thức `python -m labkit`. |
