# TravelGo — Bài thuyết trình tổng kết (Final Presentation)

- **Học phần**: VKU — Agile Project Management (6 tuần)
- **Thời lượng chuẩn**: **8–10 phút** *(+ 5–10 phút Q&A)*
- **Định dạng**: 12 slide (ngăn cách bằng `---`, sẵn sàng dán vào PowerPoint / Canva / Google Slides hoặc xuất bằng Marp).
- **Gợi ý phân vai (3 người)**:
  - **Người 1 (PO/BA)**: Slide 1, 2, 3, 10, 12 *(~3 phút)*
  - **Người 2 (Tech/BE)**: Slide 4, 5, 8 *(~2.5 phút)*
  - **Người 3 (FE/QA)**: Slide 6–7 (Live Demo), 9, 11 *(~4 phút)*
  *(Nếu 1 người nói hết: đi theo đúng thứ tự Slide 1 → 12, giữ Live Demo gọn trong 3 phút.)*

> **Lưu ý trước khi chiếu**: Thay các ô `[TBD]` bằng tên thành viên, ngày trình bày và chụp sẵn ảnh giao diện Stitch/Figma + quay 1 clip backup 2 phút.

---

## Slide 1 — Trang bìa *(0:00 – 0:20)*

# TravelGo
### Lập lịch trình & quản lý ngân sách chung cho chuyến du lịch nhóm trong nước

- **Học phần**: Agile Project Management · VKU (Đà Nẵng)
- **Khẩu hiệu**: *Discover a problem. Create a product. Prove its value.*
- **Nhóm thực hiện**: `[TBD — Tên các thành viên & vai trò PO / BA / UX / Dev / QA]`
- **Mentor**: `[TBD]` · **Ngày**: `[TBD]`
- **Repos**: `devHieu04/travelgo-app` · `devHieu04/travelgo-api` · `Chimsedinang605/D-cBA-TravelGo`

**Gợi ý visual**: Logo TravelGo + ảnh mockup 1 màn hình trang chủ (màu chủ đạo `#00685f` / `#faf8ff`).

**Speaker Notes**:
> Xin chào thầy và các bạn. Hôm nay nhóm em trình bày **TravelGo** — sản phẩm do nhóm xây dựng trong 6 tuần của chương trình Agile Project Management tại VKU, giúp người "gánh team" lên lịch trình và quản lý ngân sách chung cho các chuyến du lịch nhóm trong nước.

---

## Slide 2 — Vấn đề & Người dùng mục tiêu *(0:20 – 1:10)*

### Nỗi đau của người "gánh team"

- **Trước TravelGo** — 1 chuyến đi nhưng phải dùng **4–5 công cụ rời rạc**:
  - Tìm quán trên TikTok / Facebook → Ghim trên Google Maps → Vote trong Zalo → Ghi tiền trên Excel → Gửi ảnh bill chuyển khoản.
- **Hệ quả**:
  - Tốn nhiều thời gian điều phối, tin nhắn bị trôi.
  - Khó thống nhất địa điểm và khó theo dõi lịch mới nhất.
  - Dễ nhầm lẫn, tranh cãi khi chia tiền cuối chuyến.
- **Người dùng mục tiêu** *(proto-persona)*:
  - **Người tổ chức ("gánh team")**: tạo chuyến, dựng lịch, giữ quỹ, chốt tiền.
  - **Thành viên / Editor**: xem lịch, đề xuất, bình chọn, theo dõi phần đóng/chi.
  - **Khách**: khám phá điểm đến & lưu Yêu thích mà không bị ép đăng nhập.

> *Trạng thái nghiên cứu: giả thuyết từ nghiên cứu thứ cấp; nhóm đã lập kế hoạch phỏng vấn The Mom Test (6–8 người) để kiểm chứng.*

**Gợi ý visual**: Sơ đồ "5 app rời rạc (rối)" → mũi tên → "1 không gian TravelGo (gọn)".

