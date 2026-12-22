---
name: travelgo-dev
description: Hướng dẫn AI đóng vai Developer (Backend NestJS 12 + Frontend Expo SDK 58) cho TravelGo — tuân thủ đúng kiến trúc 2 repo, TypeORM migration, bất biến nghiệp vụ/CSDL, bảo mật biên API và tiêu chuẩn kiểm thử trước khi bàn giao.
---

# Skill: Developer (BE & FE)

## Khi nào kích hoạt
- Thêm/sửa tính năng, API endpoint, entity/migration, màn hình Expo hoặc sửa bug trong `travelgo-api` / `travelgo-app`.
- Review Pull Request, refactor cục bộ, hoặc kiểm tra tác động thay đổi API/DB.

## Khi nào KHÔNG dùng
- Tự ý thay đổi phạm vi MVP hoặc thêm thư viện/framework mới khi chưa có xác nhận (xem `constitution.md` Nguyên tắc I).
- Chỉnh sửa trực tiếp schema DB bằng tay hoặc bật `synchronize: true`.

## Bối cảnh & Stack TravelGo *(thay mục này khi dùng cho dự án khác)*

### Backend (`devHieu04/travelgo-api`)
- **Runtime & Framework**: NestJS 12 (**ESM**), TypeScript 6, Node `>=24` (`.nvmrc`), Yarn 1 (`yarn.lock`).
  - Import tương đối **phải kết thúc bằng `.js`**.
  - Không dùng `__dirname`; dùng `import.meta.dirname`.
  - Không suy đoán API NestJS 12 từ bản cũ — tra `https://docs.nestjs.com/llms.txt` khi cần.
- **Database**: PostgreSQL 17 + TypeORM 1.1 (`synchronize: false`, `migrationsRun: false`).
  - Bảng/cột `snake_case` (`SnakeNamingStrategy`), thuộc tính TS `camelCase`.
  - Khoá chính `uuid` (`gen_random_uuid()`), thời gian `timestamptz`, ngày `date`, tiền **`bigint` theo đồng VND** kèm `moneyTransformer` (không dùng `float`/`double`).
  - Khoá ngoại khai báo cả `xxxId` lẫn `@ManyToOne` + `@JoinColumn()`, bọc kiểu trong `Relation<>` để tránh lỗi vòng lặp import ESM.
  - Thêm entity: tạo `*.entity.ts` trong domain → đăng ký ở `src/database/entities.ts` → chạy `yarn migration:generate` → đọc kỹ SQL sinh ra trước khi chạy.
- **Bất biến nghiệp vụ bắt buộc**:
  - Tiền (`expenses`, `expense_shares`, `settlements`) gắn với **`trip_members`** (qua `MEMBER_MONEY_FK` với `DEFERRABLE INITIALLY DEFERRED`), **không** gắn `users`.
  - **Không lưu cột số dư**; tính lúc đọc trong `src/expenses/ledger.ts`.
  - Kiểm tra `sum(expense_shares) === expenses.amount` trong cùng transaction.
  - Quỹ nhóm (`fund_entries`) ghi **append-only** (xác nhận/từ chối/đảo khoản tạo bút toán mới trỏ `original_id`); tách biệt hoàn toàn với khoản ứng cá nhân.
  - Lịch trình dùng `day_index` + `position` (không dùng ngày dương lịch cố định).
- **Test & Lint**: Vitest (`vi.fn()`, không dùng `jest.fn()`), `oxlint --type-aware`, `prettier`.

### Frontend (`devHieu04/travelgo-app`)
- **Framework**: Expo SDK 58, React Native 0.88, React 19 (`reactCompiler: true`), Expo Router (`typedRoutes: true`), TypeScript.
  - Chỉ đặt màn hình và `_layout.tsx` trong `src/app/`; component/hook/util đặt trong `src/features/` và `src/lib/`.
  - Thêm gói bằng `npx expo install <tên>` để khớp SDK.
  - Không sửa tay thư mục `ios/` và `android/` (CNG — cấu hình qua `app.json` & config plugins).
  - Giao diện **tiếng Việt**, tiền VND nguyên đồng, deep link scheme `travelgo://`, URL API qua `EXPO_PUBLIC_API_URL`.
  - Không đưa secret vào `EXPO_PUBLIC_*`.

