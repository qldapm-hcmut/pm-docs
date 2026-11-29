---
Thành viên: TV5, Hà Cao Đức Minh (2312059)
Vai trò: Fullstack, DevOps.
---

# Contribution & reflection — Hà Cao Đức Minh

## Thẻ bằng chứng

Tổng giờ trên Jira: 24,0 giờ (A20, A24, A33 mỗi việc 8,0 giờ; xem worklog Jira).

| Activity | Việc đã làm | Effort TT (h) | Sản phẩm tạo ra | Quyết định của tôi và lý do | Bằng chứng (commit / MR / tài liệu) |
|---|---|---|---|---|---|
| A11 | Soạn câu hỏi vòng 2 cùng TV2 để PM gửi thầy: lọc các câu vòng 1 còn mơ hồ, xin xác nhận scope và objectives nháp | | Bộ câu Q10–Q20 (scope, 4 mục tiêu và MoE, role duyệt, hạn hủy 24 giờ, chuyển waitlist, đăng ký trùng, sửa/hủy sự kiện đã công bố, quyền xem dữ liệu, milestone, change event); PM gửi một email 08/10, thầy trả lời cùng ngày | Mỗi câu nêu sẵn đề xuất của nhóm để thầy chỉ cần đồng ý hoặc sửa, và gom vào một email theo P02 | Client Log vòng 2 (Q10–Q20, 08/10 19:58) |
| A20 | Dựng prototype quét QR (spike) cùng TV3 để kiểm rủi ro R04 trước khi làm A33 | 8,0 | Trang check-in chạy qua HTTPS (Tailscale, cổng 8443) để mở trên điện thoại; sự kiện thử "Demo check-in điện thoại"; quét QR thật trên điện thoại thành công | Phục vụ qua HTTPS vì trình duyệt chỉ cho mở camera trên HTTPS hoặc `localhost`; giữ nhập mã và xác nhận thủ công làm phương án dự phòng theo Q03 | Jira SCRUM-84; TV2 đo lại trên điện thoại ngày 19/11 (T-CI-03, T-UI-01 trong `quality/results/cp3-2026-11-20.md`) |
| A24 | Đăng nhập demo không cần Google, CLI tạo token, seed ba tài khoản demo, Docker Compose cho toàn hệ thống; kiểm tra lịch sự kiện và hạn đăng ký ở backend | 8,0 | BE PR #28 (+740 dòng, 32 file, merge 15/11) | Dùng `AUTH_MODE=local` và token dán trực tiếp để demo và kiểm thử không phụ thuộc tài khoản Google trường; chặn sai lịch ở backend chứ không chỉ ở form, để API test cũng gặp cùng quy tắc | ticket-system-uni-be PR #28 (`9608ad2`) |
| A24 | Chạy thử Docker từ bản clone mới của `main` theo README (BE `24e08ce`, FE `ff9ea2d`) ngày 29/11, có Claude Code hỗ trợ | | Stack lên healthy (postgres, migrate, api, worker, web); `/me` trả 200 cho ba vai trò, 401 khi không có token; đăng nhập web bằng token demo thành công. Bước `make dev-token` lỗi trên Windows, chạy `go run ./cmd/dev-token` thay được | Ghi rõ bước lỗi và hạn chế (máy đã có sẵn image nên thời gian chạy ngắn hơn máy mới thật) thay vì báo đạt toàn bộ | [Ảnh và trạng thái container](evidence/TV5-docker-2026-11-29/) |
| A33 | Tích hợp luồng frontend: đăng nhập, quản lý sự kiện, đăng ký, duyệt, check-in QR/nhập mã/thủ công, báo cáo; xuất CSV cho sự kiện đã kết thúc; Dockerfile và Nginx cho frontend | 8,0 | FE PR #6 (+2953 dòng, 48 file, mở 12/11, merge 26/11) | Gộp các luồng vào một nhánh để chạy được demo đầu-cuối sớm; TV2 dùng nhánh này chạy CP3 và hồi quy trước khi merge | ticket-system-uni-fe PR #6 (`84c38cb`); `quality/results/cp3-2026-11-20.md` (T-DEP-01, T-UI-01) |

## Contribution statement

Ở giai đoạn lập kế hoạch, tôi cùng TV2 soạn bộ câu hỏi vòng 2 (A11, Q10–Q20) để PM gửi thầy xác nhận scope, và cùng TV3 dựng prototype quét QR trên điện thoại (A20) để kiểm rủi ro R04 trước khi làm check-in. Ở giai đoạn thực hiện, tôi phụ trách phần tích hợp và môi trường chạy demo: đăng nhập demo và Docker cho backend (A24, BE PR #28), tích hợp các luồng frontend gồm check-in và xuất CSV, cùng Docker/Nginx cho frontend (A33, FE PR #6). Phần check-in ở backend (BE PR #14, #15) do TV3 làm; giao diện check-in sau đợt làm lại do TV4 làm (FE PR #11).

## Reflection

### Điều tôi học được về quản lý dự án

PR lớn mở lâu là một rủi ro tiến độ. FE PR #6 có 48 file, mở từ 12/11 đến 26/11 mới merge, trễ hạn 19/11 trong lịch rút gọn; trong thời gian đó TV4 làm tiếp chuỗi UI, nên nhóm phải đặt câu hỏi giữ, rebase hay đóng PR #6 và TV4 phải gộp `main` vào nhánh của mình. Việc "chạy được trên máy tôi" chưa phải là xong: script chạy demo một lệnh của tôi nằm ngoài repo, và README vẫn yêu cầu Go/Make cho bước tạo token, nên người clone mới không chạy trọn được nếu không hỏi lại.

### Một quyết định tôi sẽ làm khác nếu làm lại, và vì sao

Tôi sẽ chia PR #6 thành các PR nhỏ theo từng luồng (Docker/Nginx, đăng nhập demo, check-in, xuất CSV) và merge sớm, thay vì một PR 48 file. Như vậy TV4 làm trên nền đã merge, review nhanh hơn, và không trùng việc. Tôi cũng sẽ làm CI tối thiểu ngay khi dựng Docker: hạng mục này thuộc A24 (hạn 22/11) nhưng tôi chưa làm, và ngày 28/11 TV1 bỏ nó qua CR-04. Thiếu CI nên lỗi D03 chỉ lộ ra khi TV2 chạy kiểm thử tay ngày 27/11, sau khi PR #11 đã merge.

### Artifact của người khác mà tôi đã nắm được (chuẩn bị viva)

- Chuỗi UI của TV4 (A27, A28, A29, A35, FE PR #7–#11), vì PR #6 được gộp vào nhánh này trước khi merge.
- Hợp đồng API và backend của TV3 (`api/openapi.yaml`, phân quyền, luồng duyệt sự kiện, check-in BE PR #14, #15), vì phần đăng nhập demo, validation lịch sự kiện và màn check-in dựa trên chúng.
- Kết quả kiểm thử và sổ defect của TV2 (CP3 18–19/11, hồi quy 20/11, D03 và FE PR #12), vì TV2 dùng nhánh PR #6 để chạy CP3 và hồi quy A39.
- Baseline V2.0 và CR-04 của TV1 (D3: chạy Docker local thay hosting; bỏ CI khỏi A24), vì hai quyết định này thu hẹp phạm vi A24 của tôi.