**Speaker Notes**:
> Chắc ai từng đứng ra tổ chức chuyến Đà Lạt hay Đà Nẵng cho nhóm bạn đều hiểu cảnh phải nhảy qua 4–5 app khác nhau. Vấn đề không phải thiếu công cụ tìm quán, mà là **lịch trình, ý kiến và tiền bạc bị tách rời nhau**. Em cũng xin nói trung thực: các pain point và persona hiện đang là **giả thuyết thứ cấp** — nhóm đã viết sẵn kế hoạch phỏng vấn theo *The Mom Test* nhưng chưa thu thập xong dữ liệu phỏng vấn thật nên không tự bịa số liệu khảo sát.

---

## Slide 3 — Tầm nhìn, Giá trị & Quyết định cắt phạm vi *(1:10 – 2:00)*

### Một luồng thống nhất: Lịch trình – Thành viên – Tiền bạc

- **Tầm nhìn**: Giúp nhóm bạn dựng lịch trình chung và quản lý ngân sách/quỹ minh bạch mà không mất nhiều ngày điều phối.
- **Giá trị khác biệt**: Liên kết trực tiếp hoạt động lịch trình ↔ chi tiêu/quỹ nhóm ↔ thành viên (kể cả bạn chưa cài app).
- **3 quyết định "KHÔNG LÀM" có chủ đích (Product Thinking)**:
  1. **Không giữ tiền / không làm ví điện tử** → tránh rủi ro pháp lý; chỉ ghi sổ, tạo VietQR cục bộ & mô phỏng SePay Sandbox.
  2. **Không đặt phòng (booking) / đánh giá cộng đồng** → cần hợp đồng OTA/API tồn chỗ thực (hoãn Giai đoạn 2–3).
  3. **Không tích hợp AI/LLM trong sản phẩm** *(chốt 14/11/2026)* → tránh bịa địa điểm/giá & chi phí API; thay bằng lịch trình mẫu & quy tắc cố định.

**Gợi ý visual**: Bảng 2 cột `Làm (MVP + Phase 4–9)` vs `Chủ động không làm (kèm lý do)`.

**Speaker Notes**:
> Về mặt Product Thinking, nhóm em chọn nói rõ **3 thứ mình KHÔNG làm**: không giữ tiền hộ, không booking khi chưa có hợp đồng đối tác, và **không nhúng AI/LLM vào sản phẩm** theo quyết định ngày 14/11/2026. Lưu ý: nhóm vẫn dùng AI **xuyên suốt quy trình làm phần mềm (AI-assisted SDLC)** — em sẽ trình bày ở Slide 8 — còn trong sản phẩm, dùng lịch trình mẫu và quy tắc cố định giúp dữ liệu đáng tin cậy và tránh AI bịa giờ mở cửa hay giá cả.

---

## Slide 4 — Kiến trúc hệ thống & Tech Stack *(2:00 – 2:50)*

### Tách 2 repo độc lập · Chung 1 bộ BA & Hiến chương

```mermaid
flowchart LR
  App["travelgo-app\nExpo SDK 58 · RN 0.88\nReact 19 · Expo Router"] -->|REST API + Bearer| API["travelgo-api\nNestJS 12 ESM\nTypeScript 6 · TypeORM"]
  App -.->|Offline Favorites| Local["expo-sqlite / IndexedDB"]
  App -.->|Map| OSM["OpenStreetMap"]
  App -.->|Local QR| VQR["VietQR (NAPAS/EMVCo)"]
  API --> DB[("PostgreSQL 17\n26 bảng · 10 migrations")]
  API -.->|Test Mode webhook| SePay["SePay Sandbox"]
  API -.->|Optional CLI OTP| Zalo["Zalo (zca-js, AES-256-GCM)"]
  Admin["Admin Web (/admin)"] --> API
```

- **Tại sao tách 2 repo?** Hai runtime/dependency graph khác nhau (NestJS ESM vs Expo Metro), dễ tách PR & deploy độc lập; đồng bộ qua `docs/ba/`, `constitution.md` và hợp đồng API.
- **Số liệu hiện tại**: **26 entities**, **10 migrations**, **7 điểm đến · 27 địa điểm · 5 lịch trình mẫu · 4 dịp lễ**.

