---
Thành viên: TV3, Phan Huy Quang Minh (2312105)
Vai trò: Trưởng nhóm kỹ thuật, phát triển backend (Tech Lead / Backend)
---

# Contribution & reflection — Phan Huy Quang Minh

## Thẻ bằng chứng

Tổng giờ trên Jira: **57,5h** (worklog của tôi trên SCRUM-91, SCRUM-94, SCRUM-95, SCRUM-72, SCRUM-99, SCRUM-106; đối chiếu ngày 29/11/2026). Dấu `—` là chưa có worklog trên Jira, không phải 0 giờ.

| Activity | Việc đã làm | Effort TT (h) | Sản phẩm tạo ra | Quyết định của tôi và lý do | Bằng chứng (commit / MR / tài liệu) |
|---|---|---|---|---|---|
| A25 | Thiết kế schema PostgreSQL, viết hợp đồng API và thiết lập tầng truy vấn với sqlc | — | Migration, tài liệu thiết kế, OpenAPI | Đưa các ràng buộc như không đăng ký trùng và không vượt sức chứa vào database và giao dịch, thay vì chỉ kiểm tra ở giao diện hay handler. | [Thiết kế DB và API](https://github.com/qldapm-hcmut/ticket-system-uni/blob/main/docs/db-schema-and-api-contract.md), [OpenAPI](https://github.com/qldapm-hcmut/ticket-system-uni/blob/main/api/openapi.yaml), [BE PR #3](https://github.com/qldapm-hcmut/ticket-system-uni/pull/3) |
| A26 | Hiện thực xác thực backend: xác minh Google ID token, cấp và làm mới token nội bộ, tích hợp xác thực tài khoản vào HTTP API | 7,5 | Luồng đăng nhập, làm mới phiên và thông tin người dùng | Tách xác minh danh tính Google khỏi việc cấp phiên nội bộ để backend vẫn kiểm soát trạng thái tài khoản và quyền truy cập. | [BE PR #6](https://github.com/qldapm-hcmut/ticket-system-uni/pull/6), [#7](https://github.com/qldapm-hcmut/ticket-system-uni/pull/7), [#8](https://github.com/qldapm-hcmut/ticket-system-uni/pull/8) |
| A27 | Hiện thực các luồng backend quản lý sự kiện: duyệt, danh mục công khai, sửa sau công bố và hủy sự kiện | 18 | API quản lý và công bố sự kiện | Kiểm tra quyền theo hành động và trạng thái sự kiện ở backend; chỉ công khai sự kiện sau khi được duyệt. | [Luồng duyệt và danh mục](https://github.com/qldapm-hcmut/ticket-system-uni/commit/7676104), [BE PR #12](https://github.com/qldapm-hcmut/ticket-system-uni/pull/12), [#20](https://github.com/qldapm-hcmut/ticket-system-uni/pull/20) |
| A29, A62 | Hiện thực đăng ký, hủy và tự chuyển chỗ cho người đầu waitlist; bổ sung test đồng thời | 18,5 (A29: 9; A62: 9,5) | API đăng ký, waitlist FIFO và test tích hợp | Chọn người có thứ tự vào hàng sớm nhất và chuyển chỗ trong cùng giao dịch với thao tác hủy để không cấp cùng một chỗ hai lần. | [BE PR #11](https://github.com/qldapm-hcmut/ticket-system-uni/pull/11), [commit test `94a06f4`](https://github.com/qldapm-hcmut/ticket-system-uni/commit/94a06f4) |
| A33, A34 | Hiện thực phần backend check-in bằng QR, mã và xác nhận thủ công; làm API báo cáo tổng hợp và xuất CSV | 10,5 (A34; A33 chưa có worklog) | API check-in, báo cáo và CSV có ghi audit | Dùng cùng bản ghi đăng ký cho các cách check-in để không điểm danh trùng khi đổi phương thức; dùng CSV để mở được bằng Excel mà không cần thêm định dạng XLSX. | [BE PR #14](https://github.com/qldapm-hcmut/ticket-system-uni/pull/14), [#15](https://github.com/qldapm-hcmut/ticket-system-uni/pull/15), [#17](https://github.com/qldapm-hcmut/ticket-system-uni/pull/17) |
| Hỗ trợ kiểm thử | Bổ sung hướng dẫn chạy API local và đăng nhập theo ba vai trò | — | README hướng dẫn kiểm thử Student, Organizer và Admin | Viết lại các bước chuẩn bị môi trường theo từng vai trò để TV2 có thể kiểm thử API mà không phải chờ giao diện. | [BE PR #32](https://github.com/qldapm-hcmut/ticket-system-uni/pull/32) |
| A53 — sửa D01, D02 | Sửa lỗi trả sai mã khi tự duyệt sự kiện và lỗi làm mất lượt chuyển chỗ khi ghi thông báo thất bại | 3 | Hai PR sửa lỗi backend | Trả đúng mã `SELF_APPROVAL_NOT_ALLOWED` để client phân biệt lỗi tự duyệt; với thông báo `PROMOTED`, dùng savepoint để lỗi ghi thông báo không hoàn tác việc chuyển chỗ đã hợp lệ. | [BE PR #34](https://github.com/qldapm-hcmut/ticket-system-uni/pull/34), [#35](https://github.com/qldapm-hcmut/ticket-system-uni/pull/35) |

## Contribution statement

Tôi chịu trách nhiệm chính về thiết kế dữ liệu và phát triển backend cho hệ thống đăng ký sự kiện: schema PostgreSQL, hợp đồng OpenAPI, xác thực, quản lý và duyệt sự kiện, đăng ký và waitlist, check-in, báo cáo và xuất CSV. Tôi cũng viết hướng dẫn chạy API cho ba vai trò để hỗ trợ kiểm thử. Với D01 và D02, TV2 phát hiện và kiểm thử lại; phần của tôi là phân tích nguyên nhân và sửa backend ở PR #34 và #35. Phần giao diện và kiểm thử độc lập do các thành viên phụ trách tương ứng thực hiện.

## Reflection

### Điều tôi học được về quản lý dự án

Khi nhiều người làm song song, hợp đồng API là mốc bàn giao chứ không chỉ là tài liệu kỹ thuật. Backend đã merge giúp TV2 bắt đầu kiểm thử trước khi frontend sẵn sàng, nhưng một PR đã merge chưa có nghĩa là cả luồng đã đạt. Ví dụ, backend có thể chặn đúng hành vi tự duyệt, nhưng nếu trả sai mã lỗi thì frontend và bộ test vẫn nhận một kết quả khác với hợp đồng. Tôi học được rằng cần phân biệt rõ ba mốc: code đã merge, API đã được kiểm thử và luồng tích hợp đã được xác nhận.

### Một quyết định tôi sẽ làm khác nếu làm lại, và vì sao

Tôi sẽ đề xuất coi các ca kiểm thử hợp đồng là điều kiện merge ngay từ A25, thay vì đợi tới lượt kiểm thử tích hợp mới đối chiếu. Tôi sẽ cùng TV2 chọn trước các ca như tự duyệt sự kiện, chuyển chỗ khi hủy đăng ký và chuyển chỗ khi ghi thông báo thất bại. Các ca đó sẽ kiểm cả mã lỗi HTTP lẫn trạng thái cuối trong database và chạy trên CI khi PR thay đổi luồng liên quan. Làm vậy giúp nhóm phát hiện lệch hợp đồng sớm hơn và giảm việc phải sửa rồi kiểm thử lại sát demo.

### Artifact của người khác mà tôi đã nắm được (chuẩn bị viva)

- **TV2 — [Bộ test case](../quality/test-cases.md):** liên hệ ca tự duyệt và ca waitlist với hợp đồng API; phân biệt bằng chứng kiểm thử của TV2 với PR sửa lỗi của tôi.
- **TV5 — [BE PR #28: tích hợp đăng nhập demo](https://github.com/qldapm-hcmut/ticket-system-uni/pull/28):** giải thích cách nhóm dùng chế độ demo để chạy theo vai trò và phân biệt nó với xác thực Google.