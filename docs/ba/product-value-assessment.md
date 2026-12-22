# TravelGo — Đánh giá giá trị sản phẩm (Product Value Assessment)

- **Giai đoạn**: Tuần 6 — Validate & Showcase (*VKU Agile Project Management*)
- **Ngày lập**: 2026-12-18
- **Trạng thái**: Bản nháp trình bày — **chưa có dữ liệu đo lường từ người dùng thật / UAT** *(cần PO & nhóm rà soát trước khi chốt)*
- **Phạm vi đối chiếu**:
  - Backend: `devHieu04/travelgo-api` (`main` @ `5d1abdc`)
  - Frontend: `devHieu04/travelgo-app` (`main` @ `81200c2`)
  - Tài liệu BA: `Chimsedinang605/D-cBA-TravelGo` (`docs/ba/`) & `devHieu04/travelgo-app/docs/ba/` (`REVIEW.md`, `PHASES_4_9.md`)

> **Nguyên tắc trung thực**: Tài liệu này **không tự điền số liệu phỏng vấn, khảo sát hay tỷ lệ UAT chưa thực hiện**. Mọi chỉ số *Outcome* chưa có dữ liệu đo đều được đánh dấu rõ ràng là `Chưa đo (TBD)`.

---

## 1. Tóm tắt điều hành (Executive Summary)

Sau 6 tuần, nhóm đã xây dựng được **sản phẩm MVP hoạt động đầu cuối và mở rộng sang Phase 4–9** — giải quyết về mặt **chức năng** bài toán cốt lõi: tập trung *lịch trình – thành viên – ngân sách/quỹ nhóm* vào một ứng dụng duy nhất cho người "gánh team" đi du lịch nội địa.

Tuy nhiên, xét theo chuẩn **Product Value** (*Outcome*, không chỉ *Output*):
- **Output (đã đạt mạnh)**: 2 repo hoạt động, 26 bảng PostgreSQL, 10 migrations, bộ tài liệu BA + Spec Kit, unit/e2e test, cùng đầy đủ luồng chính + Phase 4–9.
- **Outcome (chưa được chứng minh bằng dữ liệu thật)**: Vì sản phẩm **chưa deploy công khai**, **chưa có phỏng vấn sơ cấp** (6–8 người) và **chưa chạy UAT trên người dùng thật**, nhóm **chưa thể kết luận định lượng** rằng TravelGo rút ngắn được bao nhiêu phần trăm thời gian điều phối hay giảm bao nhiêu tranh cãi tiền bạc.

---

## 2. Phân biệt Output đã đạt vs Outcome mục tiêu

### A. Output — Nhóm đã bàn giao những gì? *(đã kiểm chứng)*
| Hạng mục | Bằng chứng cụ thể |
|---|---|
| Kiến trúc & mã nguồn | `travelgo-api` (38 commits, 6 merge PRs) + `travelgo-app` (93 commits, 6 merge PRs) |
| Cơ sở dữ liệu | 26 entities (26 bảng), 10 TypeORM migrations (`synchronize: false`), dữ liệu seed idempotent (7 điểm đến, 27 địa điểm, 5 lịch trình mẫu, 4 dịp lễ) |
| Tính năng MVP | OTP đăng nhập/phiên, khám phá danh mục, Yêu thích offline (`expo-sqlite`/IndexedDB), tạo/sửa/chốt/sao chép chuyến, thành viên chưa có tài khoản + link mời riêng (`target_member_id`), lịch trình theo `day_index`, hành lý, cảnh báo dịp lễ, sổ chi, chia tiền, gợi ý ít lần chuyển khoản nhất, VietQR (NAPAS/EMVCo), biên lai |
| Tính năng mở rộng (Phase 4–9) | Quỹ nhóm append-only (`fund_entries`), quyền Editor + bình chọn có thời hạn (`trip_polls`) + thông báo (`trip_notices`), bản đồ OpenStreetMap + nguồn gốc địa điểm + báo sai, đồng ý điều khoản `v1` + chống tạo trùng chuyến (`creation_key`) + OTP Zalo CLI tùy chọn, Admin Web (`/admin`, tách quyền Admin/Operator + `admin_audit`), lịch trình offline read-only 24h + nhật ký ảnh + chia sẻ vị trí tạm thời 15/60 phút, đối soát SePay Sandbox (`TG` / `QG`) |
| Kiểm thử & chất lượng | API: 7 file unit test (**39/40 pass** trên Windows ngày 18/12/2026; 1 fail `zalo-sender.spec.ts:82` do bit quyền POSIX `0o600`), 11 file e2e spec (`≥37` khai báo; bản `098d75d` trước Phase 4–9 ghi nhận 30/30 e2e pass trong `REVIEW.md`), `oxlint` 0 lỗi. App: `tsc --noEmit` pass sau khi dọn `.expo/types/router.d.ts` cũ |
| Tài liệu & quy trình | 49 file BA gốc + `REVIEW.md` + `PHASES_4_9.md`, Spec Kit (`constitution.md`, `specs/001-save-favorite-places/`), 19 issues app + 12 issues API |

