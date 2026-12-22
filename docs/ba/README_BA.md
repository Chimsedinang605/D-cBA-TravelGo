# TravelGo – Bộ tài liệu phân tích nghiệp vụ (BA)

**Người biên soạn:** Nguyen Hong ([Chimsedinang605](https://github.com/Chimsedinang605)).

**Vai trò:** Business Analyst (BA) – phụ trách phân tích nghiệp vụ và biên soạn bộ tài liệu TravelGo.

## Cấu trúc tài liệu BA chuẩn

- [PRD](./PRD.md): mục tiêu, vấn đề, phạm vi và yêu cầu sản phẩm.
- [Yêu cầu chức năng](./requirements/functional-requirements.md): các chức năng hệ thống cần hỗ trợ.
- [Yêu cầu phi chức năng](./requirements/non-functional-requirements.md): chất lượng, bảo mật, hiệu năng và các ràng buộc.
- [User Story](./user-stories/user-stories.md): nhu cầu theo Actor, Epic, liên kết FR và AC.
- [Luồng nghiệp vụ](./flows/MAIN_USER_FLOW.md): luồng chính và các luồng xác thực, quản lý chuyến đi, lập kế hoạch chuyến đi, quỹ nhóm, đặt chỗ, quyết toán.
- [Danh mục Use Case](./use-cases/README.md): danh mục UC và cấu trúc mẫu; mỗi UC có file đặc tả riêng.

## Luồng chính và sơ đồ hoạt động
- [Luồng người dùng chính theo Actor](./flows/MAIN_USER_FLOW.md)
- [Sơ đồ hoạt động theo Actor](./flows/ACTOR_ACTIVITY_DIAGRAMS.md): Khách, Thành viên, Người tổ chức, Người biên tập, Tác nhân AI, Quản trị viên, Đặt chỗ và Quỹ nhóm.

## Tài liệu tổng hợp và chuyên đề hiện có
- [BA TravelGo – bản tổng hợp tiếng Việt](./BA_TRAVELGO_TIENg_VIET.md)
- Các file đánh số từ 01 đến 22: tài liệu nền, chuyên đề và nghiên cứu đã có trước khi sắp xếp theo cấu trúc chuẩn.
- [Checklist công việc BA](./BA_WORK_CHECKLIST.md)

## Tài liệu Tuần 6 — Validate & Showcase (VKU Agile Project Management)
- [Kho tài liệu SDLC tổng hợp](./SDLC_ARTIFACT_REPOSITORY.md): mục lục liên kết đủ 36 mục checklist giữa `Chimsedinang605/D-cBA-TravelGo`, `devHieu04/travelgo-app` và `devHieu04/travelgo-api`.
- [AI Skills Kit (PO · BA · Dev · QA)](./ai-skills-kit/README.md): bộ skill `SKILL.md` tái sử dụng cho 4 vai trò ([PO](./ai-skills-kit/po/SKILL.md), [BA](./ai-skills-kit/ba/SKILL.md), [Dev](./ai-skills-kit/dev/SKILL.md), [QA](./ai-skills-kit/qa/SKILL.md)).
- [Đánh giá giá trị sản phẩm (Product Value Assessment)](./product-value-assessment.md): đối chiếu Output vs Outcome, so sánh trước/sau, giới hạn và kế hoạch đo lường.
- [Bài thuyết trình tổng kết (Final Presentation)](./final-presentation.md): 12 slide kèm speaker notes, kịch bản live demo và 10 câu Q&A.
- [Team Retrospective](./team-retrospective.md): tổng kết 6 tuần (*What Went Well / Didn't Go Well / Start–Stop–Continue / Action Items*).

## Trạng thái và nguyên tắc
Các tài liệu mới là **đề xuất BA**, chưa phải yêu cầu được PO phê duyệt. Không coi giả định hoặc proto-persona là kết quả nghiên cứu. Các quy tắc về quỹ, thanh toán, đặt chỗ, quyền thành viên, AI và MVP chưa chốt đều cần PO xác nhận. Tài liệu cũ được giữ nguyên, không xóa.