**Speaker Notes**:
> Về kiến trúc, nhóm tách `travelgo-app` (Expo 58 chạy được Android, iOS và Web) và `travelgo-api` (NestJS 12 ESM + PostgreSQL 17). Hai bên giao tiếp qua REST API với Bearer token. Danh sách Yêu thích lưu cục bộ bằng SQLite trên điện thoại và IndexedDB trên web; mã VietQR được sinh ngay trên máy; phần thanh toán SePay chỉ chạy ở Sandbox Test Mode, và kênh OTP Zalo qua `zca-js` là tùy chọn cho tài khoản thử.

---

## Slide 5 — 5 quyết định thiết kế kỹ thuật đáng chú ý *(2:50 – 3:50)*

### Engineering Excellence — Không làm "cho chạy tạm"

| # | Quyết định thiết kế | Lý do |
|---|---|---|
| 1 | **Tiền gắn `trip_members`, không gắn `users`** | Thêm tên & chia tiền trước khi bạn cài app; mở link mời riêng (`target_member_id`) là nhận đúng lịch sử tiền |
| 2 | **`day_index` thay cho ngày lịch cố định** | Dời ngày đi hay sao chép chuyến chỉ sửa đúng 1 cột `trips.start_date` |
| 3 | **Tiền `bigint` VND & không lưu cột số dư** | Tránh sai số float & lệch dữ liệu; số dư và gợi ý "ít lần chuyển nhất" tính lúc đọc (`ledger.ts`) |
| 4 | **Quỹ nhóm (`fund_entries`) append-only** | Xác nhận/từ chối/đảo khoản tạo bút toán mới; tách bạch với nợ cá nhân để **không tính tiền 2 lần** |
| 5 | **Ràng buộc DB + bảo mật biên API** | `DEFERRABLE INITIALLY DEFERRED` cho FK tiền; chống tạo trùng chuyến (`creation_key`); OTP HMAC-SHA256, session SHA-256, SePay HMAC raw body, tách `ADMIN_KEY` / `OPERATOR_KEY` + `admin_audit` |

**Speaker Notes**:
> Đây là 5 quyết định kỹ thuật nhóm tâm đắc nhất. Thứ nhất, tiền gắn vào `trip_members` chứ không phải `users`, nên người gánh team vẫn chia tiền được cho bạn chưa cài app; khi bạn nhận link mời riêng sẽ khớp đúng lịch sử. Thứ hai, dùng `day_index` để đổi ngày đi không phải sửa từng hoạt động. Thứ ba, tiền lưu `bigint` đồng VND và không lưu cột số dư để đảm bảo một nguồn sự thật duy nhất. Thứ tư, quỹ nhóm ghi nối tiếp append-only, tách hẳn khỏi khoản ứng cá nhân để không bị tính tiền 2 lần. Cuối cùng, ràng buộc và kiểm quyền đặt ở tầng DB và server API — không tin dữ liệu từ client.

---

## Slide 6 — Hành trình & Kịch bản Live Demo *(3:50 – 4:10)*

### Câu chuyện demo: "Nhóm 3 bạn đi Đà Nẵng 3N2Đ"

1. **Khách (chưa đăng nhập)**: Mở app → Khám phá địa điểm + bản đồ OpenStreetMap + nguồn gốc → Lưu Yêu thích cục bộ.
2. **Đăng nhập OTP**: Nhập SĐT → tick đồng ý `v1` → nhập OTP từ log dev → cập nhật STK ngân hàng.
3. **Tạo chuyến & Lịch trình**: Tạo Đà Nẵng 3N2Đ → nạp **lịch trình mẫu** → xem **cảnh báo dịp lễ** → hành lý.
4. **Mời bạn & Cộng tác**: Thêm bạn chưa có app + tạo link mời → tạo **Bình chọn (Polls)** → xem **Thông báo**.
5. **Tiền nong**: Ghi khoản chi (chia đều/riêng) → xem gợi ý chuyển khoản + **VietQR** → mở **Quỹ nhóm** (đóng góp, chi quỹ, đóng quỹ).
6. **Trong chuyến & Admin**: Nhật ký ảnh & vị trí tạm thời (15/60p) → Lịch offline 24h → Admin Web (`/admin`).

*(Chuyển sang màn hình Live Demo `http://localhost:8081` — ~3 phút)*

