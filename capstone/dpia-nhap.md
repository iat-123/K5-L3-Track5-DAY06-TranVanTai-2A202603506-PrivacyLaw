# Capstone · Bản nháp DPIA · Gợi ý điểm đến · Nhóm TranVanTai

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: Mô hình học từ lịch sử chuyến để gợi ý điểm đến cho khách khi khách mở app đặt xe; áp dụng cho khách đã đồng ý; chưa triển khai, đang xin duyệt. · Bên kiểm soát: CaseCo · Bên xử lý, bên thứ ba: Không có bên xử lý hay bên thứ ba · Giả định: mô hình được huấn luyện và chạy trên hạ tầng của CaseCo đặt ở VN; nếu thực tế huấn luyện trên dịch vụ đám mây hoặc GPU thuê ở nước ngoài thì phải thêm một bên xử lý và một chặng ra nước ngoài, cần đội sản phẩm xác nhận.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| app_dat_xe | kho_phan_tich | khach_id; lich_su_chuyen; vi_tri | VN | CaseCo (ETL mỗi đêm) |
| kho_phan_tich | tap_huan_luyen_goi_y | khach_id; lich_su_chuyen; vi_tri | VN | CaseCo (ảnh chụp mỗi quý) |
| tap_huan_luyen_goi_y | mo_hinh_goi_y | khach_id; lich_su_chuyen; vi_tri | VN | CaseCo (giả định huấn luyện nội bộ) |
| app_dat_xe | mo_hinh_goi_y | khach_id; vi_tri | VN | CaseCo (vị trí hiện tại khi khách mở app để tính gợi ý) |
| mo_hinh_goi_y | app_dat_xe | khach_id; goi_y_diem_den | VN | CaseCo (gợi ý hiện cho đúng khách đó) |

Bản sao lưu app_dat_xe → sao_luu (Singapore) có liên quan gián tiếp. Bản sao lưu chứa lich_su_chuyen và vi_tri, cũng là nguồn của tính năng này, nhưng được giữ cho mục đích vận hành dịch vụ chứ không phải huấn luyện. Ghi vào DPIA để chốt hai điều: không được lấy bản sao lưu làm nguồn huấn luyện, và khi khách rút đồng ý huấn luyện thì bản sao lưu không cần xử lý. Vì vậy không tính đây là chặng ra nước ngoài của tính năng này.

## 3 · Mục đích và cơ sở pháp lý

Tách hai mục đích để khách cho phép được việc này mà từ chối việc kia.

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| 1 · Huấn luyện mô hình chung | DONG_Y (Luật 91/2025, Điều 9) · không có gợi ý thì vẫn chở khách được nên không dựa vào hợp đồng; dữ liệu của nhiều khách gộp lại để huấn luyện thì phải có đồng ý riêng | ma_gia_khach thay cho khach_id; lich_su_chuyen trong 12 tháng gần nhất; vi_tri làm tròn tới mức khu vực |
| 2 · Hiển thị gợi ý cho chính khách | DONG_Y (ô "Gợi ý điểm đến" chưa tích sẵn trong Cài đặt) · có thể lập luận đây là một phần dịch vụ, nhưng theo phép thử ở Chu trình 1 thì không cần nó vẫn chở được khách; tách riêng để khách nào từ chối huấn luyện vẫn nhận được gợi ý từ lịch sử của chính mình | khach_id; vi_tri hiện tại; lịch sử chuyến gần đây của chính khách |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: khach_id thật trong tập huấn luyện (mã giả là đủ); vi_tri chính xác tới mét (mức khu vực là đủ); lịch sử chuyến cũ hơn 12 tháng; các điểm đến nhạy cảm; dữ liệu của khách chưa đồng ý (ảnh chụp hiện đang lấy toàn bộ kho).
- Cách ít xâm phạm hơn đã cân nhắc:
  - Bắt buộc: loại bệnh viện, cơ sở tôn giáo, cơ sở pháp lý, nơi ở riêng khỏi cả dữ liệu huấn luyện lẫn gợi ý.
  - Dùng mã giả, vị trí theo khu vực, và bỏ những điểm đến có ít hơn k khách (k-ẩn danh như Chu trình 3).
  - Gợi ý chỉ dựa trên lịch sử của chính khách, tính ngay trên điện thoại: dùng cho khách không đồng ý huấn luyện; nếu chất lượng gần bằng thì có thể thay hẳn tập huấn luyện chung.
  - Differential privacy hoặc dữ liệu tổng hợp: chưa áp dụng vì cần thêm năng lực kỹ thuật, xem lại sau 3 tháng.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| R1 · Không có cơ sở: tập huấn luyện đang chụp toàn bộ kho nên có cả dữ liệu của khách chưa đồng ý | 3 | 2 | Lọc chỉ giữ khách đã đồng ý trước mỗi lần chụp; xóa ảnh chụp hiện có rồi chụp lại | DPO | 1×2 = 2 |
