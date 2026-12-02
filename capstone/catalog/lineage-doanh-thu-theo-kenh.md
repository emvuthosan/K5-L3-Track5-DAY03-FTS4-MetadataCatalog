# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng (kết quả `python3 scripts/lineage.py --tac-dong thanh_toan`): `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng Marketing (dùng `phan_bo_ngan_sach` để chia ngân sách), Trưởng nhóm Phân tích kinh doanh, Trưởng khối Tài chính.

## Kết quả của mảng kỹ thuật

- Chạy `tao_du_lieu.py` → `chay_pipeline.py` → `lineage.py --tac-dong thanh_toan` (xem `ngay-03/lab-catalog.md` mục Câu hỏi kỹ thuật để có số liệu đầy đủ).
- Hai kênh có một tuần giảm khoảng 18%: `doanh_nghiep` (−18,4%, tuần 2026-11-16) và `doi_tac` (−18,9%, tuần cuối tháng 11 2026-11-23).
- Mức giảm của `doi_tac` là **lỗi dữ liệu**: 67 dòng trong `thanh_toan.csv` ghi `don_vi = nghin_VND` (toàn bộ thuộc kênh `doi_tac`, 23–29/11/2026) nhưng pipeline cộng `so_tien` như thể là VND, làm thiếu 9.015.975đ doanh thu tuần đó. Nếu sửa đơn vị, doanh thu tuần đó là 43.535.000đ, tức **tăng** 2,3% so với tuần trước, không phải giảm.
- Mức giảm của `doanh_nghiep` là **dao động thật**: không có dòng `don_vi` sai nào trong 717 thanh toán của kênh này.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

-