**Speaker Notes**:
> Thay vì click menu từng nút, em xin demo theo một câu chuyện thực tế: nhóm 3 bạn đi Đà Nẵng 3 ngày 2 đêm, đi qua 6 chặng từ lúc tìm điểm đến cho tới khi chốt tiền cuối chuyến.

---

## Slide 7 — Bản đồ tính năng (Backup nếu lỗi mạng) *(trong lúc demo)*

### MVP + 6 giai đoạn mở rộng (Phase 4–9)

| Giai đoạn | Tính năng đã triển khai | PR |
|---|---|---|
| **MVP** | Auth OTP, chuyến đi, thành viên/link mời, lịch trình + mẫu, hành lý, cảnh báo lễ, sổ chi, chia tiền, VietQR, biên lai, Yêu thích offline | API `#14` · App `#15` |
| **SePay** | Đối soát chuyển khoản nợ sandbox (mã `TG`), webhook HMAC-SHA256 idempotent | API `#16` · App `#17` |
| **BA Review** | Nhập 49 file BA, rà soát 20 FR chuẩn (`REVIEW.md`), chốt `PHASES_4_9.md` | API `#17` · App `#18` |
| **Phase 4–9** | Quỹ nhóm (`QG`), Editor + Polls + Thông báo, OpenStreetMap + nguồn + báo sai, Consent `v1` + Zalo OTP CLI, Admin Web (`/admin`), Offline 24h + Nhật ký ảnh + Vị trí | API `#18` · App `#25` |

**Gợi ý visual**: Chèn 4–6 ảnh chụp màn hình thật của app (Trang chủ, Địa điểm/Map, Lịch trình, Sổ chi/VietQR, Quỹ nhóm, Admin Web).

**Speaker Notes**:
> *(Slide dự phòng nếu demo gặp sự cố; nếu demo mượt thì lướt nhanh 10 giây để chốt tổng thể phạm vi từ MVP lên Phase 4–9.)*

---

## Slide 8 — Quy trình Agile & AI-Assisted SDLC *(7:10 – 8:00)*

### Dùng AI có kỷ luật, không "vibe-code"

- **Hiến chương & rào chắn cho AI**:
  - `.specify/memory/constitution.md`: 5 nguyên tắc bắt buộc (giữ stack, tái sử dụng, đổi DB qua migration, bảo vệ dữ liệu, test trước khi bàn giao).
  - `AGENTS.md` ở cả 2 repo: buộc AI tra tài liệu đúng version NestJS 12 / Expo 58, cấm tự thêm tính năng ngoài phạm vi.
  - `.claude/settings.json`: kích hoạt plugin chính thức `expo@claude-plugins-official`.
  - **AI Skills Kit (4 vai)**: `docs/ba/ai-skills-kit/` (`PO`, `BA`, `Dev`, `QA`) — chuẩn `SKILL.md` tái sử dụng được.
- **Vòng lặp kiểm soát & Agile**:
  - **Git & PR**: `travelgo-api` (38 commits, 6 merge PRs, 12 issues) · `travelgo-app` (93 commits, 6 merge PRs, 19 issues).
  - **Gap Review → Iteration**: `REVIEW.md` (17/12) phát hiện khoảng trống → mở 6 issues (`#19–#24`) → chốt `PHASES_4_9.md` → merge PR `#18` / `#25`.

**Speaker Notes**:
> Để AI không tự sinh code sai stack hay vượt phạm vi, nhóm đặt hiến chương `constitution.md` và `AGENTS.md` làm rào chắn, dùng Spec Kit cho đặc tả (`specs/001-save-favorite-places/`), và đóng gói bộ AI Skills Kit cho đủ 4 vai PO, BA, Dev, QA. Nhờ quy trình rà soát `REVIEW.md`, nhóm tự soi được 20 FR chuẩn với code thực tế, mở 6 issue và hoàn thiện liền mạch Phase 4–9 qua Pull Request.

---

## Slide 9 — Kiểm thử & Chất lượng *(8:00 – 8:40)*

### Kết quả thực tế & những lỗi đã ghi nhận

