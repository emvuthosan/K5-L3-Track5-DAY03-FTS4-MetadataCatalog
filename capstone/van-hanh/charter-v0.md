# Charter quản trị dữ liệu CaseCo · v0 · Nhóm FTS4

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Giám đốc Dữ liệu (CDO). Steward dữ liệu giữ file catalog và glossary hằng ngày; Data Engineering chỉ là custodian của bảng, không đứng tên owner.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 dòng (100%) đủ cả ba, đo ngày 2026-12-02 (owner 11/11, mô tả đã duyệt 11/11, dữ liệu cá nhân 11/11).
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến hết 2027-03-02 (90 ngày kể từ 2026-12-02), giữ độ phủ “đủ cả ba” ở 100% trên mọi bộ dữ liệu có trong catalog, kể cả bộ dữ liệu mới thêm vào trong thời gian đó. Chỉ số chất lượng đi kèm: cộng dồn 3 lần kiểm mẫu hằng tháng (15 dòng), không quá 1 dòng bị bác (owner không xác nhận, hoặc cột dữ liệu cá nhân sai so với cột thực tế), tức tỷ lệ bị bác không quá 10%.
- Quy tắc mô tả do AI viết: mở đầu bằng `[AI, chưa duyệt]`; chỉ được tính là đã có mô tả sau khi steward của bộ dữ liệu đọc, sửa và ký duyệt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward đề xuất (Nháp) → trưởng khối dùng nhiều nhất góp ý (Chờ duyệt) → Giám đốc Dữ liệu (CDO) ký nếu thuật ngữ dùng cho nhiều khối hoặc vào báo cáo cho cơ quan quản lý (Đã duyệt); đổi định nghĩa thì tăng phiên bản và ghi chú số liệu đã công bố theo bản cũ.
- Nhịp rà lại catalog và glossary: mỗi tháng một lần, và ngay khi một định nghĩa hoặc cấu trúc bảng đổi.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: chỉ số "đủ cả ba" có thể được đẩy lên bằng cách (1) ghi owner là chức danh cho có, không ai thật sự nhận trách nhiệm; (2) bỏ nhãn `[AI, chưa duyệt]` mà chưa có steward đọc; (3) ghi “Không” cho cột dữ liệu cá nhân mà không kiểm cột thật. Cách chặn: `python3 -m labkit` không tính dòng còn nhãn `[AI, chưa duyệt]` hay owner là Data Engineering/IT; mỗi tháng người ngoài nhóm steward lấy ngẫu nhiên 5 dòng, đối chiếu owner có xác nhận bằng văn bản và cột dữ liệu cá nhân với cột thực tế của bảng; chỉ số độ phủ luôn được báo cùng một chỉ số chất lượng (tỷ lệ dòng bị bác khi kiểm mẫu).

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
