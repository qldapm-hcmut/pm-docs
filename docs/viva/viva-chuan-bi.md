# Chuẩn bị viva — CO3011, Nhóm 9

Bản nháp AI soạn ngày 29/11/2026 từ báo cáo, Sheet master, Jira và `pm-docs` đến cùng ngày; **TV1 và từng thành viên đọc lại, sửa theo hiểu biết của mình trước khi dùng**. Đề viva có thể hỏi bất kỳ thành viên nào về estimate, rủi ro, tài nguyên, thay đổi lịch, client, scope. Mỗi mục có: ý chính, số liệu, chỗ tìm bằng chứng, và chỗ yếu cần nói thật.

Gợi ý khi trả lời: nói đúng như báo cáo; chưa nhớ thì nói sẽ xem lại Sheet ở tab liên quan; không đưa số chưa có; không nói thầy đã đồng ý điều thầy chưa đồng ý; số nào do AI đề xuất thì nói là AI đề xuất, nhóm duyệt.

## 1. Dự án trong 30 giây

- Hệ thống đăng ký và quản lý sự kiện: tạo và duyệt sự kiện, đăng ký và hủy, giới hạn chỗ kèm waitlist tự chuyển, điểm danh QR có dự phòng nhập mã hoặc xác nhận thủ công, báo cáo và xuất CSV (Q08).
- Stack: React, Go, PostgreSQL; chạy bằng Docker local. Vòng đời: product-based, incremental delivery (không phải Scrum đầy đủ; Jira sprint chỉ để theo dõi).
- Nhóm 5 người; TV1 (PM, không code) quản trị và báo cáo; TV2 kiểm thử; TV3 và TV5 backend; TV4 frontend. Năng lực lập kế hoạch 14 giờ mỗi tuần mỗi người (E01).
- Mốc: Baseline V1.0 chốt 25/10; Baseline V2.0 chốt 23/11; UAT nội bộ 28/11 đạt có giới hạn; báo cáo nộp 29/11.

## 2. Client và Client Log (task 1.1)

- Thầy Nguyễn Minh Tâm đóng vai client. Vòng P (23–24/09: vai trò, kênh, không khảo sát sinh viên, bằng chứng là ảnh email). Vòng 1 (02/10, Q01–Q09). Vòng 2 (gửi 08/10 16:39, trả lời 19:58: Q10–Q17, Q19, Q20; Q18 chỉ là bản nháp, không gửi). Vòng 3 (gửi 23/10, trả lời 25/10: Q21, Q22). Thông báo trên lớp 16/11 (TB01).
- Điểm thầy chốt: Q08 (thứ tự ưu tiên workflow cốt lõi), Q12 (Organizer không tự duyệt, dùng role Admin), Q13 (hạn hủy 24 giờ), Q14 (waitlist tự chuyển, thông báo lỗi vẫn tính đã đăng ký), Q16 (không có Milestone 2 và 3, chỉ một Progress Check), Q17 (change event không báo trước, để contingency), Q21 (Progress Check không bắt buộc đủ workflow).
- Có thể bị hỏi: "Em có bịa phản hồi của client không?" Không: mỗi dòng Client Log có ảnh email trên Drive của nhóm; Q18 bỏ vì chưa từng gửi.
- Chỗ yếu: ASM-02 (quy mô 20 sự kiện/tháng, 100 người trung bình, 500 tối đa), ASM-07 (15 giây mỗi người, 20 phút mỗi sự kiện) là **giả định của nhóm**, thầy chỉ nói nhóm tự đặt và ghi là assumption (Q06, Q07). Mức cải thiện so với hiện trạng vì vậy không đo được.
- Bằng chứng: tab 1 Client Log; báo cáo mục 1.1, Phụ lục A.

## 3. Scope, objectives, MoE (task 1.4, 4.3)