| Hạng mục | Kết quả | Ghi chú / Môi trường |
|---|---|---|
| API Lint (`oxlint --type-aware`) | **PASS** (0 lỗi, 0 warning) | 111 file (18/12/2026) |
| API Unit test (`vitest`) | **39 / 40 PASS** | 7 file; 1 fail `zalo-sender.spec.ts:82` trên Windows (NTFS trả `0o666` thay vì `0o600`) |
| API E2E test (`test:e2e`) | **11 file spec** (`≥37` tests) | Bản `098d75d` (trước Phase 4–9): 30/30 pass (`REVIEW.md`); **chưa chạy lại sau Phase 4–9 trên máy hiện tại** |
| App Typecheck (`tsc --noEmit`) | **PASS** | Sau khi xóa `.expo/types/router.d.ts` cũ trước khi pull |
| Test Matrix & vai kiểm thử | **464 dòng** (`test-matrix.md`) | 5 vai: `GUEST`, `U-OWNER`, `U-MEMBER`, `U-OUTSIDE`, `CAT-TEST` |

- **Known Issues ghi nhận trung thực**:
  1. `zalo-sender.spec.ts:82` kiểm quyền POSIX `0o600` trên Windows.
  2. `seed.ts` dùng `file://${process.argv[1]}` không khớp trên Windows → đã sửa sang `pathToFileURL` *(chờ commit)*.
  3. Cảnh báo React hydration ở chế độ dev Expo Web 58 (`web.output: "server"`), không làm sập app.

**Speaker Notes**:
> Về kiểm thử, nhóm trình bày đúng thực tế những gì đã chạy và chưa chạy. API pass `oxlint` 0 lỗi và 39/40 unit test trên Windows — 1 test fail là kiểm tra bit quyền file POSIX `0o600` vì Windows NTFS luôn trả `0o666`. Bộ 11 file e2e cần chạy lại trên DB `travelgo_e2e` sau Phase 4–9. App pass typecheck sạch.

---

## Slide 10 — Đánh giá giá trị (Output vs Outcome) *(8:40 – 9:10)*

### Thành thật về những gì đã đạt và chưa đo được

- **Output (đã làm được)**: Sản phẩm chạy đầy đủ MVP + Phase 4–9, 26 bảng, 10 migration, kiến trúc sạch, tài liệu BA & Spec Kit chi tiết.
- **Outcome (chưa đo được)**:
  - Đã chuẩn bị sẵn cột đo trong DB (`trips.finalized_at`, `source_template_id`, `source_template_item_id`).
  - **Chưa có số liệu thực** vì chưa deploy public, chưa chạy phỏng vấn 6–8 người và chưa chạy UAT người dùng ngoài nhóm.
- **Điểm cần hoàn thiện trước khi ra người dùng thật**:
  - SMS Brandname / ZNS chính thức (thay `zca-js` không chính thức).
  - Deploy công khai + CI/CD tự động (`.github/workflows`).
  - Văn bản Điều khoản & Chính sách bảo mật `v1` được duyệt.

**Speaker Notes**:
> Đúng tinh thần Tuần 6 — phân biệt *Output* và *Outcome*: về Output, nhóm đã hoàn thành phần mềm chạy được với độ hoàn thiện kỹ thuật tốt. Nhưng về Outcome, nhóm chưa dám khẳng định đã giảm được bao nhiêu phần trăm thời gian vì chưa có UAT và người dùng thật. Nhóm đã gắn sẵn các trường đo như `finalized_at` và `source_template_id` để đo ngay khi triển khai thực tế.

---

## Slide 11 — Retrospective (Bài học sau 6 tuần) *(9:10 – 9:40)*

### Nhìn lại quy trình — Tập trung cải thiện, không đổ lỗi

| Làm tốt (Keep) | Chưa tốt (Problem) | Hành động (Action Items) |
|---|---|---|
| Cắt phạm vi rõ (AI, booking, ví tiền) | Chưa phỏng vấn & UAT người dùng thật sớm | Chạy phỏng vấn 6–8 người + UAT 4 tác vụ |
| Dùng Spec Kit + `constitution.md` + `REVIEW.md` rà gap nhanh | Chưa thiết lập CI/CD & deploy public | Thêm GitHub Actions (lint/build/test) + deploy staging |
| Thiết kế DB & tiền tệ chặt chẽ ngay từ đầu | Sót tương thích Windows (`seed.ts`, `0o600`) & 1 số doc/issue chưa đóng đồng bộ | Commit sửa `seed.ts`, đóng issue `#19–#24`, gom 1 nguồn BA duy nhất |

