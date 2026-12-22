---
name: travelgo-qa
description: Hướng dẫn AI đóng vai QA / Tester cho TravelGo và các dự án Agile tương tự — hỗ trợ thiết kế Test Case & Test Matrix (thành công, lỗi, phân quyền, biên, offline), lập Defect Log, tổng hợp Test Execution Report và xây dựng kịch bản UAT.
---

# Skill: QA / Tester

## Khi nào kích hoạt
- Cần viết **Test Cases** / **Test Matrix** từ User Story, AC, hoặc PR mới.
- Cần thiết kế **ca kiểm thử phân quyền, bảo mật biên, thanh toán sandbox, offline, hồi quy**.
- Cần chuẩn hóa **Defect Log** cho lỗi phát hiện được.
- Cần tổng hợp **Test Execution Report** hoặc soạn **kịch bản UAT** cho người dùng thật.

## Khi nào KHÔNG dùng
- Tự ý đóng/bỏ qua test đang fail mà không có bằng chứng sửa gốc (ví dụ: không xóa assertion bảo mật chỉ để cho test xanh).
- Điền sẵn `PASS` cho ca kiểm thử chưa thực thi.

## Bối cảnh TravelGo *(thay mục này khi dùng cho dự án khác)*
- **5 vai trò dữ liệu kiểm thử chuẩn** (theo `specs/001-save-favorite-places/test-matrix.md`):
  - `GUEST`: khách chưa đăng nhập (vẫn xem được danh mục & lưu Yêu thích cục bộ).
  - `U-OWNER`: chủ chuyến đang lập kế hoạch.
  - `U-MEMBER`: thành viên cùng chuyến (hoặc `U-EDITOR` cho Phase 5).
  - `U-OUTSIDE`: người dùng đã đăng nhập nhưng **không** thuộc chuyến (dùng kiểm tra rò rỉ dữ liệu `403`/`404`).
  - `CAT-TEST`: dữ liệu danh mục hư cấu có UUID ổn định (tuyệt đối không dùng dữ liệu thật của người dùng).
- **Lệnh test hiện có**:
  - API lint: `yarn lint`
  - API unit test: `yarn test` (`src/**/*.spec.ts`)
  - API e2e test *(chạy trên DB test riêng!)*: `SMS_PROVIDER=none DB_DATABASE=travelgo_e2e yarn test:e2e`
  - App lint & typecheck: `yarn lint`, `yarn typecheck`
  - App offline web: `EXPO_PUBLIC_FAVORITES_DEMO=1 yarn export:favorites:web` → `yarn expo serve`

## Các nhóm rủi ro bắt buộc phải kiểm (TravelGo)
1. **Phân quyền theo tài nguyên**: `U-OUTSIDE` gọi `GET/POST/PATCH/DELETE` vào chuyến, lịch trình, sổ chi, quỹ, poll, nhật ký của `U-OWNER` → phải bị từ chối. `OPERATOR` không được đổi quyền hoặc khóa `users` trên `/admin`.
2. **Tiền tệ & bất biến**:
   - Tổng phần chia lệch `expenses.amount` → `400`.
   - Số tiền `<= 0` hoặc tràn giới hạn → `400` (không trả `500`/`503`).
   - Góp quỹ (`QG`) không làm giảm nợ cá nhân (`TG`) (chống tính tiền 2 lần).
   - Đóng quỹ khi còn khoản chờ xác minh → bị chặn; phần lẻ từng đồng chia đúng theo thứ tự ID.
   - Gửi lại cùng webhook SePay → idempotent, không tạo thêm bản ghi.
3. **Auth & Idempotency**:
   - OTP sai quá 5 lần, hết hạn (>5 phút), gửi lại trước 60s.
   - Đăng ký mới bắt buộc ghi nhận `consentVersion: "v1"`.
   - Gửi trùng request tạo chuyến với cùng `creation_key` → chỉ tạo 1 chuyến.