| R2 · Lộ lọt: gợi ý lộ điểm đến nhạy cảm, ví dụ "Bệnh viện Ung bướu" hiện ra khi người khác cầm điện thoại | 2 | 3 | Loại điểm đến nhạy cảm khỏi gợi ý; khách tắt được gợi ý và xóa từng gợi ý | Giám đốc sản phẩm | 1×2 = 2 |
| R3 · Quyền chủ thể: khách rút đồng ý hoặc phản đối (Y05) nhưng dữ liệu vẫn nằm trong mô hình đã học | 3 | 2 | Gỡ khỏi tập huấn luyện trong hạn 15 ngày; huấn luyện lại mô hình mỗi quý; nói rõ trong màn hình đồng ý rằng mô hình cập nhật chậm nhất sau một quý | Giám đốc sản phẩm | 2×1 = 2 |
| R4 · Lưu quá hạn: ảnh chụp mỗi quý lưu mãi, bản cũ còn dữ liệu của người đã rút đồng ý | 3 | 2 | Chỉ giữ ảnh chụp đang dùng và một bản trước để đối chiếu, xóa các bản cũ hơn | DPO | 1×1 = 1 |
| R5 · Suy luận ngược: mô hình "nhớ" điểm đến hiếm của một người cụ thể (như nhà riêng) rồi gợi ý ra cho người khác, hoặc bị dò ngược để biết ai có trong tập huấn luyện | 2 | 3 | Mã giả; vị trí theo khu vực; bỏ điểm đến có ít hơn k khách; kiểm tra rủi ro này trước mỗi lần phát hành mô hình | Giám đốc sản phẩm | 1×2 = 2 |
| R6 · Sai mục đích: kho_phan_tich cũng đẩy dữ liệu sang danh_sach_quang_cao, tập huấn luyện hoặc kết quả gợi ý có thể bị lấy sang làm quảng cáo | 2 | 2 | Phân quyền truy cập theo mục đích; ghi nhật ký; cấm dùng tập huấn luyện ngoài mục đích gợi ý | DPO | 1×2 = 2 |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): CHAP_NHAN_CO_DIEU_KIEN
  - Trước khi triển khai: (1) chỉ lấy dữ liệu của khách đã đồng ý, xóa ảnh chụp hiện tại; (2) màn hình đồng ý riêng cho huấn luyện và cho hiển thị gợi ý, đạt đủ 5 điều kiện như màn hình B; (3) mã giả thay khach_id, vị trí theo khu vực, chỉ dùng 12 tháng gần nhất; (4) loại điểm đến nhạy cảm khỏi dữ liệu huấn luyện và khỏi gợi ý; (5) quy trình gỡ dữ liệu khi khách rút đồng ý hoặc phản đối; (6) chỉ giữ hai ảnh chụp gần nhất; (7) xác nhận mô hình huấn luyện ở VN, nếu ở nước ngoài thì làm hồ sơ chuyển dữ liệu ra nước ngoài trước.
  - Trong 3 tháng đầu: (8) đo rủi ro mô hình nhớ dữ liệu từng người; (9) thử phương án gợi ý trên điện thoại và differential privacy; (10) đánh giá lại chu kỳ huấn luyện để rút ngắn thời gian dữ liệu của người đã rút còn nằm trong mô hình.
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? Chưa soát được, cần đối chiếu với RACI Ngày 2; owner tạm đặt là Giám đốc sản phẩm (tính năng gợi ý trong app), DPO CaseCo soát.
- Người ký: Giám đốc sản phẩm · DPO CaseCo soát · Ngày: 07/12/2026