**Speaker Notes**:
> Nhìn lại 6 tuần, điểm làm tốt nhất của nhóm là kiểm soát phạm vi và dùng `REVIEW.md` để tự soi gap. Điểm cần rút kinh nghiệm là dành quá nhiều thời gian cho code mà chậm phần phỏng vấn, UAT, CI/CD và deploy — 3 việc nhóm sẽ ưu tiên làm trước tiên nếu tiếp tục dự án.

---

## Slide 12 — Hướng phát triển & Q&A *(9:40 – 10:00)*

### Bước tiếp theo (2 tuần tới)
1. Chạy phỏng vấn 6–8 người + UAT 3–5 người ngoài nhóm → chốt baseline.
2. Dựng GitHub Actions CI + deploy staging (API + Postgres + Expo EAS / Web).
3. Chạy lại toàn bộ 11 file e2e sau Phase 4–9 & dọn known issues (hydration web, Windows compatibility, đóng issues).
4. Hoàn thiện văn bản pháp lý `v1`, tích hợp SMS/ZNS chính thức & đối tác địa điểm.

# Cảm ơn thầy và các bạn!
### Mời thầy và các bạn đặt câu hỏi (Q&A)

---

## Phụ lục — 10 câu hỏi Q&A hay gặp (để sẵn cho nhóm đọc)

1. **Sao môn học là AI-Native mà lại bỏ AI trong TravelGo?** → Phân biệt *AI trong SDLC* (có: Spec Kit, `AGENTS.md`, `constitution.md`, AI Skills Kit) với *AI trong sản phẩm* (bỏ 14/11/2026 để tránh hallucination/chi phí).
2. **Tại sao `PRD.md` vẫn còn chữ AI (`FR-11`)?** → Nhập nguyên văn 49 file gốc để truy vết; `travelgo-app/docs/ba/README.md` ghi rõ quyết định 14/11/2026 ghi đè bản gốc.
3. **Đã phỏng vấn người dùng thật chưa?** → Chưa; hiện là giả thuyết thứ cấp kèm kế hoạch *The Mom Test* (`13_interview_research_plan.md`).
4. **Sao tiền gắn `trip_members` thay vì `users`?** → Để chia tiền trước khi bạn cài app; gắn `user_id` sau qua link mời riêng (`target_member_id`).
5. **Sao không lưu số dư?** → Tránh lệch khi sửa/xóa; tính lúc đọc từ dữ liệu gốc là một nguồn sự thật duy nhất.
6. **Làm sao tránh tính tiền 2 lần giữa quỹ nhóm và trả nợ?** → Tách 2 sổ (`fund_entries` append-only mã `QG` do owner giữ vs `settlements` mã `TG` cho nợ cá nhân).
7. **App có giữ tiền hay cần giấy phép thanh toán không?** → Không; VietQR sinh cục bộ chuẩn NAPAS/EMVCo, SePay chỉ chạy Sandbox Test Mode (bị chặn ở production).
8. **Zalo OTP (`zca-js`) có rủi ro gì?** → Thư viện không chính thức, dễ bị hạn chế tài khoản; đã khóa chặt chỉ 1 `ZALO_TEST_PHONE`, đăng nhập CLI local, mã hóa AES-256-GCM.
9. **Đã có PostgreSQL RLS chưa?** → Chưa; phân quyền hiện kiểm ở tầng API NestJS (`AuthGuard` + `trip-access.ts`), đã ghi nhận mở trong `REVIEW.md`.
10. **Tại sao `seed.ts` không chạy / `zalo-sender.spec.ts` fail trên Windows?** → `seed.ts` so sánh string `file://${process.argv[1]}` lệch dấu `\` (sửa bằng `pathToFileURL`); `zalo-sender.spec.ts:82` kiểm bit quyền POSIX `0o600` (NTFS luôn trả `0o666`).
