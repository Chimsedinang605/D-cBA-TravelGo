# TravelGo – Tài liệu phân tích nghiệp vụ

- **Người biên soạn:** Nguyen Hong ([Chimsedinang605](https://github.com/Chimsedinang605)).
- **Vai trò:** Business Analyst (BA) – phân tích nghiệp vụ và biên soạn bộ tài liệu TravelGo.
- **Kho tài liệu:** [Chimsedinang605/D-cBA-TravelGo](https://github.com/Chimsedinang605/D-cBA-TravelGo).

Xem [mục lục tài liệu BA](docs/ba/README_BA.md) để đọc PRD, yêu cầu, user story, use case, luồng nghiệp vụ và các tài liệu liên quan.

Các file `index.html`, `script.js`, `style.css` là prototype giao diện đi kèm.

## Tài liệu kiểm thử

Bộ kiểm thử trong [`docs/Testing`](docs/Testing) gồm:

| Tài liệu | Nội dung |
|---|---|
| [Test case và kết quả (PDF)](docs/Testing/test-case-and-result.pdf) | Kịch bản theo use case, kết quả và minh chứng giao diện |
| [Kết quả kiểm thử API (JSON)](docs/Testing/ba-api-results.json) | Kết quả lưu từ lần chạy ngày 18/12/2026, gồm request, response và các điều kiện kiểm tra |
| [Script kiểm thử API](docs/Testing/ba-api.mjs) | Kiểm tra các quy tắc BA trên API và cơ sở dữ liệu cục bộ |
| [Ảnh minh chứng](docs/Testing/envidence) | 44 ảnh chụp các luồng đăng ký, chuyến đi, lời mời, lịch trình, địa điểm, bình chọn và quỹ nhóm |

### Kết quả và giới hạn

- PDF ghi nhận **38/38 ca theo use case Pass** và **13/13 ca API Pass**. Nhóm API là minh chứng bổ sung cho các ca use case, không cộng thành số ca độc lập.
- JSON thực tế chứa **14 ca API: 13 Pass, 1 Fail**. Ca **BA-API-14** (giữ lịch sử khi sửa khoản chi) chưa được đưa vào PDF; cần đồng bộ báo cáo với kết quả này.
- Phép kiểm tra BA-API-14 hiện dựa vào số lượng khoản chi, chưa đủ để xác nhận lịch sử điều chỉnh; cần cải thiện phép kiểm tra và chạy lại trước khi kết luận về hành vi hiện tại.
- Ca BA-09-01 dẫn tới hai tài liệu Word chưa được đính kèm. Một số mã ảnh minh chứng khác mã ca trong PDF, cần đối chiếu theo nội dung.
- Đây là kết quả đã lưu ngày **18/12/2026**, không phải kết quả chạy lại trên phiên bản ứng dụng hiện tại.

### Điều kiện chạy script

Script cần Node.js có `fetch`, API tại `http://localhost:3000`, Docker với container PostgreSQL `travelgo-api-db-1`, hai file đầu vào `data.json` và `ba.json` đặt cạnh script, cùng đường dẫn log OTP truyền qua đối số dòng lệnh. Hai file đầu vào hiện chưa được cung cấp trong repo, nên chưa thể chạy lại chỉ từ bản checkout này.

Script có thao tác tạo/sửa dữ liệu và cập nhật hạn bình chọn trực tiếp trong DB; chỉ chạy trên môi trường kiểm thử riêng với dữ liệu thử. Không đưa token đăng nhập hoặc mã OTP thật vào repo.
