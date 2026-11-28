---
Activity: A36
Chủ sở hữu: TV1
Trạng thái: đang cập nhật
---

# Issue log

Issue là sự việc **đã xảy ra** (khác rủi ro là sự việc có thể xảy ra).

| ID | Ngày phát hiện | Mô tả | Ảnh hưởng (activity, mốc) | Người xử lý | Hành động | Ngày đóng | Rủi ro liên quan |
|---|---|---|---|---|---|---|---|
| I01 | 2026-10-02 | Milestone 1 là buổi trình bày trên lớp thứ Hai 05/10, không phải hạn nộp 11/10 như nhóm đã hiểu. Thời gian còn lại giảm từ 9 ngày xuống 3 ngày. | Toàn bộ chuỗi Task 1 → M1; A15–A22 | TV1 | Thu hẹp nội dung M1 theo bảng milestone của đề: chỉ Initiation & Definition (client consultation, evaluation, objectives, stakeholders, infrastructure, lifecycle); ước lượng effort thuộc Milestone 2. Thêm A61 (dựng khung slide) và A59 (điền slide, tập trình bày). Dời toàn bộ Task 2 (PBS, PD, PFD, activity network, estimate A18, risk, quality plan) sang 06–12/10, vẫn kịp chốt baseline trong tuần nghỉ. Email vòng 2 chuyển sang sau buổi M1 để gộp nhận xét của thầy. | | R10 |
| I02 | 2026-10-20 | Chưa thành viên nào log work trên Jira từ đầu dự án; tab Time Tracking của Sheet master trống (TV1 kiểm tra JQL `worklogDate >= "2026-09-01"` ngày 20/10, không có kết quả). Không có số liệu actual effort cho các activity đã làm (A01–A23). | Task 3.2–3.3 (weekly log, planned vs actual); Progress Check 09/11 (báo cáo actual effort); R02, R07 | TV1 | Thu giờ hồi tưởng bằng mẫu `Time-Tracking-ghi-lai-den-20-10.xlsx`, mỗi dòng ghi rõ "ước tính hồi tưởng"; từ W9 log work trên Jira khi làm; rà ở họp 15h Chủ nhật | | R02, R07 |
| I03 | 2026-10-22 | GitLab của nhóm chạy trên máy cá nhân, các thành viên khác không truy cập được. Chưa có repo chung để dựng codebase, review Merge Request, chạy CI và deploy. | A24 (găng, xong 28/10), A28, A20; stage `Baseline frozen`; R11 (giảng viên truy cập repo) | TV1 | Tạm đến họp 25/10: tài liệu nộp file `.md` lên thư mục Drive `Sprint 6-7/`; code dùng git trên máy từng người, đẩy lên repo chung sau; CI, deploy, Merge Request dời sang 26–28/10 (giờ trống của TV5). Họp A23 ngày 25/10 chọn nơi chứa repo và CI (TV1 raise). Nếu lùi quá 25/10 thì A24 trễ, kéo A26 và demo | | R11, R15 |
| I04 | 2026-11-16 | Thầy thông báo trên lớp các nhóm demo và viva trong hai tuần cuối; ngày của nhóm 9 chưa biết. | Mốc nộp và demo sớm hơn khoảng một tuần so với 07/12; lịch V1.0 không còn ngày dự trữ | TV1 | Lịch rút gọn P-A, mốc sẵn sàng 29/11 (D1), lập Baseline V2.0; không gửi email hỏi thêm | | R25, R05, R15 |
| I05 | 2026-11-19 | Giao diện web không vào `main` đúng hạn: PR #6 mở từ 12/11 và chỉ merge ngày 26/11, trễ 7 ngày so với hạn 19/11; trước đó `main` frontend chỉ có khung. | A37, A39, A41, A53 chưa chạy được trên `main`; kiểm thử giao diện chạy trên bản ghép máy TV2 | TV4 | TV4 mở 5 PR giao diện (#7 đến #11) ngày 25/11; PR #6 và #11 merge ngày 26/11 | 2026-11-26 | R23, R15 |
| I06 | 2026-11-20 | D01: lưu thông báo PROMOTED thất bại làm hủy đăng ký trả 500 và hoàn tác việc chuyển người chờ, trái Q14. | Luồng hủy và tự chuyển người chờ sai khi thông báo lỗi; T-WL-03 không đạt | TV3 | PR #35 (23/11); TV2 kiểm lại T-WL-03 đạt ngày 27/11 trên `main` | 2026-11-27 | R17 |
| I07 | 2026-11-23 | Các PR backend gần nhất (#28, #30, #32 đến #35) vào `main` khi chưa có phê duyệt của thành viên khác, trái quy định review. | Bằng chứng chất lượng yếu; backend phụ thuộc một người | TV1 | TV1 chấp nhận không bật bảo vệ nhánh `main` (26/11); ghi giới hạn ở báo cáo 3.5 | | R24 |
| I08 | 2026-11-27 | D03: màn check-in mở sẵn tab Quét QR; khi camera không chạy, chuyển tab làm trắng trang và Organizer mất cả nhập mã lẫn xác nhận thủ công. | Check-in bằng mã và thủ công không dùng được khi camera lỗi; CP3 bước 9, C2, U2 trượt ở lượt mặc định | TV2 | TV2 tìm ra và sửa ở FE PR #12 (merge 27/11); kiểm lại đạt 13/13 ca chính | 2026-11-27 | R04, R21 |

**Cập nhật 30/10/2026 (TV1 báo):** nhóm đã chuyển từ GitLab tự host sang GitHub (tổ chức `qldapm-hcmut`; code ở `ticket-system-uni`, tài liệu quản lý ở `pm-docs`). Repo chung đã có nên nguyên nhân của I03 (không có nơi chứa repo chung) không còn. Ngày đóng I03 chờ TV1 xác nhận; dòng I03 ở trên giữ nguyên như nhật ký.
