# Bản export dữ liệu quản lý, 29/11/2026

Bản chụp dữ liệu quản lý của nhóm tại ngày 29/11/2026, lưu để nộp kèm báo cáo. Nguồn chính vẫn là Google Sheet master và Jira; file ở đây chỉ để đối chiếu.

| File | Nội dung | Nguồn |
|---|---|---|
| `sheet-01-...` đến `sheet-12-...` (CSV) | 12 tab của Sheet master "QLDAPM - L01 - Nhóm 9 - Master" | Xuất CSV từng tab ngày 29/11 |
| `jira-issues.csv` | 71 issue của space SCRUM (Epic, Task, Subtask): trạng thái, hạn, giờ ghi | Jira Cloud, đọc ngày 29/11 |
| `jira-worklog.csv` | 65 worklog, tổng 233,0 giờ, từ 21/10 đến 29/11 (gồm 10 worklog của TV4 và 21 worklog của TV1, đều ghi ngày 29/11) | Jira Cloud, đọc ngày 29/11 |

Ghi chú:
- Tab 3 Time Tracking chỉ có giờ từ 21/10 (ngày có worklog Jira đầu tiên); giờ trước đó để trống vì không có time log. Tổng 233,0 giờ, khớp `jira-worklog.csv`. Hai mươi mốt worklog của TV1 (72,5 giờ, A23, A32, A36, A57, A42, A45, A46, A47) ghi ngày 29/11. A23 và A32 lấy ngày bắt đầu là hạn của task; A36 (việc hằng tuần) chia 26 giờ theo Chủ nhật các tuần W9 đến W14 (4, 4, 4, 4, 5, 5); A42, A45, A46, A57 san tải làm trước nên chia đều W12 đến W14 (A47 1 giờ ở W14). Các cách chia này là ước lượng.
- CSV giữ giá trị hiển thị của ô (dấu phẩy thập phân kiểu Việt Nam); công thức trong tab 11 đã được tính sẵn.
- Epic ở Jira vẫn để trạng thái Backlog; ngày nộp và ngày demo ghi theo thời điểm xuất.
- Đã kiểm tra, không có khóa hay mật khẩu trong các file này.
