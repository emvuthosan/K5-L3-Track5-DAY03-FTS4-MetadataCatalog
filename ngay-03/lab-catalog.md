# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** 
**Ngày:** 

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | |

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
| Thuật ngữ đủ ba thành phần | | |
| Người duyệt đúng tầng | | |
| Catalog có owner nghiệp vụ | | |
| Lineage và lỗi | | |
| Hợp đồng kiểm tra được | | |
| Tổng | 0/100 | |
