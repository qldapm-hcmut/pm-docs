---
Mã: CR-02
Ngày nhận: 01/11/2026
Người yêu cầu: TV1 (phát hiện khi đối chiếu hợp đồng API với Client Log)
Người phân tích: TV1, TV3
Trạng thái: đã duyệt phương án A (TV1, 16/11/2026)
---

# CR-02 — Phạm vi xem dữ liệu rộng hơn Q20

AI hỗ trợ soạn; có phản hồi của TV3 (TV1 chuyển 01/11/2026); TV1 duyệt phương án A ngày 16/11/2026, cập nhật số liệu thực tế ngày 29/11/2026.

## Mô tả thay đổi và lý do

| Vai trò | Thầy đã đồng ý (Q20, 08/10) | Hợp đồng API hiện tại |
|---|---|---|
| Organizer | Chỉ xem sự kiện của mình | Mọi sự kiện thuộc đơn vị được gán |
| Admin | Xem theo đơn vị được giao | Xem và duyệt toàn trường |

Lý do ghi trong hợp đồng API: ngày sự kiện cần nhiều người cùng check-in và có người làm thay khi người tạo vắng; Admin là quản trị viên cấp trường.

TV3 đề xuất giữ Organizer theo đơn vị và Admin toàn trường, ghi rõ là nhóm tự quyết định.

Nhóm không hỏi thầy về thay đổi này (TV1 chốt 01/11). Báo cáo phải ghi đây là quyết định của nhóm, không ghi là client đồng ý.

## Phân tích tác động

| Hạng mục | Tác động | Chi tiết |
|---|---|---|
| Requirements / products | Có | Quyền xem dữ liệu ở PD-01 (đã ghi quyền xem theo vai trò và đơn vị) và REQ-15 ở ma trận truy vết. Các mục dẫn Q20 trong báo cáo ghi nội dung đã thống nhất với client; phần code rộng hơn ghi ở mục 3.6 và 3.7 |
| Activities (thêm, bỏ, sửa) | Không | Baseline V2.0 không có activity mới cho CR-02. Phần code (quản lý đơn vị, người dùng, phạm vi xem theo đơn vị; PR #23) không có activity hay worklog riêng |
| Effort (h) | Không tách riêng được | PR #23 không có worklog. Worklog của TV3 có nhắc phạm vi đơn vị là A34 PR #17 phần 1 (5 giờ) và A27 PR #24 (2 giờ), gồm cả việc khác. Effort lấy từ worklog Jira, không ước đoán |
| Resources | Không | |
| Risks | Có | Nhiều người xem được dữ liệu cá nhân hơn (Q09); hợp đồng API giảm bớt bằng cách chỉ gán Organizer cho người cần |
| Schedule, critical path | Không | Backend merge sớm hơn lịch (PR #23 ngày 09/11); lịch V2.0 đổi do change event 16/11, không do CR-02 |
| Cost | Không | Đơn vị là person-hours, không quy ra tiền (E04) |
| Quality, test | Có | Ca T-AUTH-06 (REQ-15, CR-02) kiểm quyền xem danh sách đăng ký theo vai trò và đơn vị, đạt ngày 20/11: Admin và Organizer cùng đơn vị nhận 200, Organizer ngoài đơn vị nhận 404, danh sách quản lý không có QR token hay mã check-in |

## Phương án

| Phương án | Mô tả | Ưu | Nhược | Effort | Ảnh hưởng mốc |
|---|---|---|---|---|---|
| A | Giữ theo hợp đồng API, ghi là quyết định của nhóm | Không đổi thiết kế; nhiều người cùng quét được | Khác nội dung đã thống nhất với client | Không phát sinh (code đã làm trước CR) | Không |
| B | Sửa code về đúng Q20 | Khớp nội dung client đã đồng ý | Cần cách giao người trực check-in và Admin theo đơn vị | Không ước lượng vì không chọn | Không ước lượng |

## Quyết định

**Phương án chọn:** A. TV1 định hướng A ngày 01/11, TV3 cùng đề xuất A.

**SỬA 16/11/2026:** TV1 duyệt phương án A. Đây là quyết định của nhóm, không ghi là client đồng ý. Code (quản trị đơn vị, PR #23, merge 09/11, và phạm vi xem theo đơn vị) được làm trước khi có CR; CR này ghi nhận sau. Effort không tách riêng được (xem phân tích tác động).

**Lý do:** code đã làm xong trước CR, giữ theo hợp đồng API thì không phải đổi thiết kế; Organizer cùng đơn vị cùng quét check-in và làm thay khi người tạo vắng; sửa về đúng Q20 (phương án B) cần thêm cách giao người trực check-in và Admin theo đơn vị.

**Người duyệt và ngày duyệt:** TV1, 16/11/2026

**Có cần Baseline V2.0 không:** Có, đưa vào danh sách thay đổi của Baseline V2.0 (TV1 chốt 16/11).