### B. Outcome — Giá trị thực tế đối chiếu theo `PRD.md` §5 & `01_product_scope_and_problem.md`
| Nhóm chỉ số | Định nghĩa / Cách đo | Nguồn dữ liệu trong hệ thống | Baseline | Mục tiêu | Kết quả hiện tại |
|---|---|---|---|---|---|
| **Kích hoạt (Activation)** | Tỷ lệ người dùng tạo chuyến và lưu lịch trình đầu tiên | `trips`, `itinerary_items` | `TBD` | `TBD` | `Chưa đo` *(chưa có người dùng thật)* |
| **Cộng tác (Collaboration)** | Tỷ lệ chuyến có ≥2 thành viên hoạt động | `trip_members` (`removed_at IS NULL`) | `TBD` | `TBD` | `Chưa đo` |
| **Tốc độ lập kế hoạch** | Thời gian từ `trips.created_at` đến `trips.finalized_at` | Cột `trips.finalized_at` đã thiết kế sẵn | `TBD` | `TBD` | `Chưa đo` |
| **Giá trị lịch trình mẫu (Giả định a2)** | Tỷ lệ chuyến tạo từ mẫu (`source_template_id`) & tỷ lệ điểm được giữ lại/sửa/bỏ | `trips.source_template_id`, `itinerary_items.source_template_item_id` | `TBD` | `TBD` | `Chưa đo` |
| **Tài chính minh bạch** | Tỷ lệ khoản chi có người trả & phân bổ rõ; tổng phần chia khớp 100% | `expenses`, `expense_shares` (kiểm trong transaction), `fund_entries` | `TBD` | `TBD` | `Chưa đo trên người dùng thật` *(bất biến được cưỡng chế bởi code/DB)* |
| **Khám phá** | Tỷ lệ xem chi tiết địa điểm → thêm vào lịch trình | Sự kiện UI *(chưa gắn analytics)* | `TBD` | `TBD` | `Chưa có instrumentation` |
| **Khả dụng (Usability / UAT)** | Tỷ lệ hoàn thành 4 tác vụ mẫu trong `13_interview_research_plan.md` | Biên bản UAT | `TBD` | `TBD` | `Chưa chạy UAT` |

---

## 3. So sánh TravelGo với cách làm hiện tại của nhóm bạn

| Khía cạnh | Cách làm thủ công (Zalo + Maps + TikTok + Excel) | TravelGo (trạng thái hiện tại) | Đánh giá trung thực |
|---|---|---|---|
| **Tập trung thông tin** | Phân tán 4–5 ứng dụng; tin nhắn bị trôi | Gom chung lịch trình, thành viên, hành lý, chi tiêu, quỹ, nhật ký trong 1 chuyến | **Mạnh hơn** |
| **Bạn chưa cài app** | Vẫn ghi tên vào Excel được | Thêm thành viên theo tên (`user_id = NULL`), sau này gắn tài khoản qua link mời riêng | **Giữ được sự linh hoạt như Excel** |
| **Đổi ngày khởi hành** | Phải sửa tay từng dòng ngày | Chỉ đổi `trips.start_date` (nhờ `day_index`) | **Mạnh hơn** |
| **Bình chọn nhóm** | Poll Zalo tách rời khỏi lịch trình | Poll có nhiều lựa chọn, có hạn, owner chốt ngay trong chuyến | **Mạnh hơn** *(chưa có push notification)* |
| **Chia tiền & quỹ nhóm** | Dễ sai công thức Excel, khó đối chiếu ai sửa | `bigint` VND, không lưu số dư (tính lúc đọc), gợi ý ít lần chuyển khoản nhất, quỹ append-only tách khỏi nợ cá nhân | **Mạnh hơn về độ tin cậy dữ liệu** |
| **Thanh toán & xác minh** | Chuyển khoản tay + gửi ảnh chụp bill vào nhóm | Sinh VietQR chuẩn NAPAS/EMVCo; SePay mới ở **Sandbox (Test Mode)** | **Gần tương đương** *(chưa đối soát ngân hàng thật)* |
| **Dữ liệu địa điểm & đặt phòng** | Google Maps / Booking / Agoda rất phong phú | 27 địa điểm seed (mới 2 điểm có `source_url`), chưa đặt phòng | **Yếu hơn rõ rệt** *(đúng với giới hạn MVP)* |
| **Gửi OTP / thông báo đẩy** | Không cần (dùng Zalo sẵn) | OTP ở dev (`SMS_PROVIDER=log`) hoặc Zalo `zca-js` không chính thức; chỉ có thông báo trong app | **Cần hoàn thiện trước khi mở rộng** |

---

## 4. Đánh giá các quyết định phạm vi (Scope Trade-offs)

1. **Loại bỏ AI/LLM khỏi sản phẩm** *(14/11/2026)*:
   - *Giá trị đạt được*: Tránh hoàn toàn rủi ro AI bịa địa điểm/giá/giờ mở cửa, giảm 0 chi phí API LLM, tập trung 100% công sức vào tính đúng đắn của lịch trình & sổ tiền.
   - *Đánh đổi*: Kém "hào nhoáng" ở bước gợi ý nhanh so với app có AI chat; bù lại bằng 5 lịch trình mẫu biên soạn sẵn và chức năng sao chép chuyến cũ.
