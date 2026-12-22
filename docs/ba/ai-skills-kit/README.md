# TravelGo — AI Skills Kit (PO · BA · Developer · QA)

Bộ skill tái sử dụng cho 4 vai trò chính trong quy trình **AI-Assisted SDLC** (theo chương trình *VKU Agile Project Management*). Mỗi skill được đóng gói theo chuẩn `SKILL.md` (YAML frontmatter `name` + `description` + quy tắc + mẫu đầu ra + checklist kiểm tra), có thể cài trực tiếp vào các công cụ agent (Claude Code, Antigravity, Cursor, Codex CLI).

> **Phân biệt phạm vi AI**: Bộ skill này phục vụ **AI hỗ trợ quy trình phát triển (SDLC)** của đội ngũ. Bản thân sản phẩm TravelGo **không tích hợp AI/LLM** cho người dùng cuối theo quyết định phạm vi ngày 14/11/2026.

## Danh sách skill

| Vai trò | Tệp | Phạm vi chính | Nguồn chuẩn tham chiếu |
|---|---|---|---|
| **Product Owner (PO)** | [po/SKILL.md](./po/SKILL.md) | Vision, cắt phạm vi MVP, ưu tiên MoSCoW, Product Backlog, Release Notes, Product Value Assessment | `PRD.md`, `03_business_requirements.md`, `11_product_backlog_sprint1.md`, `22_delivery_roadmap.md` |
| **Business Analyst (BA)** | [ba/SKILL.md](./ba/SKILL.md) | Phỏng vấn *The Mom Test*, BRD/PRD, FR/NFR, User Story + AC (Given–When–Then), Use Case, đối chiếu BA–code (`REVIEW.md`) | `README_BA.md`, `06_business_rules.md`, `07_acceptance_criteria.md`, `13_interview_research_plan.md` |
| **Developer (Dev)** | [dev/SKILL.md](./dev/SKILL.md) | Thiết kế & triển khai NestJS 12 (ESM), TypeORM migration, PostgreSQL 17, Expo SDK 58 / React Native, bảo mật biên API | `travelgo-api/AGENTS.md`, `travelgo-app/AGENTS.md`, `.specify/memory/constitution.md`, `database.md` |
| **QA / Tester (QA)** | [qa/SKILL.md](./qa/SKILL.md) | Test Matrix, Test Case (biên/quyền/lỗi), Vitest unit/e2e, Defect Log, UAT, Test Execution Report | `specs/001-save-favorite-places/test-matrix.md`, `NFR`, `PHASES_4_9.md` |

## Cách cài đặt & sử dụng

### 1. Dùng trong repo TravelGo
Copy từng thư mục vai trò vào thư mục skill của agent đang dùng:

```powershell
# Ví dụ với Claude Code / Antigravity trong travelgo-app
Copy-Item -Recurse docs\ba\ai-skills-kit\po  .claude\skills\travelgo-po
Copy-Item -Recurse docs\ba\ai-skills-kit\ba  .claude\skills\travelgo-ba
Copy-Item -Recurse docs\ba\ai-skills-kit\dev .claude\skills\travelgo-dev
Copy-Item -Recurse docs\ba\ai-skills-kit\qa  .claude\skills\travelgo-qa
```

*(Lưu ý: trong `travelgo-api/.gitignore`, hai thư mục `.agents/` và `.claude/skills/` đang bị ignore để mỗi máy tự cài `@nestjs/skills`. Bộ skill gốc được lưu tại `docs/ba/ai-skills-kit/` để cả nhóm đồng bộ qua Git.)*

### 2. Hoặc đính kèm trực tiếp khi chat
Nếu không dùng công cụ đọc `.claude/skills/`, chỉ cần đính kèm tệp `SKILL.md` tương ứng cùng tài liệu liên quan rồi nêu yêu cầu cụ thể (ví dụ: *"Dùng `ba/SKILL.md`, viết AC cho tính năng đóng quỹ nhóm"*).

### 3. Cách tái sử dụng cho dự án khác
Mỗi `SKILL.md` tách rõ 2 phần:
1. **Quy trình, nguyên tắc trung thực & mẫu đầu ra** — dùng lại nguyên vẹn cho mọi dự án Agile.
2. **Mục `Bối cảnh TravelGo`** — chỉ cần thay mục này bằng stack/phạm vi của dự án mới.

## Quy tắc chung cho cả 4 skill
- **Không bịa dữ liệu**: Không tự tạo số liệu phỏng vấn, kết quả UAT, tỷ lệ chuyển đổi, baseline hay log test chưa chạy. Mọi giá trị chưa có phải ghi rõ `TBD` hoặc `chưa xác minh`.
- **Con người giữ quyền quyết định**: AI chỉ tạo bản nháp, đề xuất và rà soát; PO chốt phạm vi, Tech Lead chốt kiến trúc/DB, QA xác nhận nghiệm thu.
- **Một nguồn sự thật**: Khi có mâu thuẫn giữa bản BA gốc và quyết định mới hơn (như quyết định bỏ AI ngày 14/11/2026 hay `PHASES_4_9.md`), áp dụng quyết định mới hơn và ghi rõ lý do.
