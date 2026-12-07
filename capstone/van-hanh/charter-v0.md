# Charter quản trị dữ liệu CaseCo · v0 · Nhóm TranVanTai

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): (a) Đặt xe, ghép tài xế, tính cước: THOA_THUAN (Luật 91/2025, Điều 19.1.d); (b) Gửi tiếp thị: DONG_Y (Luật 91/2025, Điều 9); (c) Lưu hóa đơn, chứng từ: LUAT_KHAC (Luật 91/2025, Điều 19.1.đ và Luật Kế toán 88/2015). Chọn ba hoạt động này vì chúng là ba loại cơ sở khác nhau, và ba ví dụ chuẩn cho từng loại.
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): Lấy màn hình B làm chuẩn: ô chưa tích sẵn; mỗi mục đích một ô; ghi lại thời điểm và phiên bản nội dung mỗi lần tích; rút ngay tại chỗ đã cho và có hiệu lực trong ngày. Thêm 4 quy tắc cấm: (1) không dùng "tiếp tục sử dụng là đồng ý" (màn hình A); (2) không buộc đồng ý mới được dùng dịch vụ hay nhận cuốc; việc nào cần cho hợp đồng thì dựa vào hợp đồng chứ không ép đồng ý (màn hình C); (3) rút không được khó hơn lúc cho, không bắt gửi email hay chờ ngày làm việc (màn hình D); (4) thông tin chính (dữ liệu nào, mục đích, ai nhận, ra nước ngoài hay không, lưu bao lâu) phải hiện ngay trên màn hình, không giấu sau link.
- Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: [ngay-06/ban-do-muc-dich.csv](../../ngay-06/ban-do-muc-dich.csv). Kênh nhận: app, email, tổng đài. Xác minh: yêu cầu gửi qua app thì đăng nhập là đủ; qua email hoặc tổng đài thì gửi OTP về SĐT đã đăng ký; không đòi thêm ảnh CCCD vì như vậy là thu thêm dữ liệu. Owner: DPO điều phối và chịu hạn; Trưởng CSKH chịu trách nhiệm nhận yêu cầu ở kênh tổng đài. Thời hạn (NĐ 356 Điều 5): phản hồi trong 2 ngày làm việc; thực hiện rút đồng ý, hạn chế, phản đối 15 ngày (20 nếu có bên ngoài); xem, sửa, cung cấp 10 ngày (15); xóa 20 ngày (30). Quy tắc: (1) mọi yêu cầu được tự động xác nhận đã nhận; hạn tính từ ngày nhận ở bất kỳ kênh nào; phản hồi trong 2 ngày làm việc (Y02, Y05 trễ, Y06 chưa phản hồi); (2) yêu cầu được chuyển tới mọi hệ thống theo bản đồ mục đích, nên thêm hệ thống mới thì phải cập nhật bản đồ trước; (3) chỉ được áp hạn dài hơn khi có bên xử lý hợp pháp phải cùng làm; bản sao trái phép không được dùng để kéo dài hạn mà phải xử lý như một sự cố; (4) dữ liệu luật buộc giữ (hóa đơn) thì hạn chế truy cập, báo rõ cho khách, hết hạn thì xóa.
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: Dữ liệu khách: sao_luu sang Singapore – chưa có hồ sơ, đang chạy nên có thể đã quá hạn 60 ngày, DPO lập và nộp ngay; danh_sach_quang_cao sang nền tảng quảng cáo – chưa có hồ sơ, tạm dừng tải tệp cho tới khi có hồ sơ và xác nhận khách đã đồng ý tiếp thị. Dữ liệu tài xế: app → FaceCheck (ảnh mặt) và kho → FaceCheck (CCCD, chỉ một lần lúc đăng ký) – đang lập, phải xong trước khi triển khai; kho → sao lưu Singapore – đang lập; SDK – chặn, không lập hồ sơ vì không có cơ sở; FaceCheck cải thiện mô hình – chặn qua hợp đồng, không lập hồ sơ.
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: [ngay-06/dpia.md](../../ngay-06/dpia.md) – FaceCheck và SafeScore: CHAP_NHAN_CO_DIEU_KIEN, rủi ro còn lại cao nhất 3 (R1, R5, R6), người ký Trưởng vận hành tài xế, DPO CaseCo; [capstone/dpia-nhap.md](../dpia-nhap.md) – Gợi ý điểm đến: CHAP_NHAN_CO_DIEU_KIEN, người ký Giám đốc sản phẩm, DPO CaseCo soát. Quy tắc chung: tính năng nào dùng dữ liệu sinh trắc học, dùng AI hoặc thuật toán để ra quyết định ảnh hưởng tới quyền lợi người dùng hay tài xế, theo dõi vị trí liên tục, hoặc chuyển dữ liệu ra nước ngoài thì bắt buộc làm DPIA và được DPO ký trước khi triển khai; DPIA được làm lại khi tính năng thay đổi mục đích, dữ liệu hoặc bên nhận.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): [ngay-06/khai-quat.json](../../ngay-06/khai-quat.json) – k ≥ 5, l ≥ 2; không công bố ô nào có ít hơn 10 chuyến; cột điểm đến nhạy cảm (cơ sở y tế, tôn giáo, pháp lý, nơi ở riêng) không được công bố ở mức từng chuyến, chỉ công bố dạng đếm tổng hợp đã đủ ngưỡng. Ghi chú: l ≥ 2 vẫn còn yếu (Chu trình 3 cho thấy vẫn đoán đúng tới khoảng 67%), dữ liệu sức khỏe nên dùng tiêu chí chặt hơn.
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: DPO CaseCo (dpo@caseco.vn) là nhân sự bảo vệ dữ liệu và là đầu mối nhận báo cáo sự cố. Nhân viên phát hiện sự cố phải báo DPO ngay, không chờ xác minh xong. Bên xử lý (FaceCheck, nhà cung cấp đám mây, nhà mạng gửi SMS) phải báo CaseCo theo thời hạn ghi trong hợp đồng. DPO quyết định thông báo và theo dõi hạn 72 giờ (NĐ 356 Điều 29). Câu hỏi còn chờ Pháp chế: 72 giờ là hạn báo A05, báo người bị ảnh hưởng hay cả hai; dùng mẫu thông báo nào; hồ sơ sự cố lưu bao lâu; bên xử lý phải báo CaseCo trong bao lâu.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>