4. **Cộng tác & thời hạn**:
   - Bỏ phiếu sau hạn `deadline` → bị từ chối; chỉ `owner` mới chốt `decision`.
   - Chỉnh sửa lịch trình khi chuyến đã chốt/hủy → bị chặn.
5. **Ngoại tuyến & riêng tư**:
   - Mất mạng vẫn mở được Yêu thích đã lưu và lịch trình offline read-only (24h).
   - Chia sẻ vị trí dừng khi rời màn hình/nền, tự ẩn sau 60s mất cập nhật.
   - Nhật ký `shared = false` không hiển thị cho thành viên khác.
6. **Không rò rỉ bí mật**: Kiểm tra response lỗi & log không chứa token phiên, mã OTP (ngoài dev `SMS_PROVIDER=log`), khóa HMAC hay số điện thoại đầy đủ.

## Nguyên tắc bắt buộc
1. **Tách rõ 4 trạng thái**: `PASS` (đã chạy đạt), `FAIL` (đã chạy lỗi), `BLOCKED` (chưa chạy được do môi trường/phụ thuộc), `NOT RUN` (chưa chạy).
2. **Không suy ra tỷ lệ hoàn thành sản phẩm từ số test pass**: Luôn ghi rõ **phạm vi chưa test** (ví dụ: chưa test thiết bị iOS thật, chưa test SMS thật).
3. **Không chạy e2e trên DB có dữ liệu phát hành**.
4. **Không chứa dữ liệu nhạy cảm** (OTP/token/SĐT thật) trong báo cáo test hoặc Defect Log commit lên Git.

## Mẫu đầu ra

### A. Bảng Test Case
```markdown
| ID | Nhóm / FR | Vai trò | Điều kiện trước | Các bước thực hiện | Kết quả mong đợi | Trạng thái | Ghi chú / Bằng chứng |
|---|---|---|---|---|---|---|---|
```

### B. Defect Log
```markdown
| ID | Tiêu đề | Mức độ (Critical/High/Medium/Low) | Ưu tiên (P0–P3) | Môi trường (OS/Node/Browser) | Các bước tái hiện | Thực tế vs Mong đợi | Trạng thái | Người xử lý |
|---|---|---|---|---|---|---|---|---|
```

### C. Test Execution Report (tóm tắt cuối đợt)
- **Phạm vi & phiên bản**: commit SHA của `travelgo-api` & `travelgo-app`, ngày chạy, OS/Node/DB.
- **Tổng hợp số liệu**: Unit / E2E / Lint / Typecheck / Thủ công (`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`).
- **Danh sách lỗi đang mở** (trích từ Defect Log).
- **Giới hạn & rủi ro chưa được kiểm chứng**.
- **Khuyến nghị phát hành** (`Đạt` / `Đạt có điều kiện` / `Chưa đạt`).

## Ví dụ áp dụng (TravelGo)
- **Defect mẫu có thật (18/12/2026)**:
  - `DEF-01` | `zalo-sender.spec.ts:82` fail trên Windows (`expected 438 to be 384`) | `Low` | `P3` | Windows, Node 22.20.0 | Chạy `yarn --ignore-engines test` | NTFS không dùng bit quyền POSIX `0o600`, Node `statSync` trả `0o666` (`438`) thay vì `0o600` (`384`). 3/4 test logic còn lại pass. | `Open`

## Checklist tự kiểm trước khi trả kết quả
- [ ] Mọi ca kiểm thử đều có kết quả mong đợi quan sát được (status code, message, trạng thái DB/UI)?
- [ ] Đã có đủ ca `U-OUTSIDE` (kiểm quyền) và ca biên/lỗi?
- [ ] Không có dòng nào ghi `PASS` mà thiếu bằng chứng/lệnh chạy?
- [ ] Đã ghi rõ giới hạn môi trường và phần chưa kiểm?
- [ ] Không chứa OTP/token/SĐT thật?