2. **Không giữ tiền / không làm ví điện tử**:
   - *Giá trị đạt được*: Tránh rủi ro pháp lý trung gian thanh toán và trách nhiệm giữ tiền hộ; vẫn hỗ trợ VietQR và mô phỏng đối soát SePay Sandbox.
   - *Đánh đổi*: Cần chủ chuyến/thành viên xác nhận giao dịch thủ công khi chạy thực tế.
3. **Tạm dừng đặt chỗ (Booking) & đánh giá cộng đồng**:
   - *Giá trị đạt được*: Không cam kết sai giá/phòng trống khi chưa có hợp đồng OTA/API.
   - *Đánh đổi*: Người dùng vẫn phải thoát ra ngoài để đặt phòng/vé.

---

## 5. Giới hạn & rủi ro lớn nhất ảnh hưởng đến giá trị hiện tại

| Mức độ | Rủi ro / Giới hạn | Tác động tới người dùng | Hướng xử lý đề xuất |
|---|---|---|---|
| **Cao** | Chưa deploy public (chỉ chạy local) | Chưa gửi được cho bạn bè dùng thử | Deploy API (Docker/Cloud + Postgres) và Web/App (Expo EAS) |
| **Cao** | Chưa có SMS Brandname / ZNS chính thức (`zca-js` là thư viện không chính thức) | Tài khoản gửi Zalo có thể bị hạn chế; chưa onboard người dùng đại trà | Đăng ký SMS/ZNS chính thức trước khi mở public |
| **Cao** | Dữ liệu địa điểm ít (27 điểm, phần lớn chưa có `source_url`/`data_verified_at`) | Giá trị bước Khám phá còn hạn chế | Nhập nguồn đối tác/chính thức hoặc vận hành kiểm duyệt qua `/admin` |
| **Trung bình** | Chưa có kết quả phỏng vấn & UAT thật | Chưa chắc luồng UI đã mượt với người lần đầu dùng | Chạy phỏng vấn 6–8 người + UAT 4 tác vụ theo `13_interview_research_plan.md` |
| **Trung bình** | Chỉ có thông báo trong app, chưa có push/email | Thành viên dễ bỏ lỡ hạn bình chọn/góp quỹ | Bổ sung Expo Notifications / email ở Giai đoạn 2 |
| **Trung bình** | Chưa có nội dung Điều khoản & Chính sách bảo mật `v1` được duyệt | Đã lưu `consentVersion: "v1"` ở DB nhưng thiếu văn bản pháp lý chính thức | Soạn và duyệt văn bản trước khi phát hành |
| **Thấp** | Vị trí lưu trong RAM 1 tiến trình; ảnh nhật ký lưu trực tiếp | Không scale ngang nhiều instance API | Chuyển sang Redis (TTL) + Object Storage (S3/R2) khi mở rộng |
| **Thấp** | Khác biệt nhỏ trên Windows (`seed.ts` `pathToFileURL`, `zalo-sender.spec.ts` `0o600`) và cảnh báo React hydration ở dev SSR web | Ảnh hưởng trải nghiệm dev trên Windows | Commit bản sửa `seed.ts`, kiểm tra diff hydration & phân tách kiểm tra quyền POSIX |

---

## 6. Kế hoạch đo lường giá trị trong 2 tuần tiếp theo (nếu triển khai tiếp)

1. **Bước 1 — Kiểm chứng định tính (3–5 ngày)**: Phỏng vấn 6–8 người theo đúng `13_interview_research_plan.md` (*The Mom Test*) để chốt hoặc bác bỏ các giả thuyết `BN-01..05`.
2. **Bước 2 — UAT có hướng dẫn (3 ngày)**: Nhờ 3–5 người ngoài nhóm thực hiện trọn 4 tác vụ (tạo chuyến Đà Nẵng 3N2Đ, thêm quán ăn, đổi thứ tự, xem tổng dự kiến + ghi khoản chi & góp quỹ) → ghi thời gian hoàn thành, tỷ lệ thành công, lỗi và điểm do dự.
3. **Bước 3 — Chốt baseline & chạy thử 1 chuyến thật**: Deploy bản staging, chọn 1–2 nhóm bạn đi chơi thật trong 1–2 tuần, đọc dữ liệu trực tiếp từ `trips.finalized_at`, `source_template_id`, `trip_members`, `expenses`, `fund_entries` để thiết lập baseline và mục tiêu cho Release 2.

---

## 7. Phê duyệt *(nhóm tự điền)*

| Vai trò | Họ tên | Trạng thái | Ngày |
|---|---|---|---|
| Product Owner (PO) | `TBD` | Chờ duyệt | `TBD` |
| Business Analyst (BA) | `TBD` | Bản nháp | `2026-12-18` |
| Tech Lead | `TBD` | Chờ rà soát số liệu kỹ thuật | `TBD` |
| QA | `TBD` | Chờ bổ sung kết quả e2e/UAT | `TBD` |
