# TravelGo — Team Retrospective (Tổng kết 6 tuần)

- **Giai đoạn**: Tuần 6 — Validate & Showcase (*VKU Agile Project Management*)
- **Ngày họp**: `TBD` *(bản nháp tổng hợp ngày 2026-12-18 từ lịch sử Git, `REVIEW.md`, `PHASES_4_9.md` và kết quả kiểm thử)*
- **Người điều phối (Scrum Master)**: `TBD`
- **Người biên soạn tài liệu / BA**: Nguyen Hong (`Chimsedinang605`).
- **Thành viên tham dự**: `TBD` — bổ sung theo danh sách tham dự thực tế.
- **Nguyên tắc buổi họp**: Tập trung vào **quy trình, công cụ và quyết định** — **không đổ lỗi cá nhân** (*Retrospective Prime Directive*).

---

## 1. Bối cảnh 6 tuần (nhìn qua dữ liệu thật)

- **Các mốc chính đã đi qua**:
  1. Khởi tạo thiết kế CSDL & khung 2 repo (`travelgo-api` PR `#1`, `travelgo-app` PR `#1`).
  2. Xây dựng bộ 49 tài liệu BA gốc tại `Chimsedinang605/D-cBA-TravelGo`; Nguyen Hong (`Chimsedinang605`) phụ trách BA và biên soạn tài liệu.
  3. Hoàn thiện MVP đầu cuối (`travelgo-api` PR `#14`, `travelgo-app` PR `#15`) & Spec Kit (`001-save-favorite-places`, 11/12/2026).
  4. Tích hợp SePay Sandbox (`travelgo-api` PR `#16`, `travelgo-app` PR `#17`).
  5. Nhập bộ BA vào `travelgo-app/docs/ba/`, lập bảng đối chiếu gap `REVIEW.md` (17/12/2026) và chốt quyết định `PHASES_4_9.md` (issues `#19–#24`).
  6. Triển khai trọn Phase 4–9 (`travelgo-api` PR `#18`, `travelgo-app` PR `#25`, 17/12/2026).
- **Tổng khối lượng giao nhận**: 38 commits (API) + 93 commits (App) + 49 file BA gốc; 26 bảng, 10 migrations, 7 file unit test (40 cases), 11 file e2e spec.

---

## 2. What Went Well — Những điểm làm tốt

1. **Quyết định cắt phạm vi dứt khoát & nhất quán**: Loại bỏ AI/LLM khỏi sản phẩm (14/11/2026), hoãn booking, không giữ tiền hộ — giúp nhóm nhỏ không bị loãng và giữ được độ hoàn thiện cao cho luồng lõi.
2. **Dùng AI có rào chắn (Spec-driven)**: `.specify/memory/constitution.md`, `AGENTS.md` và `specs/001-save-favorite-places/` giúp kiểm soát stack (NestJS 12 ESM, Expo 58), tránh AI tự ý thêm thư viện hoặc phá quy ước DB.
3. **Vòng đối chiếu BA ↔ Code (`REVIEW.md` → `PHASES_4_9.md`) rất hiệu quả**: Thay vì đoán còn thiếu gì, nhóm so thẳng 20 FR chuẩn với code, mở 6 issue rõ ràng (`#19–#24`) và xử lý dứt điểm các khoảng trống quan trọng (chống tạo trùng chuyến, consent `v1`, quỹ nhóm append-only, polls, nguồn địa điểm, admin audit).
4. **Kỷ luật kỹ thuật tốt ở tầng CSDL & bảo mật**: Toàn bộ thay đổi schema đi qua migration (`synchronize: false`), dùng `bigint` VND, không lưu số dư thừa, hash OTP/session, kiểm chữ ký webhook trên raw body, ghi nhận rõ ràng giới hạn trung thực (không tô hồng).
5. **Làm việc có nhánh & Pull Request**: Mọi đợt lớn đều đi qua PR (`#1, #2, #14, #16, #17, #18` bên API; `#1, #2, #15, #17, #18, #25` bên App) và có Issues theo dõi.

---

## 3. What Didn't Go Well — Những điểm chưa tốt

1. **Lệch nhịp giữa phần "Code" và phần "Minh chứng quy trình"**: Tuần 2–4 rất mạnh (code vượt MVP), nhưng Tuần 1 (phỏng vấn thật, Opportunity Backlog, Opportunity Canvas) và Tuần 5 (CI/CD, deploy, UAT, Release Notes) bị chậm lại đến sát cuối.
2. **Chưa có phỏng vấn sơ cấp & UAT người dùng thật**: Toàn bộ bài toán và persona vẫn dừng ở mức giả thuyết thứ cấp; chưa đo được *Outcome* thực tế.
3. **Thiếu CI/CD và chưa deploy công khai**: Cả 2 repo chưa có `.github/workflows` để tự động chạy lint/build/test trên mỗi PR, và chưa có URL staging/production.
4. **Bỏ sót khác biệt hệ điều hành (Windows vs macOS/Linux)**:
   - `travelgo-api/src/database/seed.ts` dùng `` `file://${process.argv[1]}` `` khiến `yarn seed` im lặng không nạp dữ liệu trên Windows (đã sửa local bằng `pathToFileURL`).
   - `travelgo-api/src/auth/zalo-sender.spec.ts:82` kiểm bit quyền POSIX `0o600` gây fail trên Windows/NTFS (`438` vs `384`).
   - Cảnh báo React hydration ở chế độ dev Expo Web 58 (`web.output: "server"`).