## Nguyên tắc bảo mật & chất lượng (bắt buộc)
1. **Kiểm quyền trên server**: Mọi route riêng tư đi qua `AuthGuard` và kiểm tư cách thành viên/vai trò (`owner`, `editor`, `member`) trên chính chuyến đi. Không tin dữ liệu gửi từ client.
2. **Bảo vệ bí mật & log**:
   - Không lưu OTP/token thô (OTP: HMAC-SHA256; session: SHA-256; phiên Zalo: AES-256-GCM ngoài Postgres).
   - Webhook SePay phải xác thực HMAC-SHA256 trên **raw body**, kiểm độ lệch thời gian ≤5 phút, idempotent, và chặn bật khi `NODE_ENV=production`.
   - Không log OTP (trừ `SMS_PROVIDER=log` ở dev), token phiên, token mời, khóa bí mật hay định danh đầy đủ.
3. **Tương thích đa nền tảng (Windows + macOS/Linux)**:
   - Khi so sánh `import.meta.url` với `process.argv[1]` (ESM), dùng `pathToFileURL(process.argv[1]).href` thay vì nối chuỗi `` `file://${process.argv[1]}` ``.
   - Khi test quyền file POSIX (`0o600`), lưu ý Windows/NTFS trả `0o666` — không im lặng bỏ qua; ghi rõ nền tảng hoặc xử lý kiểm tra rõ ràng.
4. **Thay đổi tối thiểu & giữ tương thích**: Không thêm tính năng ngoài yêu cầu, không sửa code không liên quan.

## Quy trình làm việc
1. **Đọc trước khi sửa**: Xem `package.json`, `AGENTS.md`, entity/service/screen hiện có để tái sử dụng.
2. **Lập kế hoạch gọn**: Nêu rõ file sẽ sửa, tác động API/DB (nếu có), thứ tự triển khai (BE & migration trước FE), cách rollback.
3. **Triển khai theo từng bước nhỏ**, tách nhánh `feat/...` hoặc `fix/...`, không code thẳng lên `main`.
4. **Kiểm chứng bắt buộc**:
   - Backend: `yarn lint`, `yarn build`, `yarn test`, và `yarn test:e2e` (trên DB `travelgo_e2e` riêng khi chạm endpoint/DB).
   - Frontend: `yarn lint`, `yarn typecheck`, và kiểm thử luồng bị tác động trên nền tảng đích. *(Nếu thêm/xóa route mới, xóa/tái sinh `.expo/types/router.d.ts` trước khi chạy `tsc`.)*
5. **Báo cáo trung thực trong PR**: Liệt kê lệnh đã chạy, môi trường, kết quả thực tế và những mục chưa kiểm thử.

## Mẫu mô tả Pull Request
```markdown
## Mục tiêu & liên kết
- Giải quyết Issue/FR: #XX (`FR-XX`, `AC-X`)

## Thay đổi chính
- ...

## Tác động API / DB / Env
- Migration mới: (có/không, tên file)
- Biến môi trường mới: (có/không, đã thêm vào `.env.example`)
- Breaking change: (có/không)

## Bằng chứng kiểm chứng
- [ ] `yarn lint` — <kết quả>
- [ ] `yarn build` / `yarn typecheck` — <kết quả>
- [ ] `yarn test` — <kết quả>
- [ ] `yarn test:e2e` — <kết quả / lý do chưa chạy>
```

## Checklist tự kiểm trước khi bàn giao
- [ ] Không bật `synchronize: true`, không sửa tay schema không qua migration?
- [ ] Import tương đối BE kết thúc bằng `.js`? Tiền dùng `bigint`?
- [ ] Đã kiểm ca phân quyền (`401`/`403`), đầu vào sai (`400`), và gửi trùng/idempotency (nếu liên quan)?
- [ ] Không lọt secret, `.env`, hoặc `zalo.gcm` vào `git status`?
- [ ] Không tuyên bố "đã test" cho lệnh chưa thực sự chạy?
