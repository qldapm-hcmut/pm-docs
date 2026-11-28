---
Mã: CR-04
Ngày nhận: 28/11/2026
Người yêu cầu: TV1 (quyết định bỏ hạng mục CI sau khi kiểm repo code)
Người phân tích: TV1
Trạng thái: đã duyệt phương án A (TV1, 28/11/2026)
---

# CR-04 — Bỏ hạng mục CI khỏi A24

AI hỗ trợ soạn (Claude Code, 28/11/2026) theo yêu cầu của TV1; TV1 duyệt cùng ngày.

## Mô tả thay đổi và lý do

Baseline V2.0 (chốt 23/11) ghi A24 thu hẹp thành Docker local và CI tối thiểu. Kiểm tra repo ngày 28/11 (GitHub API): `ticket-system-uni-be` và `ticket-system-uni-fe` không có workflow GitHub Actions và không có cấu hình CI nào; backend chỉ có `Makefile`. Chưa kiểm tra CI đặt ngoài GitHub.

TV1 quyết bỏ hạng mục CI vì dự án còn nhỏ, chưa phức tạp đến mức cần build và test tự động. A24 giữ phần codebase và triển khai bằng Docker local (backend PR #28 merge 15/11, frontend PR #6 merge 26/11). Kiểm thử tiếp tục chạy bằng script của TV2 trong Docker.

Thay đổi này do TV1 quyết định, không liên quan đến yêu cầu của client; nhóm không hỏi thầy.

## Phân tích tác động

| Hạng mục | Tác động | Chi tiết |
|---|---|---|
| Requirements / products | Không đổi REQ-01 đến REQ-21 | Bằng chứng kiểm thử là kết quả chạy bằng script của TV2, không phải build tự động |
| Activities (thêm, bỏ, sửa) | Sửa A24 | Bỏ phần CI; giữ codebase và Docker local; không thêm hay bỏ activity. Jira A24 đổi tên và Done ngày 28/11 |
| Effort (h) | Không xác định | Baseline A24 là 8,9 giờ gồm cả CI, không có số tách riêng; worklog A24 của TV5 là 8,0 giờ, không tách phần CI |
| Resources | Không đổi | Không giải phóng thêm nguồn lực |
| Risks | Có | Không có kiểm thử tự động cho mỗi PR, lỗi hồi quy phát hiện muộn (D03 phát hiện khi chạy kiểm thử ngày 27/11 sau khi PR #11 đã merge); R24 (chưa review chéo) vẫn mở |
| Schedule, critical path | Không | A24 đã xong; hạn gốc 22/11 đã qua |
| Cost | Không | Đơn vị là person-hours, không quy ra tiền (E04) |
| Quality, test | Có | Không dựng CI; kiểm thử API, Go integration và Playwright chạy tay bằng script trước demo |

## Phương án

| Phương án | Mô tả | Ưu | Nhược | Effort | Ảnh hưởng mốc |
|---|---|---|---|---|---|
| A | Bỏ hạng mục CI, giữ Docker local | Không thêm việc trong tuần nộp bài; phù hợp quy mô dự án | Không có kiểm thử tự động; khác V2.0 ("CI tối thiểu") | Không phát sinh | Không |
| B | Giữ "CI tối thiểu": workflow chạy test và build cho hai repo | Có bằng chứng kiểm thử tự động | Thêm việc trong tuần nộp bài; chưa có owner; chưa ước lượng | Chưa ước lượng | Có thể ảnh hưởng mốc sẵn sàng 29/11 |

## Quyết định

**Phương án chọn:** A.

**Lý do:** dự án còn nhỏ, chưa phức tạp đến mức cần build và test tự động (TV1, 28/11/2026).

**Người duyệt và ngày duyệt:** TV1, 28/11/2026.

**Có cần Baseline mới không:** không lập Baseline mới (hạn nộp 29/11). `v2.0.pdf` giữ nguyên theo nguyên tắc bất biến; CR-04 được ghi nhận ở báo cáo mục 3.7 và Phụ lục C.