5. **Tài liệu & trạng thái issue hơi chậm đồng bộ ở một vài chỗ**:
   - Bảng phê duyệt §13 của `PRD.md` còn ghi `TBD`.
   - 6 issue Phase 4–9 (`travelgo-app` `#19–#24`) vẫn đang `open` dù PR `#25` đã merge.
   - `12_traceability_matrix.md` dùng bộ đánh số UC cũ lệch với `use-cases/UC-01..UC-11`.
   - Một vài câu trong `AGENTS.md` / `constitution.md` vẫn giữ mô tả MVP cũ ("thông báo ngoài MVP") chưa cập nhật theo `PHASES_4_9.md`.
   - Tài liệu BA tách ở 2 repo (`Chimsedinang605/D-cBA-TravelGo` và `devHieu04/travelgo-app/docs/ba/`) nên dễ bị lệch nếu không đồng bộ.
6. **Chưa gom sớm AI Skills Kit cho đủ 4 vai (PO, BA, Dev, QA)**: Trước Tuần 6 mới chủ yếu có rule cho Dev (`AGENTS.md`, plugin Expo).

---

## 4. Start · Stop · Continue

| Nhóm | Nội dung cụ thể |
|---|---|
| **START** *(Bắt đầu làm)* | • Thiết lập **GitHub Actions CI** (lint + build + unit test) ngay từ Tuần 1 của Sprint.<br>• Deploy bản staging sớm từ cuối Tuần 3 để cả nhóm & người test mở được bằng link.<br>• Tổ chức phỏng vấn *The Mom Test* và UAT nhỏ (3–5 người) ngay khi có prototype/MVP.<br>• Duy trì kiểm thử cross-platform (Linux + Windows) trong CI.<br>• Đóng/cập nhật GitHub Issues tự động qua `Closes #XX` trong PR và giữ 1 bảng *Release Notes* + *Defect Log*. |
| **STOP** *(Dừng làm)* | • Dồn toàn bộ tài liệu nghiệm thu, slide, retro và kiểm chứng người dùng sang tuần cuối.<br>• Sửa tài liệu BA song song ở 2 repo khác nhau mà không có bước đồng bộ rõ.<br>• Đánh số trùng mã UC/US giữa các file tài liệu khác nhau. |
| **CONTINUE** *(Tiếp tục phát huy)* | • Giữ nguyên tắc trung thực dữ liệu: không bịa số liệu nghiên cứu, ghi rõ giới hạn sandbox.<br>• Giữ `constitution.md`, `AGENTS.md`, Spec Kit và mở rộng **AI Skills Kit** 4 vai.<br>• Chạy vòng đối chiếu `REVIEW.md` định kỳ cuối mỗi Sprint/Phase.<br>• Mọi thay đổi DB đi qua TypeORM migration và bảo toàn bất biến ở tầng DB/service. |

---

## 5. Action Items — Kế hoạch hành động cụ thể

| # | Hành động | Liên quan vấn đề | Người phụ trách | Hạn hoàn thành | Trạng thái |
|---|---|---|---|---|---|
| 1 | Đồng bộ các file Tuần 6 (SDLC index, AI Skills Kit, Value Assessment, Presentation, Retro) sang `devHieu04/travelgo-app/docs/ba/` (nếu nộp repo đó) | Lệch 2 repo tài liệu | `TBD` | `TBD` | Chưa làm |
| 2 | Commit bản sửa `pathToFileURL` trong `travelgo-api/src/database/seed.ts` | Lỗi seed trên Windows | `TBD` | `TBD` | Đã sửa local, chưa commit |
| 3 | Chạy lại bộ 11 file e2e (`SMS_PROVIDER=none DB_DATABASE=travelgo_e2e yarn test:e2e`) sau Phase 4–9 và lưu kết quả | Thiếu báo cáo e2e mới nhất | `TBD` | `TBD` | Chưa làm |
| 4 | Đóng/comment 6 issue Phase 4–9 (`travelgo-app` `#19–#24`) và điền tên bảng phê duyệt §13 `PRD.md` | Trạng thái issue/doc chưa đồng bộ | `TBD` | `TBD` | Chưa làm |
| 5 | Thêm GitHub Actions CI chạy `lint`, `build`, `test`, `typecheck` cho cả 2 repo | Thiếu CI/CD | `TBD` | `TBD` | Chưa làm |
| 6 | Deploy bản staging (API + Postgres + Expo Web/EAS) | Chưa có Deployed MVP | `TBD` | `TBD` | Chưa làm |
| 7 | Thực hiện phỏng vấn 6–8 người + UAT 4 tác vụ theo `13_interview_research_plan.md` và cập nhật `product-value-assessment.md` | Thiếu Outcome & UAT | `TBD` | `TBD` | Chưa làm |
| 8 | Xử lý test `zalo-sender.spec.ts:82` trên Windows và kiểm tra diff hydration web Expo 58 | Known issues dev | `TBD` | `TBD` | Chưa làm |

---

## 6. Ghi chú cá nhân / Đóng góp thêm của nhóm *(điền trong buổi họp)*
- **Điểm tự hào nhất của mỗi thành viên**: `TBD`
- **Thứ tốn thời gian nhất ngoài dự kiến**: `TBD`
- **Mức độ hài lòng chung của nhóm (1–5)**: `TBD`
