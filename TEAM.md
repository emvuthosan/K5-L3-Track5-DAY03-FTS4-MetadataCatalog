# TEAM · Track 5 · Day 03

- **Tên nhóm:** FTS4
- **Lớp:** K5-L3-Track5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | @VuCaCa | | | Nghiệp vụ | Role A: Viết thuật ngữ nghiệp vụ (`capstone/thuat-ngu.md`) và quy tắc Glossary trong charter (`capstone/van-hanh/charter-v0.md`) |
| 2 | @LETHESHIYING | | | Nghiệp vụ | Role B: Điền catalog dữ liệu (`capstone/catalog/README.md`) và hợp đồng dữ liệu chuyến đi (`capstone/catalog/hop-dong-chuyen-di.md`) |
| 3 | @emvuthosan | | | Kỹ thuật | Role C: Chạy pipeline, truy vết lỗi đơn vị dữ liệu, trả lời 4 câu hỏi kỹ thuật và vẽ lineage doanh thu theo kênh (`capstone/catalog/lineage-doanh-thu-theo-kenh.md`) |
| 4 | @kienHD03 | | | Quan sát viên & tích hợp | Role D: Sinh lineage tự động (`capstone/catalog/lineage-tu-dong.md`), điền phân công & `TEAM.md`, chấm chéo 5 tiêu chí theo RUBRIC, kiểm tra `labkit` và tích hợp nộp bài |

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

- **Phần tôi đã đóng góp:** Chạy `scripts/lineage.py --ghi` để sinh và đối chiếu lineage tự động với catalog; rà soát chéo bài của các mảng Nghiệp vụ và Kỹ thuật theo 5 tiêu chí trong `RUBRIC.md` (phát hiện sớm các mục thiếu trong lineage để nhóm bổ sung kịp thời), điền bảng phân công, phiếu chấm quan sát viên, `TEAM.md` và chạy `python -m labkit` tích hợp bản nộp.
- **Điều tôi học được:** Công cụ kiểm tra tự động (`lineage.py` và `labkit`) chỉ bắt được cấu trúc SQL và lỗi hình thức — nó không tự thấy các bước biến đổi ngoài SQL hay biết một chức danh owner/định nghĩa có thực sự hợp lý về mặt nghiệp vụ không, nên cần kết hợp cả kiểm tra tự động lẫn rà soát nghiệp vụ theo rubric và hợp đồng dữ liệu có ngưỡng đo đếm được.

### @VuCaCa

- **Phần tôi đã đóng góp:** Viết 12 thuật ngữ trong `capstone/thuat-ngu.md`, mỗi thuật ngữ có sự kiện, khoảng thời gian, hệ thống nguồn, steward và người duyệt, đối chiếu với dữ liệu thật (ba truy vấn cho đúng 5.083, 4.894 và 5.247). Điền mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md`: chức danh sở hữu chương trình catalog, baseline độ phủ 11/11 đo ngày 2026-12-02, mục tiêu 90 ngày, luồng duyệt thuật ngữ và cách chặn việc làm đẹp chỉ số.
- **Điều tôi học được:** Cùng một cụm "chuyến hoàn thành" mà ba khối đếm ra ba con số khác nhau vì mỗi khối chọn một sự kiện và một mốc thời gian khác nhau, nên phải tách thành ba thuật ngữ và để một chức danh duyệt. Khi đối chiếu với dữ liệu, tôi thấy 67 dòng thanh toán ghi `nghin_VND` làm kênh đối tác hiện giảm 18,9% trong tuần 23/11, trong khi quy đổi đúng là tăng 2,3%. Một định nghĩa thiếu đơn vị gây hậu quả thật. Một chỉ số như độ phủ catalog cũng có thể bị làm đẹp, nên cần kiểm mẫu độc lập.

### @LETHESHIYING

- **Phần tôi đã đóng góp:**
- **Điều tôi học được:**

### @emvuthosan

- **Phần tôi đã đóng góp:**
- **Điều tôi học được:**

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
