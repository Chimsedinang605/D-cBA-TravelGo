---
name: "TravelGo — Hệ thống thiết kế"
description: "Hệ thống thiết kế mobile-first nhẹ nhàng, rõ ràng và đáng tin cậy cho ứng dụng lập kế hoạch du lịch nhóm và quản lý chi phí chung TravelGo."
---

## Overview

TravelGo là ứng dụng di động giúp nhóm bạn trẻ Việt Nam lập kế hoạch du lịch trong nước, theo dõi lịch trình theo ngày và chia tiền minh bạch. Giao diện mang phong cách **Corporate / Modern** kết hợp sự tươi mới, nhẹ nhàng: nền trắng tím nhạt dịu mắt (`#FAF8FF`), thẻ trắng sắc nét (`#FFFFFF`), điểm nhấn xanh ngọc lam sâu (`#00685F`) và sắc bạc hà (`#CEFBF3`) cho các trạng thái tích cực. Ảnh phong cảnh Việt Nam chỉ xuất hiện ở màn khám phá và đầu chuyến đi để tạo cảm hứng, còn các màn tài chính ưu tiên số liệu rõ ràng, dễ quét trên màn hình 390 × 844 px.

## Colors

Bảng màu bám sát bộ nhận diện hiện có của TravelGo, tối ưu độ tương phản WCAG AA cho sử dụng ngoài trời khi đi du lịch:

- **Primary (`#00685F`) & Primary Dark (`#004C46`):** Dùng cho nút hành động chính, tab đang chọn, chỉ báo tiến độ và các điểm nhấn thương hiệu.
- **Mint (`#CEFBF3`):** Nền nhẹ cho chip trạng thái hoàn thành, thẻ tóm tắt tích cực và huy hiệu vai trò chủ chuyến.
- **Background (`#FAF8FF`) & Surface (`#FFFFFF`):** Nền tổng thể dịu mắt giúp các thẻ trắng (`#FFFFFF`) nổi bật tự nhiên với viền mảnh `#E3E7F4`.
- **Surface phụ (`#F2F3FF`) & Surface nhấn (`#E2E7FF`):** Phân tầng vùng nhập liệu, bảng tóm tắt tài chính và trạng thái đang chọn mà không cần bóng đổ nặng.
- **Chữ chính (`#131B2E`) & Chữ phụ (`#3D4947`):** Đảm bảo độ tương phản cao và dễ đọc với đầy đủ dấu tiếng Việt.
- **Error (`#93000A`):** Chỉ dùng cho thông báo lỗi nhập liệu, cảnh báo lệch tổng chia tiền hoặc thao tác xóa.

```yaml
colors:
  primary: "#00685F"
  on-primary: "#FFFFFF"
  primary-dark: "#004C46"
  on-primary-dark: "#FFFFFF"
  mint: "#CEFBF3"
  on-mint: "#003732"
  background: "#FAF8FF"
  on-background: "#131B2E"
  surface: "#FFFFFF"
  on-surface: "#131B2E"
  surface-secondary: "#F2F3FF"
  on-surface-secondary: "#131B2E"
  surface-accent: "#E2E7FF"
  on-surface-accent: "#131B2E"
  on-surface-variant: "#3D4947"
  outline: "#6E7977"
  outline-variant: "#E3E7F4"
  error: "#93000A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#410002"
  success: "#066A61"
  on-success: "#FFFFFF"
  success-container: "#CEFBF3"
  on-success-container: "#003732"
  warning: "#8D4D34"
  on-warning: "#FFFFFF"
  warning-container: "#FFDBCF"
  on-warning-container: "#380D00"
```

## Typography

Hệ thống sử dụng **Plus Jakarta Sans** cho tiêu đề và số liệu nổi bật, kết hợp **Be Vietnam Pro** cho nội dung và nhãn giao diện để hiển thị dấu tiếng Việt sắc nét ở kích thước nhỏ. **Fragment Mono** dùng cho mã chuyển khoản và số tài khoản ngân hàng. Mọi số tiền (`1.500.000 ₫`), ngày (`DD/MM/YYYY`) và giờ (`HH:mm`) sử dụng `tabular-nums`.

```yaml
typography:
  display-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Be Vietnam Pro"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Be Vietnam Pro"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Be Vietnam Pro"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 17px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Be Vietnam Pro"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Be Vietnam Pro"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Be Vietnam Pro"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Fragment Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Bố cục **Fluid Grid** cho màn hình di động tham chiếu `390 × 844 px` (thích ứng `360–430 px`). Hệ thống khoảng cách tuân thủ lưới **8 px** (có bước nửa `4 px` cho vi chỉnh). Lề trang ngang cố định `16 px`, khoảng cách giữa các section `24 px`, khoảng cách giữa các thẻ trong danh sách `12 px`–`16 px`. Vùng chạm tối thiểu cho mọi nút và mục tương tác là `44 × 44 px`, chừa khoảng an toàn cho thanh điều hướng dưới (`80 px` + safe area).

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  section: 24px
  page-x: 16px
```

## Elevation & Depth

TravelGo ưu tiên **tách lớp bằng màu nền và viền mảnh** (`1px solid #E3E7F4`) thay vì bóng đổ nặng hay hiệu ứng kính mờ. Thẻ nội dung dùng nền `#FFFFFF` trên nền trang `#FAF8FF`; các khối phụ trợ bên trong dùng `#F2F3FF` hoặc `#E2E7FF`. Thanh điều hướng dưới và bottom sheet dùng viền trên `#E3E7F4` kèm bóng đổ cực nhẹ để phân tách lớp mà không gây rối mắt. Tránh lồng quá 2 cấp thẻ.

## Shapes

Bo góc mềm mại, đồng nhất theo hệ `16–24 px` cho các khối chứa lớn: thẻ chuyến đi và thẻ tài chính bo `20 px` (`xl`), nút bấm và ô nhập liệu bo `12 px` (`md`), chip và nút tròn bo `9999px` (`full`), bottom sheet bo tròn `24 px` (`2xl`) ở hai góc trên.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Chuyển động nhanh, dứt khoát và tiết chế: phản hồi chạm nút diễn ra trong `100ms`, bottom sheet mở lên trong `240ms` với đường cong giảm tốc tự nhiên, không dùng hiệu ứng nảy quá đà hoặc vòng lặp trang trí.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Giọng điệu:** Thân thiện, rõ ràng, thực dụng như một người bạn rành tổ chức chuyến đi. Viết tiếng Việt tự nhiên, có dấu đầy đủ, tránh từ ngữ sáo rỗng hoặc thuật ngữ kỹ thuật.
- **Nhãn nút:** Luôn bắt đầu bằng động từ cụ thể (`Tạo chuyến đi`, `Thêm khoản chi`, `Trả khoản này`, `Lưu thay đổi`, `Tôi đã chuyển khoản`).
- **Định dạng dữ liệu:** Tiền VND số nguyên, dấu chấm phân cách hàng nghìn và ký hiệu `₫` ở cuối (`2.400.000 ₫`); ngày `DD/MM/YYYY` (`30/04/2027`); giờ `HH:mm` (`08:30`).
- **Trạng thái trống & lỗi:** Luôn giải thích ngắn gọn lý do và đưa ra 1 nút hành động tiếp theo rõ ràng (ví dụ: `Thử lại`, `Tạo chuyến đi đầu tiên`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
