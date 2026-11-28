---
Mã: CR-03
Ngày nhận: 01/11/2026
Người yêu cầu: TV1 (phát hiện khi đối chiếu repo code với báo cáo mục 1.2)
Người phân tích: TV1, TV3
Trạng thái: đã duyệt phương án A (TV1, 16/11/2026)
---

# CR-03 — Đăng nhập bằng Google thay cho tài khoản mẫu

AI hỗ trợ soạn; có phản hồi của TV3 (TV1 chuyển 01/11/2026); TV1 duyệt phương án A ngày 16/11/2026, cập nhật số liệu thực tế ngày 29/11/2026.

## Mô tả thay đổi và lý do

Q02 và Q10 xác định không tích hợp SSO thật. ASM-06 mô phỏng tài khoản trường bằng tài khoản mẫu và mật khẩu cục bộ.

Repo `ticket-system-uni` đã có xác thực Google OIDC, kiểm tra domain `hcmut.edu.vn` (PR #7, merge 28/10). Đăng nhập local cho demo (`AUTH_MODE=local`) vào `main` ở PR #28 ngày 15/11.

Lý do chọn Google OIDC: lựa chọn của nhóm để xác minh tài khoản trường, không phải yêu cầu của thầy (TV3).

Cơ chế login mẫu chỉ dùng cho local và demo.

Nhóm không hỏi thầy về thay đổi này (TV1 chốt 01/11). Báo cáo phải ghi đây là quyết định của nhóm, không ghi là client đồng ý.

## Phân tích tác động

| Hạng mục | Tác động | Chi tiết |
|---|---|---|
| Requirements / products | Có | Báo cáo 1.2: ASM-06 và câu "không tích hợp SSO thật"; danh sách Exclusions ở 1.4; sửa theo CR này (CR đã duyệt 16/11) |
| Activities (thêm, bỏ, sửa) | Không | Google OIDC nằm trong A26 (PR #4 đến #7); đăng nhập demo ở PR #28 (merge 15/11) |
| Effort (h) | Không tách riêng được | Worklog A26 của TV3 ghi 5 giờ cho PR #4 đến #7 (gồm persistence, login/refresh/logout, JWT và Google OIDC); đăng nhập demo (PR #28) không có worklog riêng. Effort lấy từ worklog Jira, không ước đoán |
| Resources | Không | |
| Risks | Có | Bản demo phụ thuộc Google; người không có tài khoản `hcmut.edu.vn` không đăng nhập được nếu thiếu tài khoản mẫu |
| Schedule, critical path | Không | PR #7 (Google OIDC) merge 28/10, trước lịch A26 (29–30/10); đăng nhập demo merge 15/11, trước hạn 19/11 của lịch rút gọn |
| Cost | Không | Đơn vị là person-hours, không quy ra tiền (E04) |
| Quality, test | Có | UAT và demo chạy đủ ba vai trò bằng tài khoản mẫu (`AUTH_MODE=local`): T-AUTH-02, 03 đạt, E2E 13/13 ca chính ngày 27/11. T-AUTH-01 (Google OIDC) chưa chạy vì nhóm chưa có `GOOGLE_CLIENT_ID` |

## Phương án

| Phương án | Mô tả | Ưu | Nhược | Effort | Ảnh hưởng mốc |
|---|---|---|---|---|---|
| A | Giữ Google OIDC, thêm tài khoản mẫu cho demo | Giữ phần đã làm; demo không phụ thuộc Google | Vượt phần "không làm" đã thống nhất; phải khai báo | Không phát sinh (code đã làm trước CR) | Không |
| B | Bỏ Google OIDC, về tài khoản mẫu | Khớp Q02, Q10, ASM-06 | Bỏ phần đã làm; sửa lại xác thực | Không ước lượng vì không chọn | Không ước lượng |

## Quyết định

**Phương án chọn:** A. TV1 định hướng A ngày 01/11.

**SỬA 16/11/2026:** TV1 duyệt phương án A. Đây là quyết định của nhóm, không ghi là client đồng ý. Google OIDC (PR #7, merge 28/10) được làm trước khi có CR; CR này ghi nhận sau. Đăng nhập demo cục bộ nằm ở PR #28 (merge 15/11). Effort không tách riêng được (xem phân tích tác động). Báo cáo 1.2 (ASM-06) ghi thêm Google OIDC theo CR này.

**Lý do:** giữ phần Google OIDC đã làm (PR #7) thay vì bỏ và sửa lại xác thực; demo không phụ thuộc Google nhờ chế độ đăng nhập tài khoản mẫu cục bộ; phương án B khớp Q02, Q10, ASM-06 nhưng phải bỏ phần đã làm.

**Người duyệt và ngày duyệt:** TV1, 16/11/2026

**Có cần Baseline V2.0 không:** Có, đưa vào danh sách thay đổi của Baseline V2.0 (TV1 chốt 16/11).