- Bốn objective: O1 đăng ký đúng (không trùng, không vượt chỗ, FIFO); O2 điểm danh nhanh có dự phòng; O3 báo cáo nhanh và khớp; O4 phân quyền đúng.
- Kết quả đo (môi trường kiểm thử, dữ liệu tổng hợp, không có người dùng thật): O1 đạt; O2 trung vị 2,31 giây (5 lượt, một thiết bị) so với ngưỡng 5 giây; O3 0,040 giây cho bộ 500 đăng ký (qua API) so với ngưỡng 30 giây; O4 chưa đủ vì T-AUTH-01 (Google OIDC) chưa chạy.
- Có thể bị hỏi: "Sản phẩm xong và mục tiêu đạt khác nhau thế nào?" Báo cáo mục 4.3 tách hai câu: sản phẩm xong là deliverable chạy được; mục tiêu đạt cần số đo so với hiện trạng, mà hiện trạng chỉ là giả định nên chỉ kết luận "đạt trong môi trường kiểm thử".
- Loại trừ: check-out bắt buộc, SSO thật của trường, app native, điểm rèn luyện, offline đầy đủ (Q10).
- Phạm vi cam kết: toàn bộ Must; Should và Could làm khi còn thời gian (cắt Could rồi Should). Email (Should) và REQ-16 đến 20 không làm.

## 4. Estimate (task 2.6) — phần dễ bị hỏi sâu nhất

