# TravelGo — Kho tài liệu SDLC tổng hợp (SDLC Artifact Repository)

Tài liệu mục lục trung tâm gom **toàn bộ đầu ra của 6 tuần** theo chương trình *VKU Agile Project Management* (`36` mục checklist), liên kết chéo giữa 3 kho GitHub của dự án TravelGo.

- **Ngày cập nhật**: 2026-12-18
- **Nguồn syllabus**: `https://claude.ai/artifact/P4n5zVN9U6prFjyUQzEd36#overview` *(33 chủ đề học · 36 mục checklist · không ghi trọng số %)*

## 1. Bản đồ 3 kho lưu trữ (Repositories)

| Kho | Vai trò | Mốc commit đối chiếu |
|---|---|---|
| [`devHieu04/travelgo-app`](https://github.com/devHieu04/travelgo-app) | Frontend Expo SDK 58 (React Native + Web), Spec Kit, bộ BA chính đã nhập + `REVIEW.md` + `PHASES_4_9.md` | `main` @ `81200c2` (93 commits, 6 merge PRs, 19 issues) |
| [`devHieu04/travelgo-api`](https://github.com/devHieu04/travelgo-api) | Backend NestJS 12 (ESM) + PostgreSQL 17 + TypeORM, 26 entities, 10 migrations, unit/e2e tests, thiết kế DB | `main` @ `5d1abdc` (38 commits, 6 merge PRs, 12 issues) |
| [`Chimsedinang605/D-cBA-TravelGo`](https://github.com/Chimsedinang605/D-cBA-TravelGo) | Kho tài liệu BA gốc (49 file) + gói tài liệu Tuần 6 (mục lục này, AI Skills Kit, Value Assessment, Presentation, Retro) + prototype HTML/CSS/JS cũ (`index.html`, `script.js`, `style.css`) | `main` (repo hiện tại) |

> **Lưu ý đồng bộ**: `devHieu04/travelgo-app/docs/ba/README.md` chọn `travelgo-app/docs/ba` làm nơi duy trì chung từ ngày 17/12/2026. Các tệp Tuần 6 mới tạo tại `Chimsedinang605/D-cBA-TravelGo/docs/ba/` nên được đồng bộ/PR sang `devHieu04/travelgo-app/docs/ba/` nếu nhóm nộp `travelgo-app` cho giảng viên.

## 2. Quy tắc giải quyết mâu thuẫn tài liệu

1. **Quyết định bỏ AI trong sản phẩm (14/11/2026)**: Bản BA gốc (49 file) được giữ nguyên để truy vết, nên vẫn nhắc `FR-11`, `UC-07`, `FR-AI-01..03`. Khi có mâu thuẫn, áp dụng quyết định tại [`travelgo-app/docs/ba/README.md`](https://github.com/devHieu04/travelgo-app/blob/main/docs/ba/README.md): **TravelGo không tích hợp AI/LLM cho người dùng cuối**.
2. **Mở rộng Phase 4–9 (17/12/2026)**: Xem [`PHASES_4_9.md`](https://github.com/devHieu04/travelgo-app/blob/main/docs/ba/PHASES_4_9.md) trước [`REVIEW.md`](https://github.com/devHieu04/travelgo-app/blob/main/docs/ba/REVIEW.md) để nắm trạng thái mới nhất (quỹ nhóm, polls, thông báo, OSM, consent `v1`, Zalo OTP CLI, Admin Web, offline 24h, nhật ký, vị trí).
3. **Tránh nhầm mã UC**: [`12_traceability_matrix.md`](./12_traceability_matrix.md) dùng bộ đánh số UC/US cũ từ tệp `05` và `11`. Luôn dẫn mã chuẩn trong [`requirements/`](./requirements/functional-requirements.md), [`user-stories/`](./user-stories/user-stories.md) và [`use-cases/`](./use-cases/README.md).

---

## 3. Tổng hợp nhanh 36 mục checklist

| Tuần | Đủ | Một phần | Thiếu |
|---|---:|---:|---:|
| Tuần 1 · Discover & Validate (6) | 1 | 2 | 3 |
| Tuần 2 · Define & Design (8) | 5 | 3 | 0 |
| Tuần 3 · Develop I (5) | 5 | 0 | 0 |
| Tuần 4 · Develop II (5) | 4 | 1 | 0 |
| Tuần 5 · Verify & Release (6) | 0 | 3 | 3 |
| Tuần 6 · Validate & Showcase (6) | 5 *(gồm 3 bản nháp)* | 1 | 0 |
| **Tổng (36)** | **20** | **10** | **6** |

---

## 4. Mục lục chi tiết theo từng tuần

### Tuần 1 — Discover & Validate (6 mục)
| # | Mục checklist | Trạng thái | Liên kết / Bằng chứng | Ghi chú |
|---|---|---|---|---|
| 1 | Opportunity Backlog (≥3 candidate problems) | **Thiếu** | — *(chỉ có 5 nhu cầu `BN-01..05` trong [`03_business_requirements.md`](./03_business_requirements.md))* | Bổ sung nếu nhóm lưu 3 ý tưởng tuần 1 ngoài GitHub |
| 2 | Problem Statement | **Đủ** | [`PRD.md`](./PRD.md) (§2), [`01_product_scope_and_problem.md`](./01_product_scope_and_problem.md) | Trạng thái giả thuyết thứ cấp |
| 3 | Target User / Persona | **Một phần** | [`PRD.md`](./PRD.md) (§4), [`02_stakeholders_and_roles.md`](./02_stakeholders_and_roles.md), [`BA_TRAVELGO_TIENg_VIET.md`](./BA_TRAVELGO_TIENg_VIET.md) | Proto-persona, chưa kiểm chứng phỏng vấn |
| 4 | Evidence of problem validation | **Thiếu** | Mới có kế hoạch: [`13_interview_research_plan.md`](./13_interview_research_plan.md) | Chưa có ghi chú/transcript phỏng vấn thật |
| 5 | Business Goal & Expected Outcome | **Một phần** | [`03_business_requirements.md`](./03_business_requirements.md), [`PRD.md`](./PRD.md) (§5) | Chưa có baseline/mục tiêu số |
| 6 | Initial Product Opportunity Canvas | **Thiếu** | — | Bổ sung nếu nhóm có bản canvas tuần 1 |

### Tuần 2 — Define & Design (8 mục)
| # | Mục checklist | Trạng thái | Liên kết / Bằng chứng | Ghi chú |
|---|---|---|---|---|
| 7 | Product Vision | **Đủ** | [`PRD.md`](./PRD.md) (§3), [`01_product_scope_and_problem.md`](./01_product_scope_and_problem.md) | — |
| 8 | Value Proposition | **Một phần** | [`01_product_scope_and_problem.md`](./01_product_scope_and_problem.md), [`product-value-assessment.md`](./product-value-assessment.md) (§3) | Chưa có Value Proposition Canvas riêng |
| 9 | PRD | **Đủ** | [`PRD.md`](./PRD.md) | Bảng phê duyệt §13 còn ghi `TBD` |
| 10 | User Journey Map | **Một phần** | [`flows/MAIN_USER_FLOW.md`](./flows/MAIN_USER_FLOW.md), [`flows/ACTOR_ACTIVITY_DIAGRAMS.md`](./flows/ACTOR_ACTIVITY_DIAGRAMS.md), 6 flow con trong [`flows/`](./flows/) | Chưa có bản đồ cảm xúc/touchpoint dạng Journey Map |
| 11 | Product Backlog | **Đủ** | [`11_product_backlog_sprint1.md`](./11_product_backlog_sprint1.md), [`22_delivery_roadmap.md`](./22_delivery_roadmap.md), [App Issues](https://github.com/devHieu04/travelgo-app/issues), [API Issues](https://github.com/devHieu04/travelgo-api/issues) | Có DoR & DoD |
| 12 | User Stories & Acceptance Criteria | **Đủ** | [`user-stories/user-stories.md`](./user-stories/user-stories.md), [`07_acceptance_criteria.md`](./07_acceptance_criteria.md), [`use-cases/README.md`](./use-cases/README.md) (`UC-01..11`), [`06_business_rules.md`](./06_business_rules.md) | Dùng mã chuẩn, tránh nhầm `12_traceability_matrix.md` |
| 13 | UI/UX Prototype | **Một phần** | [`contracts/stitch-ui.md`](https://github.com/devHieu04/travelgo-app/blob/main/specs/001-save-favorite-places/contracts/stitch-ui.md), [bản export Stitch](../stitch), [design system](../stitch/travelgo_design_system.md), prototype tĩnh cũ [`index.html`](../../index.html) | Đã bổ sung 25 file HTML và ảnh Stitch; khung prototype tổng còn tham chiếu thư mục `screens/` chưa có trong repo |
| 14 | Solution Architecture & Database Design | **Đủ** | [`travelgo-api/docs/database.md`](https://github.com/devHieu04/travelgo-api/blob/main/docs/database.md) (Mermaid ERD + 7 lý do thiết kế), [`09_data_requirements_and_erd.md`](./09_data_requirements_and_erd.md), [`10_api_and_integration_requirements.md`](./10_api_and_integration_requirements.md) | 26 entities, 10 migrations |

### Tuần 3 — Develop I (5 mục)
| # | Mục checklist | Trạng thái | Liên kết / Bằng chứng | Ghi chú |
|---|---|---|---|---|
| 15 | Development environment | **Đủ** | `docker-compose.yml`, `.env.example`, `.nvmrc`, `yarn.lock`, `README.md` ở cả 2 repo | Postgres 17 Docker |
| 16 | Repository & project structure | **Đủ** | [`travelgo-app`](https://github.com/devHieu04/travelgo-app) · [`travelgo-api`](https://github.com/devHieu04/travelgo-api) | Tách FE/BE rõ theo domain |
| 17 | Database & API foundation | **Đủ** | [`entities.ts`](https://github.com/devHieu04/travelgo-api/blob/main/src/database/entities.ts), [`migrations/`](https://github.com/devHieu04/travelgo-api/tree/main/src/database/migrations), [`seed.ts`](https://github.com/devHieu04/travelgo-api/blob/main/src/database/seed.ts) | `synchronize: false` |
| 18 | Initial working application | **Đủ** | [`travelgo-app/src/app/`](https://github.com/devHieu04/travelgo-app/tree/main/src/app) | 5 tab chính + luồng chuyến |
| 19 | Pull Requests & code review records | **Đủ** | API PRs: `#1, #2, #14, #16, #17, #18` · App PRs: `#1, #2, #15, #17, #18, #25` | [API PRs](https://github.com/devHieu04/travelgo-api/pulls?q=is%3Apr) · [App PRs](https://github.com/devHieu04/travelgo-app/pulls?q=is%3Apr) |

### Tuần 4 — Develop II (5 mục)
| # | Mục checklist | Trạng thái | Liên kết / Bằng chứng | Ghi chú |
|---|---|---|---|---|
| 20 | Core MVP features | **Đủ** | MVP + Phase 4–9 ([`PHASES_4_9.md`](https://github.com/devHieu04/travelgo-app/blob/main/docs/ba/PHASES_4_9.md)) | Quỹ nhóm, polls, OSM, OTP Zalo, Admin Web, offline/nhật ký/vị trí |
| 21 | Integrated frontend & backend | **Đủ** | [`src/lib/api.ts`](https://github.com/devHieu04/travelgo-app/blob/main/src/lib/api.ts) nối REST API qua `EXPO_PUBLIC_API_URL` | Đã xác nhận chạy đầu cuối local |
| 22 | Test Cases & Test Data | **Đủ** | [`test-matrix.md`](https://github.com/devHieu04/travelgo-app/blob/main/specs/001-save-favorite-places/test-matrix.md) (464 dòng), [`seed-data.ts`](https://github.com/devHieu04/travelgo-api/blob/main/src/database/seed-data.ts), [`test/helpers.ts`](https://github.com/devHieu04/travelgo-api/blob/main/test/helpers.ts) | 5 vai: `GUEST`, `U-OWNER`, `U-MEMBER`, `U-OUTSIDE`, `CAT-TEST` |
| 23 | Unit & Integration Test Results | **Một phần** | Unit (18/12/2026, Windows): **39/40 pass** (1 fail `zalo-sender.spec.ts:82` POSIX `0o600`). E2E: 11 file (`≥37` tests) | Bản `098d75d` trước Phase 4–9 ghi 30/30 e2e pass trong `REVIEW.md`; cần chạy lại sau Phase 4–9 |
| 24 | Updated technical documentation | **Đủ** | [`travelgo-api/README.md`](https://github.com/devHieu04/travelgo-api/blob/main/README.md), [`travelgo-app/README.md`](https://github.com/devHieu04/travelgo-app/blob/main/README.md), [`REVIEW.md`](https://github.com/devHieu04/travelgo-app/blob/main/docs/ba/REVIEW.md), [`PHASES_4_9.md`](https://github.com/devHieu04/travelgo-app/blob/main/docs/ba/PHASES_4_9.md) | — |

### Tuần 5 — Verify & Release (6 mục)
| # | Mục checklist | Trạng thái | Liên kết / Bằng chứng | Ghi chú |
|---|---|---|---|---|
| 25 | Test Execution Report | **Một phần** | [`test-matrix.md`](https://github.com/devHieu04/travelgo-app/blob/main/specs/001-save-favorite-places/test-matrix.md), mục kiểm chứng trong [`REVIEW.md`](https://github.com/devHieu04/travelgo-app/blob/main/docs/ba/REVIEW.md) | Cần gộp báo cáo sau khi chạy lại e2e Phase 4–9 |
| 26 | Defect Log | **Một phần** | [App Issue #13](https://github.com/devHieu04/travelgo-app/issues/13), [API Issue #8](https://github.com/devHieu04/travelgo-api/issues/8), [API Issue #13](https://github.com/devHieu04/travelgo-api/issues/13) | Chưa có bảng Defect Log tổng hợp riêng |
| 27 | UAT Results | **Thiếu** | — | Chưa chạy UAT với người dùng ngoài nhóm |
| 28 | Deployed MVP | **Thiếu** | — *(chỉ chạy local qua `docker-compose.yml` & Expo)* | Chưa có URL staging/production & chưa có `.github/workflows` CI/CD |
| 29 | Release Notes | **Thiếu** | — *(0 GitHub Releases ở cả 2 repo)* | Có thể dùng mẫu Release Notes trong [`ai-skills-kit/po/SKILL.md`](./ai-skills-kit/po/SKILL.md) |
| 30 | Product Usage Guide | **Một phần** | `README.md` của 2 repo (hướng dẫn developer + SePay/Zalo/Admin) | Chưa có hướng dẫn ngắn kèm ảnh cho người dùng cuối |

### Tuần 6 — Validate & Showcase (6 mục)
| # | Mục checklist | Trạng thái | Liên kết / Bằng chứng | Ghi chú |
|---|---|---|---|---|
| 31 | Final Working Product | **Đủ** | [`travelgo-app`](https://github.com/devHieu04/travelgo-app) + [`travelgo-api`](https://github.com/devHieu04/travelgo-api) + Docker Postgres 17 | MVP + Phase 4–9 chạy local |
| 32 | Complete SDLC Artifact Repository | **Một phần** | **Chính tệp này** (`SDLC_ARTIFACT_REPOSITORY.md`) + [`specs/README.md`](https://github.com/devHieu04/travelgo-app/blob/main/specs/README.md) | Mục lục đã đầy đủ; trạng thái *Một phần* vì còn 6 mục thiếu ở Tuần 1 & 5 |
| 33 | AI Skills Kit | **Đủ** | [`ai-skills-kit/README.md`](./ai-skills-kit/README.md) ([PO](./ai-skills-kit/po/SKILL.md), [BA](./ai-skills-kit/ba/SKILL.md), [Dev](./ai-skills-kit/dev/SKILL.md), [QA](./ai-skills-kit/qa/SKILL.md)) + [`constitution.md`](https://github.com/devHieu04/travelgo-app/blob/main/.specify/memory/constitution.md) + `AGENTS.md` | Cần đồng bộ sang `travelgo-app` nếu nộp repo đó |
| 34 | Product Value Assessment | **Đủ** *(bản nháp)* | [`product-value-assessment.md`](./product-value-assessment.md) | Trung thực đánh dấu `TBD` cho các chỉ số Outcome chưa đo |
| 35 | Final Presentation | **Đủ** *(bản nháp)* | [`final-presentation.md`](./final-presentation.md) | 12 slide + speaker notes + demo 6 bước + 10 câu Q&A; cần dán sang slide & điền `[TBD]` |
| 36 | Team Retrospective | **Đủ** *(bản nháp)* | [`team-retrospective.md`](./team-retrospective.md) | Dựa trên dữ liệu thật của repo; cần điền tên thành viên, ngày họp & hạn action items |
