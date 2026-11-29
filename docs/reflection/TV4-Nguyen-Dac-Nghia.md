---
Thành viên: TV4, Nguyễn Đắc Nghĩa 2312265
Vai trò: Lập trình viên Frontend (Frontend Developer)
---

# Contribution & reflection — Nguyễn Đắc Nghĩa

## Thẻ bằng chứng

Tổng giờ trên Jira: 32,0 giờ (giờ từng việc xem worklog Jira).

| Activity | Việc đã làm | Effort TT (h) | Sản phẩm tạo ra | Quyết định của tôi và lý do | Bằng chứng (commit / MR / tài liệu) |
|---|---|---|---|---|---|
| A28 | Dựng khung frontend: Vite, React, Tailwind; axios tự refresh token; chuẩn hoá lỗi `ApiError`; layout và component dùng chung | 9,5 | Repo `ticket-system-uni-fe`, PR #1 | Mọi thông báo lỗi map theo `error.code`, không hiển thị `error.message` từ API, để backend đổi câu chữ không làm vỡ giao diện | ticket-system-uni-fe PR #1 |
| A26, A27, A29 (phần FE) | Đăng nhập Google và token dev; danh sách, chi tiết, form sự kiện; Admin duyệt, từ chối; đăng ký, hủy, "Đăng ký của tôi" | 12,0 | PR #2, #3, #4 | Lấy vai trò từ `GET /me`, không tự decode JWT; sửa sự kiện gửi `If-Match` để bắt `VERSION_CONFLICT` | ticket-system-uni-fe PR #2–#4 |
| A35 | QR vé từ `qrToken`; check-in bằng QR, mã, thủ công và hoàn tác; chặn route `/403`; thống kê; xuất CSV | 8,5 | PR #5, PR #11 | Theo ASM-08 và CR-01: sinh viên chỉ xem QR, Admin không vào màn check-in; quét QR chống trùng 2,5 giây và khoá giao diện khi chờ API; xuất chỉ CSV vì contract chỉ có `csv` | ticket-system-uni-fe PR #5, #11 |
| A28, A27, A29, A35 (làm lại giao diện 25–26/11) | Thiết kế lại giao diện theo nhận diện Trường: màu và logo, layout responsive, thanh điều hướng dưới theo vai trò, thẻ sự kiện, vé QR, màn check-in | (gồm trong A28, A35) | Thiết kế Figma, PR #7–#11 | Đối chiếu API trước khi code: bỏ hoặc đổi các chip lọc và tab mà API không hỗ trợ (ghi vào đề xuất CR) thay vì lọc giả phía client | ticket-system-uni-fe PR #7–#11 |
| A37 | Dựng backend trên máy (WSL, PostgreSQL, migrate), kiểm thử 29 ca API mà giao diện dùng; merge `main` vào chuỗi nhánh giao diện | 2,0 | Kết quả kiểm thử 26/11 (FE `c7fc1de`, BE `24e08ce`) | Kiểm thử với backend thật trước khi chuyển PR sang review | Jira SCRUM-102 |

## Contribution statement

Tôi chịu trách nhiệm chính phần giao diện web: khung frontend (A28), các màn hình đăng nhập, sự kiện, duyệt, đăng ký (phần FE của A26, A27, A29), màn hình check-in và báo cáo (A35), và đợt làm lại giao diện ngày 25–26/11 (PR #7–#11). Ở A37 tôi dựng backend trên máy và kiểm thử các API mà giao diện dùng. PR #6 (tích hợp luồng, Docker, nginx, xuất danh sách đăng ký) do TV5 làm; D03 trên màn check-in do TV2 tìm ra và sửa (PR #12).

## Reflection

### Điều tôi học được về quản lý dự án

Code chỉ được tính là xong khi đã nằm trên `main`. Tôi làm giao diện trên máy riêng và đến 02/11 mới đẩy lên; PR #2–#5 lại merge vào nhánh xếp chồng chứ không vào `main`. Vì vậy đến 26/11 `main` vẫn chỉ có khung, trễ 7 ngày so với hạn 19/11 (I05, tôi là owner). A37, A39, A41 không chạy được trên `main`, và TV2 phải ghép bản trên máy riêng để kiểm thử. Một việc trên đường găng mà không ai nhìn thấy tiến độ thì cả nhóm không lập kế hoạch quanh nó được.

### Một quyết định tôi sẽ làm khác nếu làm lại, và vì sao

Tôi sẽ đẩy code lên repo chung ngay từ ngày đầu, mỗi màn hình một PR nhỏ vào thẳng `main`, và kiểm tra nhánh đích sau mỗi lần merge. Khi merge `main` vào chuỗi nhánh của tôi ngày 26/11, tôi giữ bản `QrScanner.jsx` cũ của mình nên mất bước chờ camera khởi động đã có trên `main`. Lỗi này thành D03 (trang check-in trắng khi không có camera) và TV2 phải sửa ngay trước demo. Nếu merge nhỏ và thường xuyên, xung đột sẽ ít và dễ thấy hơn; nếu chạy lại luồng check-in sau khi merge, tôi đã tự phát hiện được.

### Artifact của người khác mà tôi đã nắm được (chuẩn bị viva)

- Hợp đồng API của TV3 (`api/openapi.yaml`): mã lỗi, `If-Match`, `qrToken`, xuất chỉ hỗ trợ `csv`, vì toàn bộ giao diện gọi theo hợp đồng này; và hướng dẫn chạy backend trên máy mà tôi dùng để kiểm thử ngày 26/11.
- PR #6 của TV5 (tích hợp luồng, Docker, nginx), bản tôi merge vào chuỗi nhánh giao diện ngày 26/11.
- D03 và PR #12 của TV2: nguyên nhân (gọi `scanner.stop()` khi scanner chưa chạy) và cách sửa.
- Quyết định ASM-08 và CR-01 của TV1 về check-in (sinh viên chỉ hiện QR, Organizer quét, Admin không điểm danh), vì màn hình A35 làm theo hai quyết định này.