- Phương pháp: bottom-up theo activity, PERT = (O + 4M + P) / 6; tách effort (giờ người) và thời lượng (ngày). Tổng effort 364,2 giờ cộng quỹ dự phòng A38 30 giờ, cost baseline 394,2 person-hours; đơn vị là giờ người, không quy ra tiền (E04).
- **Lưu ý:** O, M, P ban đầu do AI đề xuất; TV3 rà ngày 14/10; nhóm đồng ý phần lớn ở CP2 ngày 18/10; riêng A20 P = 6 theo TV3; implement và testing còn ý kiến trái chiều, PM giữ số ngày 20/10. **Chưa có ước lượng chéo độc lập** (R02, báo cáo mục 2.6 ghi trung thực).
- Thực tế (chỉ tính từ 21/10, ngày có worklog Jira đầu tiên): 233,0 giờ trong 65 worklog Jira (TV1 81,5; TV2 38,0; TV3 57,5; TV4 32,0; TV5 24,0). TV1 ghi 72,5 giờ ngày 29/11 cho 8 activity quản trị và báo cáo (A23, A32, A36, A57, A42, A45, A46, A47), TV4 ghi một lượt ngày 29/11 cho các việc từ 26/10 đến 26/11; A23, A32 lấy ngày bắt đầu là hạn của task; A36 (việc hằng tuần) chia 26 giờ theo Chủ nhật các tuần W9 đến W14 (4, 4, 4, 4, 5, 5); A42, A45, A46, A57 được san tải làm trước nên chia đều W12 đến W14, A47 (1 giờ) ở W14. Các cách chia này là ước lượng, không phải số đo từng tuần. A44 (họp rút kinh nghiệm) không có họp nên không có giờ. Giờ ghi là ghi nhận sau. Trước 21/10 không có time log, nhóm thống nhất để trống, không thu hồi tưởng.
- So sánh với PERT (30 activity có cả estimate và giờ ghi): 24 activity thấp hơn PERT, 5 cao hơn (A20 8/5,7; A36 26/24,8; A41 7/6,3; A43 10/5,2; A45 17/15,5), 1 bằng (A26 10,5/10,5). Ví dụ phần implement: A27 24/25,3; A29 12/12,6; A33 8/17,8; A34 10,5/14,8; A35 8,5/14,8; A37 2/8,4. **Không kết luận độ lệch tổng thể** vì nhiều activity do nhiều người làm mà chưa chắc mọi người đã ghi giờ.
- Có thể bị hỏi: "Vì sao estimate A33 17,8 giờ mà thực tế 8 giờ?" Trả lời: P = 32 giờ do AI đề xuất, khoảng bi quan rộng, có thể vì lúc ước lượng (10–14/10) chưa có kết quả spike A20 (đây là suy luận của người soạn, báo cáo không ghi lý do); backend check-in do TV3 làm sớm (PR #13 đến #15) và giờ phần đó không nằm trong worklog A33 (TV5 ghi 8 giờ); nhóm không kết luận là ước lượng sai hay ghi thiếu.
- Bằng chứng: tab 11 Estimation, tab 3 Time Tracking, Phụ lục H, mục 3.3.

## 5. Lịch, đường găng, thay đổi lịch (task 2.11, 3.6)

- Baseline V1.0: lịch san tải 14 giờ/tuần; theo CPM không giới hạn tài nguyên, chuỗi A25 → A28 → A27 → A29 → A62 → A32 → A35 → A37 → A51 có float −12 ngày (không kịp Progress Check nếu làm tuần tự); chuỗi sau đó có float +5 ngày so với 07/12; 0 ngày dự trữ trước demo (nhóm chấp nhận ở A23, mục 17 chọn V0).
- Thực tế: backend tiến sớm; frontend và kiểm thử trễ nằm trên đường găng; CP3 kế hoạch 01/11, thực tế kiểm thử 18–20/11; Progress Check 09/11 nhóm 9 không được gọi nên không có nhận xét; frontend vào `main` ngày 26/11.
- **Change event của thầy** (Q17): thông báo trên lớp 16/11, các nhóm demo và viva trong hai tuần cuối, nhóm 9 báo cáo ngày 30/11 (TV1 giả định ngày 29/11; ngày thật do thầy xếp). Phản hồi: lịch rút gọn P-A, mốc sẵn sàng 29/11, Baseline V2.0 (23/11, V1.0 giữ nguyên); quỹ A38 đã dùng, không có số giờ riêng.
- Có thể bị hỏi: "Tại sao trễ?" Trả lời có số: R15 chấm P5 I4 = 20; nguyên nhân quan sát được là phụ thuộc một người làm backend, frontend lên GitHub muộn (PR frontend đầu tiên ngày 02/11 chỉ có khung; luồng tích hợp vào `main` ngày 26/11), thiếu time log nên không phát hiện sớm. Nêu nguyên nhân theo quy trình, không nêu lỗi cá nhân.
- Bằng chứng: tab 10 Activity (cột Q–S là lịch V2.0), Phụ lục C, H, mục 3.6, 3.7, 3.8.

## 6. Rủi ro (task 1.8, 2.8, 2.9, 3.4)

- Sổ rủi ro 26 mục. Rủi ro lớn: R15 lịch (20), R23 giao diện chưa lên `main` (20, đã đóng 26/11), R25 demo sớm hơn (20), R05 change event (15), R24 một người làm backend và chưa review chéo (15).
- Ngày 29/11 đóng 15 rủi ro kèm căn cứ (R02, R04 đến R09, R12, R14, R15, R17, R18, R19, R21, R22). Còn Open: **R20** (Sheet master cho bất kỳ ai có link chỉnh sửa; TV1 chấp nhận, sẽ giới hạn sau khi nộp), **R24** (không bật branch protection; TV1 chấp nhận), **R25** (ngày demo chưa biết).
- Có thể bị hỏi: "Rủi ro nào đã xảy ra?" I01 (hiểu nhầm hạn M1, 02/10), R05 (change event 16/11), R15 (lịch trễ), R22 (nhóm không phản hồi V2.0 trong 24 giờ nên TV1 tự duyệt), R18 một phần (email không làm; giao diện chưa có màn hình thông báo).
- Chỗ yếu: R24 thật sự xảy ra (PR backend vào `main` không có phê duyệt của người khác, I07). Nêu rõ, kèm lý do TV1 chấp nhận và giới hạn đã ghi ở báo cáo mục 3.5.
- Bằng chứng: tab 4, tab 12, mục 3.5 (Bảng trạng thái), Phụ lục G.

## 7. Tài nguyên và phân công (task 2.10)

- 5 người, 14 giờ/tuần mỗi người (E01; tuần nghỉ giữa kỳ khoảng 6 giờ, E02); TV1 không code nhưng nhận toàn bộ phần quản trị và báo cáo từ 18/10 (R19 đã xảy ra một phần; báo cáo hoàn thành đến 28/11).
- Phân vai chốt 18/10; việc trước 18/10 ghi đúng người đã làm. Owner từng activity ở tab 10 cột D.
- Chỗ yếu: tài nguyên dư của TV2 đến TV5 khoảng 140 giờ theo kế hoạch, nhưng thực tế frontend và test bị dồn muộn (san tải theo giờ không bảo đảm làm đúng thứ tự).

## 8. Change request (task 3.6, 3.7)

- CR-01 (01/11): chỉ Organizer được điểm danh, Admin không (sửa PD-03 theo hợp đồng API). CR-02 (16/11): Organizer xem sự kiện theo đơn vị, Admin xem toàn trường, rộng hơn Q20. CR-03 (16/11): đăng nhập Google OIDC (domain hcmut.edu.vn) kèm tài khoản mẫu cho demo, vượt phần "không SSO thật" ở Q02. CR-04 (28/11): bỏ hạng mục CI khỏi A24; không lập baseline mới, `v2.0.pdf` giữ nguyên.
- **Lưu ý:** CR-02 và CR-03 là quyết định của nhóm, **không hỏi thầy, không ghi là thầy đồng ý**; code làm trước CR, CR ghi nhận sau (bài học ở mục 4.5). Effort riêng của CR-02, CR-03 không tách được vì worklog của TV3 ghi theo PR.
- Có thể bị hỏi: "Vì sao không hỏi thầy?" TV1 chốt ngày 01/11 không hỏi thầy, lý do cụ thể để TV1 tự trả lời; nhược điểm đã ghi trong CR (khác nội dung Q20, vượt phần "không làm" của Q02).
- Bằng chứng: tab 5, `docs/change/`, mục 3.7, Phụ lục C.

## 9. Chất lượng và kiểm thử (task 3.5)

- 35 test case mã T-… do TV2 viết (quality plan v1.0 chốt 19/11); sau kiểm thử lại trên `main` ngày 27/11: 34/35 đạt, T-AUTH-01 chưa chạy (chưa có Google Client ID). Go 606 test, API 30/30 nhóm, FE 5/5, E2E 13/13 ca chính (sau FE PR #12).
- Lỗi đã tìm và sửa: D01 (lưu thông báo lỗi làm hủy đăng ký thất bại, trái Q14; PR #35), D02 (mã lỗi tự duyệt, PR #34), D03 (trang check-in trắng khi không có camera; FE PR #12).
- UAT (A41) nội bộ do TV2 chạy, TV1 xác nhận ngày 28/11: **đạt có giới hạn**; PD-05 (dựng hệ thống theo README) TV2 đã kiểm (TV1 báo 29/11).
- Chỗ yếu: không có CI (TV1 quyết ngày 28/11, dự án nhỏ), kiểm thử chạy tay bằng script của TV2; không có review chéo trên PR backend; T-CI-03 chỉ một điện thoại; form sự kiện chỉ báo lỗi bằng toast.
- Bằng chứng: `docs/quality/`, mục 3.5, 4.2.

## 10. Truy vết (traceability)

- Chuỗi bắt buộc: Objective → Product → Activity → Resource → Risk → Test → Checkpoint (tab 6, Chương 5). Ví dụ: O2 → REQ-10 QR (S34) → A20, A33 → TV5, TV3 → R04 → T-CI-01 đến 03 → CP5.
- Ma trận không có dòng cho REQ-16 đến 20 (Should và Could, không làm).
- Nếu bị hỏi một ô cụ thể: mở tab 6, đọc dòng; nếu lệch với báo cáo thì nói rõ Sheet là nguồn chính.

## 11. Demo (A54) — thứ tự gợi ý, 5 phút

Giữ đồng bộ với slide chuyển sang demo trong `docs/slide/slide-bao-cao-cuoi-ky.md`.

1. Mở bản chạy Docker local (kiểm trước, có tài khoản mẫu Student, Organizer, Admin; `AUTH_MODE=local`).
2. Organizer tạo sự kiện (sức chứa 1, hàng chờ) và gửi duyệt → Admin duyệt và công bố (Organizer không tự duyệt được).
3. Student A đăng ký; Student B vào hàng chờ; A hủy (còn hơn 24 giờ) → B tự lên chỗ, có thông báo.
4. Student B mở vé QR; Organizer check-in bằng QR hoặc nhập mã; thử nhập lại để thấy chặn trùng.
5. Organizer xem thống kê và tải CSV.
- Nếu camera không chạy: dùng tab Nhập mã (D03 đã sửa). Nếu Docker lỗi: nói rõ giới hạn, chiếu bằng chứng E2E 27/11 (`docs/quality/results/main-2026-11-27-e2e/`).
- Không hứa: đăng nhập Google chưa kiểm (chưa có Client ID), email không làm, giao diện chưa có màn hình thông báo, không có trang quản lý đơn vị và người dùng (thiết lập bằng seed hoặc admin CLI).

## 12. Dùng AI (khai báo)

- Phụ lục D khai báo 61 lần dùng AI (23/09 đến 29/11), gộp 37 dòng, mỗi dòng ghi dùng để làm gì và nhóm kiểm tra thế nào. Phần AI soạn đã được TV1 duyệt; các số do AI đề xuất (O/M/P ban đầu, ASM, P/I ban đầu) được ghi rõ nguồn.
- Nếu bị hỏi "AI làm phần nào?": nháp tài liệu, tính CPM và san tải, tổng hợp báo cáo; quyết định (scope, phương án, lịch, đóng rủi ro) do TV1 và nhóm chốt.

## 13. Câu hỏi khó và cách trả lời thẳng

| Câu hỏi | Trả lời ngắn |
|---|---|
| Estimate ở đâu ra? | AI đề xuất O/M/P, TV3 rà 14/10, nhóm duyệt 18/10; chưa ước lượng chéo độc lập |
| Sao không có giờ thực tế trước 21/10? | Không ai log trên Jira (I02); nhóm thống nhất không thu hồi tưởng vì không ai nhớ |
| Sao CR ghi sau khi code? | Quy trình không được giữ; ghi nhận ở bài học 4.5; không hỏi thầy nên không ghi là thầy đồng ý |
| Sao không có CI, review chéo? | CI bỏ theo CR-04 (dự án nhỏ); review chéo chưa thực hiện trên PR backend, TV1 chấp nhận (R24, I07) |
| Sản phẩm đạt mục tiêu chưa? | Đạt trong môi trường kiểm thử ở O1 đến O3; O4 thiếu T-AUTH-01; chưa đo so với hiện trạng thật |
| Phần nào của em? | Mỗi người đọc Phụ lục E và tab 10, nêu task, PR hoặc tài liệu, giờ Jira |
| Nếu có thêm một tuần? | Chạy T-AUTH-01 với Google Client ID, thêm màn hình thông báo, đo QR trên ba thiết bị, bật CI và review chéo |

## 14. Mỗi người chuẩn bị (điền, không dùng nội dung bịa)

- **TV1:** Client Log, scope và MoE, lịch và change event, rủi ro, CR, báo cáo. Giờ Jira 9,0.
- **TV2:** quality plan, 35 test case, kết quả 18–27/11, UAT, D01 đến D03. Giờ Jira 38,0.
- **TV3:** thiết kế database và API (A25), backend A26, A27, A29, A62, A34, A53; quyết định kỹ thuật; CR-02, CR-03. Giờ Jira 57,5.
- **TV4:** frontend A28, A35 và các màn hình đăng nhập, sự kiện, đăng ký; D03. Worklog Jira 32,0 giờ (ghi ngày 29/11, các việc từ 26/10 đến 26/11); nói thêm bằng PR và commit trên GitHub. Reflection của TV4 (mục 4.6): frontend lên `main` muộn vì làm trên máy riêng đến 02/11 rồi merge vào nhánh xếp chồng (PR #2 đến #5), `main` chỉ có khung đến 26/11 (I05, TV4 là owner); D03 do giữ bản `QrScanner.jsx` cũ khi merge `main` vào chuỗi nhánh.
- **TV5:** codebase và Docker (A24), spike QR (A20), check-in QR (A33), PR frontend tích hợp (FE PR #6). Giờ Jira 24,0. Reflection TV5 (mục 4.6): FE PR #6 có 48 file, mở 12/11 đến 26/11 mới merge, trễ hạn 19/11; script chạy demo một lệnh nằm ngoài repo và README vẫn cần Go và Make cho bước tạo token; CI tối thiểu (A24) chưa làm rồi bỏ qua CR-04; ngày 29/11 chạy thử Docker từ bản clone mới, bước `make dev-token` lỗi trên Windows.
- Reflection cá nhân của cả nhóm (TV1 đến TV5) đã có ở mục 4.6; mỗi người nên đọc lại phần của mình ở mục 4.6 sau khi bổ sung.
