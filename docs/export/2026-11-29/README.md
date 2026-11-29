# Bản export dữ liệu quản lý, 29/11/2026

Bản chụp dữ liệu quản lý của nhóm tại ngày 29/11/2026, lưu để nộp kèm báo cáo. Nguồn chính vẫn là Google Sheet master và Jira; file ở đây chỉ để đối chiếu.

| File | Nội dung | Nguồn |
|---|---|---|
| `sheet-01-...` đến `sheet-12-...` (CSV) | 12 tab của Sheet master "QLDAPM - L01 - Nhóm 9 - Master" | Xuất CSV từng tab ngày 29/11 |
| `jira-issues.csv` | 71 issue của space SCRUM (Epic, Task, Subtask): trạng thái, hạn, giờ ghi | Jira Cloud, đọc ngày 29/11 |
| `jira-worklog.csv` | 34 worklog, tổng 128,5 giờ, từ 21/10 đến 27/11 | Jira Cloud, đọc ngày 29/11 |

Ghi chú:
- Tab 3 Time Tracking chỉ có giờ từ worklog Jira đầu tiên (21/10); giờ trước đó để trống vì không có time log.
- CSV giữ giá trị hiển thị của ô (dấu phẩy thập phân kiểu Việt Nam); công thức trong tab 11 đã được tính sẵn.
- Epic ở Jira vẫn để trạng thái Backlog; ngày nộp và ngày demo ghi theo thời điểm xuất.
- Đã kiểm tra, không có khóa hay mật khẩu trong các file này.
