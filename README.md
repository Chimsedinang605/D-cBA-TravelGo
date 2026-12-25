# TravelGo – Portfolio Business Analyst

- **Người biên soạn:** Nguyen Hong ([Chimsedinang605](https://github.com/Chimsedinang605)).
- **Vai trò:** Business Analyst (BA) – phân tích nghiệp vụ và biên soạn bộ tài liệu TravelGo.
- **Kho tài liệu:** [Chimsedinang605/D-cBA-TravelGo](https://github.com/Chimsedinang605/D-cBA-TravelGo).

TravelGo là đề án ứng dụng hỗ trợ nhóm lập kế hoạch du lịch nội địa: tạo chuyến, mời thành viên, thống nhất lịch trình và theo dõi chi phí. Hồ sơ này cho thấy cách tôi chuyển bài toán sản phẩm thành yêu cầu, luồng nghiệp vụ và ca kiểm thử. [PRD](docs/ba/PRD.md) ghi rõ các giả thuyết, phạm vi đề xuất và quyết định còn chờ xác nhận.

## Portfolio BA · lộ trình xem nhanh cho HR

| Minh chứng | Xem trực tiếp | Điều thể hiện |
|---|---|---|
| Bối cảnh và phạm vi | [PRD](docs/ba/PRD.md) · [Vấn đề sản phẩm](docs/ba/01_product_scope_and_problem.md) | Xác định người dùng, bài toán, mục tiêu và ranh giới MVP đề xuất |
| User Story | [Danh sách User Story](docs/ba/user-stories/user-stories.md) | Viết nhu cầu theo vai trò, giá trị và mức ưu tiên |
| Use Case | [Danh mục 11 Use Case](docs/ba/use-cases/README.md) · [UC-02: Tạo chuyến đi](docs/ba/use-cases/UC-02-create-trip.md) | Đặc tả tác nhân, điều kiện, luồng chính và ngoại lệ |
| Acceptance Criteria | [Bộ tiêu chí chấp nhận](docs/ba/07_acceptance_criteria.md) · [AC của US-04](docs/ba/user-stories/user-stories.md#bộ-tiêu-chí-chấp-nhận-khởi-đầu--us-04-tạo-chuyến-đi) | Chuyển yêu cầu thành điều kiện có thể kiểm thử |
| Sơ đồ luồng | [Luồng chính và sơ đồ Mermaid](docs/ba/flows/MAIN_USER_FLOW.md) · [Sơ đồ theo actor](docs/ba/flows/ACTOR_ACTIVITY_DIAGRAMS.md) · [Luồng tạo và quản lý chuyến](docs/ba/flows/trip-management-flow.md) | Mô tả đường đi của người dùng và các nhánh quyết định |
| Prototype | [Màn hình tạo chuyến](docs/stitch/t_o_chuy_n_i/code.html) · [Lịch trình](docs/stitch/chi_ti_t_chuy_n_i_l_ch_tr_nh/code.html) · [Bình chọn](docs/stitch/xu_t_b_nh_ch_n/code.html) · [Design System](docs/stitch/travelgo_design_system.md) | Đối chiếu yêu cầu với bản thiết kế màn hình |
| Test case và kết quả | [Bảng test case, kết quả (PDF)](docs/Testing/test-case-and-result.pdf) · [Kết quả API (JSON)](docs/Testing/ba-api-results.json) · [Ảnh minh chứng](docs/Testing/envidence) | Theo dõi kết quả kiểm thử và truy vết về use case |

**Ví dụ đọc xuyên suốt:** [US-04: Tạo chuyến](docs/ba/user-stories/user-stories.md#bộ-tiêu-chí-chấp-nhận-khởi-đầu--us-04-tạo-chuyến-đi) → [UC-02](docs/ba/use-cases/UC-02-create-trip.md) → [luồng quản lý chuyến](docs/ba/flows/trip-management-flow.md) → [prototype tạo chuyến](docs/stitch/t_o_chuy_n_i/code.html) → [test case và kết quả](docs/Testing/test-case-and-result.pdf) (nhóm BA-02). Chuỗi này minh họa cách một nhu cầu được đặc tả rồi kiểm tra.

**Trạng thái minh chứng:** Bộ tài liệu BA là đề xuất, chưa có xác nhận phê duyệt đầy đủ của PO. PDF lưu **38/38 ca use case Pass** và **13/13 ca API Pass**; tệp JSON của lần chạy ngày **18/12/2026** có **14 ca API: 13 Pass, 1 Fail**. BA-API-14 liên quan lịch sử điều chỉnh khoản chi cần kiểm tra lại cách đo trước khi kết luận hành vi ứng dụng. Đây là kết quả đã lưu, không phải kết quả chạy lại trên phiên bản hiện tại. Các file HTML Stitch là bản xuất thiết kế; trên GitHub liên kết mở mã HTML, cần tải repo và mở trong trình duyệt để xem giao diện. Khung prototype tổng còn thiếu đường dẫn màn hình nên chưa được giới thiệu là bản tương tác hoàn chỉnh.

Xem [mục lục tài liệu BA đầy đủ](docs/ba/README_BA.md) và [ma trận truy vết](docs/ba/12_traceability_matrix.md) nếu muốn đọc sâu hơn. Ma trận dùng một số mã cũ; khi có khác biệt, đối chiếu với User Story và Use Case ở bảng trên.

## Thiết kế giao diện Stitch

Bản export tại [`docs/stitch`](docs/stitch) gồm **25 file HTML** (23 màn hình mobile, một trang prototype tổng và một màn Admin Web), ảnh đi kèm và tài liệu hệ thống thiết kế.

| Nội dung | Liên kết |
|---|---|
| Hệ thống thiết kế: màu sắc, kiểu chữ, thành phần giao diện | [TravelGo Design System](docs/stitch/travelgo_design_system.md) |
| Tổng quan | [Màn hình Tổng quan](docs/stitch/t_ng_quan/code.html) |
| Đăng nhập / Đăng ký | [Đăng nhập OTP](docs/stitch/ng_nh_p_s_t_otp/code.html) · [Đăng ký](docs/stitch/ng_k_t_i_kho_n/code.html) |
| Chuyến đi và lịch trình | [Danh sách chuyến](docs/stitch/danh_s_ch_chuy_n_i/code.html) · [Tạo chuyến](docs/stitch/t_o_chuy_n_i/code.html) · [Lịch trình](docs/stitch/chi_ti_t_chuy_n_i_l_ch_tr_nh/code.html) |
| Cộng tác nhóm | [Thành viên và lời mời](docs/stitch/th_nh_vi_n_l_i_m_i/code.html) · [Bình chọn](docs/stitch/xu_t_b_nh_ch_n/code.html) |
| Chi phí và quỹ | [Chi phí](docs/stitch/chi_ti_t_chuy_n_i_chi_ph/code.html) · [Quỹ nhóm](docs/stitch/qu_nh_m/code.html) · [Quyết toán VietQR](docs/stitch/quy_t_to_n_vietqr/code.html) |
| Khám phá | [Địa điểm](docs/stitch/a_i_m/code.html) · [Chi tiết địa điểm](docs/stitch/chi_ti_t_a_i_m/code.html) · [Yêu thích](docs/stitch/y_u_th_ch/code.html) |
| Quản trị | [Admin Web Desktop](docs/stitch/travelgo_admin_web_desktop/code.html) |
| Khung trình diễn | [Prototype tổng](docs/stitch/prototype_t_ng_t_c_travelgo/code.html) |

**Cách xem:** tải repo về, mở file `code.html` của từng màn hình bằng trình duyệt. Trên GitHub, các liên kết HTML hiển thị mã nguồn. Cần kết nối Internet để tải Tailwind CSS, Google Fonts và biểu tượng từ CDN.

**Trạng thái bản export:** trang prototype tổng đang tham chiếu các đường dẫn `../screens/...` chưa có trong repo, nên khung chuyển màn chưa chạy được với cấu trúc hiện tại. Các màn HTML được lưu để tham khảo thiết kế; chưa xác nhận toàn bộ tương tác hoặc tích hợp backend.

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
