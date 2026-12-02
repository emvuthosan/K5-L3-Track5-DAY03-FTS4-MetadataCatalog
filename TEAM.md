# TEAM · Track 5 · Day 03

- **Tên nhóm:** FTS4
- **Lớp:** K5-L3-Track5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | @VuCaCa |Bùi Ngọc Vũ |2A202603463 | Nghiệp vụ | Role A: Viết thuật ngữ nghiệp vụ (`capstone/thuat-ngu.md`) và quy tắc Glossary trong charter (`capstone/van-hanh/charter-v0.md`) |
| 2 | @LETHESHIYING | LÊ THẾ ANH | 2A202603983 | Nghiệp vụ | Role B: Điền catalog dữ liệu (`capstone/catalog/README.md`) và hợp đồng dữ liệu chuyến đi (`capstone/catalog/hop-dong-chuyen-di.md`) |
| 3 | @emvuthosan | Đào Trường Vũ | 2A202603721 | Kỹ thuật | Role C: Chạy pipeline, truy vết lỗi đơn vị dữ liệu, trả lời 4 câu hỏi kỹ thuật và vẽ lineage doanh thu theo kênh (`capstone/catalog/lineage-doanh-thu-theo-kenh.md`) |
| 4 | @kienHD03 |Hoàng Đăng Kiên | 2A202603636| Quan sát viên & tích hợp | Role D: Sinh lineage tự động (`capstone/catalog/lineage-tu-dong.md`), điều phối phân công & `TEAM.md`, chấm chéo 5 tiêu chí theo RUBRIC, rà soát hồ sơ Ngày 4 và kiểm tra `labkit` / `labkit --ngay-4` |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | | | | |
| Ca 2 · Citigroup | | | | |
| Ca 3 · Target Canada | | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @kienHD03

- **Phần tôi đã đóng góp:** Chạy `scripts/lineage.py --ghi` để sinh và đối chiếu lineage tự động với catalog 11 dòng; điều phối phân công nhóm cho cả Lab 3 và mốc trước buổi Ngày 4; rà soát chéo toàn bộ bài làm của mảng Nghiệp vụ và Kỹ thuật theo 5 tiêu chí trong `RUBRIC.md` và các handout (phát hiện sớm các mục thiếu trong lineage vẽ tay và bổ sung đủ danh mục bằng chứng mức 4 cho bảng trưởng thành), điền phiếu chấm quan sát viên trong `ngay-03/lab-catalog.md`, tổng hợp `TEAM.md` và chạy kiểm tra hình thức cả hai mốc (`python -m labkit`, `python -m labkit --ngay-4`).
- **Điều tôi học được:** Công cụ kiểm tra tự động (`lineage.py` và `labkit`) chỉ bắt được các cạnh nằm trong SQL và lỗi hình thức — nó không tự thấy các bước biến đổi ngoài SQL, không phát hiện được dữ liệu sai đơn vị hay đánh giá hộ tính hợp lý nghiệp vụ của owner, quy tắc survivorship trong golden record và ngưỡng hợp đồng. Muốn tin cậy được một con số quản trị, phải kết hợp cả kiểm tra tự động lẫn quy trình rà soát chéo theo tiêu chí nghiệp vụ và bằng chứng truy vết được.

### @VuCaCa

- **Phần tôi đã đóng góp:** Viết 12 thuật ngữ trong `capstone/thuat-ngu.md`, mỗi thuật ngữ có sự kiện, khoảng thời gian, hệ thống nguồn, steward và người duyệt, đối chiếu với dữ liệu thật (ba truy vấn cho đúng 5.083, 4.894 và 5.247). Điền mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md`: chức danh sở hữu chương trình catalog, baseline độ phủ 11/11 đo ngày 2026-12-02, mục tiêu 90 ngày, luồng duyệt thuật ngữ và cách chặn việc làm đẹp chỉ số.
- **Điều tôi học được:** Cùng một cụm "chuyến hoàn thành" mà ba khối đếm ra ba con số khác nhau vì mỗi khối chọn một sự kiện và một mốc thời gian khác nhau, nên phải tách thành ba thuật ngữ và để một chức danh duyệt. Khi đối chiếu với dữ liệu, tôi thấy 67 dòng thanh toán ghi `nghin_VND` làm kênh đối tác hiện giảm 18,9% trong tuần 23/11, trong khi quy đổi đúng là tăng 2,3%. Một định nghĩa thiếu đơn vị gây hậu quả thật. Một chỉ số như độ phủ catalog cũng có thể bị làm đẹp, nên cần kiểm mẫu độc lập.

### @LETHESHIYING

- **Phần tôi đã đóng góp:** Tôi phụ trách catalog dữ liệu và hợp đồng dữ liệu chuyến đi của CaseCo. Tôi đã tổng hợp nguồn, mô tả, owner, steward, custodian, phân loại dữ liệu cá nhân và phần tử dữ liệu trọng yếu (CDE) cho 11 bộ dữ liệu; đồng thời tham gia rà soát các trường, ngưỡng chất lượng và quy tắc thông báo thay đổi của hợp đồng chuyến đi.
- **Điều tôi học được:** Tôi đã học cách phân biệt bảng thuật ngữ nghiệp vụ (Glossary), danh mục dữ liệu (Catalog), dòng dữ liệu (Lineage), hợp đồng dữ liệu (Data Contract), phần tử dữ liệu trọng yếu (CDE), cũng như vai trò của owner, steward và custodian. Qua việc xem xét các trường và nguồn dữ liệu CaseCo, tôi đã thực hành đánh giá khả năng dữ liệu liên kết với cá nhân, xác định các trường quan trọng với nghiệp vụ và phân loại, phân tích dữ liệu theo mục đích sử dụng.

### @emvuthosan

- **Phần tôi đã đóng góp:** Chạy `scripts/tao_du_lieu.py`, `scripts/chay_pipeline.py` và `scripts/lineage.py --tac-dong thanh_toan`; trả lời 4 câu hỏi kỹ thuật trong `ngay-03/lab-catalog.md` (kênh giảm ~18%, bảng bị ảnh hưởng khi `thanh_toan` đổi, ba định nghĩa "chuyến hoàn thành"). Truy ra lỗi dữ liệu: 67 dòng trong `thanh_toan.csv` ghi `don_vi = nghin_VND` thay vì `VND`, toàn bộ thuộc kênh `doi_tac` trong tuần 23–29/11, khiến `doanh_thu_theo_kenh` cộng thiếu tiền và tạo mức giảm giả 18,9%; nếu quy đổi đúng đơn vị thì kênh này thực ra tăng 2,3%. Vẽ sơ đồ lineage tay và bảng các bước biến đổi, đối chiếu với lineage tự động trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md`.
- **Điều tôi học được:** Một con số "giảm" trên dashboard có thể chỉ là lỗi quy đổi đơn vị ở một bước pipeline, không phải dao động thật của nghiệp vụ — phải lần theo lineage đến tận cột dữ liệu gốc (`don_vi`) mới tách được lỗi dữ liệu khỏi tín hiệu thật, thay vì tin ngay vào con số tổng hợp cuối cùng.

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
