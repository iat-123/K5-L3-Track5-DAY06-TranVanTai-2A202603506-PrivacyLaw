# DPIA · FaceCheck và SafeScore · Nhóm TranVanTai

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck quét khuôn mặt tài xế đầu mỗi ca để chống cho mượn tài khoản; SafeScore ghi GPS, tốc độ, gia tốc để tính điểm an toàn hằng tuần, dùng cho xếp chuyến và thưởng phạt; áp dụng cho toàn bộ tài xế CaseCo; chưa triển khai, đang xin duyệt.
- Bên kiểm soát dữ liệu: CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (so khớp khuôn mặt, Singapore); nhà cung cấp đám mây vùng Singapore (sao lưu kho tài xế) · Lưu ý: SDK phân tích và FaceCheck ở phần "cải thiện mô hình" không phải bên xử lý mà là bên thứ ba, vì dùng dữ liệu cho mục đích của chính họ.
- Số tài xế bị ảnh hưởng (ước lượng): toàn bộ tài xế đang hoạt động; chưa có số liệu, cần Vận hành cung cấp.

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
  - anh_cccd: giấy tờ tùy thân, lộ ra thì có thể bị dùng để giả danh.
  - anh_khuon_mat: dữ liệu sinh trắc học, không thay được như mật khẩu.
  - vector_khuon_mat: sinh trắc học đã mã hóa thành số, vẫn dùng để nhận diện được người.
  - toa_do_gps: vị trí liên tục, lộ ra nơi ở, thói quen, nơi tài xế lui tới cả ngoài giờ làm.
  - danh_sach_ung_dung: hành vi, suy ra được sức khỏe, tôn giáo, tài chính, xu hướng cá nhân qua các app đã cài.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: quét mỗi ca nhưng chỉ giữ ket_qua_khop và thoi_diem_quet, xóa ảnh ngay sau khi so khớp; nếu muốn giảm hơn nữa thì quét ngẫu nhiên kèm quét khi có dấu hiệu bất thường (đổi thiết bị, khiếu nại của khách, đăng nhập ở vị trí lạ); khóa tài khoản sau 2 lần không khớp phải có người xem lại.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: anh_cccd chỉ cần một lần lúc đăng ký để tạo vector mẫu, nên gửi mỗi ca là thu và chuyển ra nước ngoài quá mức cần; sau khi có vector mẫu thì so khớp ảnh mặt với vector, không gửi CCCD nữa.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Chỉ thu khi tài xế đang chở khách hoặc đang trên đường đón khách. Phanh gấp phát hiện bằng gia tốc chứ không bằng GPS, nên GPS lấy vài giây một lần (ví dụ 5 giây) là đủ để so tốc độ với giới hạn đường. Gia tốc 50 lần/giây nên xử lý ngay trên điện thoại, chỉ gửi về kho các sự kiện (phanh gấp, tăng tốc gấp, vào cua gắt) thay vì gửi dữ liệu thô.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: danh_ba_dien_thoai – tắt trong cấu hình SDK và xóa dữ liệu đã thu; danh_sach_ung_dung – tắt trong cấu hình SDK và xóa dữ liệu đã thu; nếu SDK không cho tắt từng mục thì gỡ SDK; so_dien_thoai – bỏ khỏi bản sao lưu kho tài xế, hoặc bổ sung mục đích quản lý tài khoản tài xế nếu thật sự cần.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: đàm phán lại để cấm FaceCheck dùng ảnh cho mô hình của họ và buộc xóa ảnh ngay sau khi so khớp thay vì giữ 90 ngày; nếu FaceCheck không chịu sửa thì đổi nhà cung cấp.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) app_tai_xe → facecheck_sg: anh_khuon_mat; (2) kho_tai_xe → facecheck_sg: anh_cccd; (3) kho_tai_xe → sao_luu_sg: 13 trường gồm ảnh mặt, vector, CCCD, GPS; (4) app_tai_xe → sdk_ben_thu_ba: danh bạ, danh sách ứng dụng (giả định máy chủ ở nước ngoài); (5) facecheck_sg → cải thiện mô hình: anh_khuon_mat.
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Lập hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (Mẫu 09, kèm 01a/01b, theo NĐ 356 Điều 18) và gửi A05 Bộ Công an trong 60 ngày kể từ lần chuyển đầu tiên (Luật 91 Điều 20). Chặng (4) nên chặn hẳn thay vì lập hồ sơ, vì không có cơ sở pháp lý, hồ sơ không hợp thức hóa được. Chặng (5) cũng phải dừng qua đàm phán ở mục 3. Chặng (2) giảm xuống chỉ một lần lúc đăng ký. Sau khi sửa, hồ sơ chỉ còn cần cho chặng (1), (2), (3).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Trước khi bật, tài xế phải được thấy ngay trên màn hình chính, không giấu sau link: dữ liệu nào bị thu (ảnh mặt, CCCD, GPS, tốc độ, gia tốc), dùng để làm gì, ai nhận (FaceCheck, đám mây Singapore), dữ liệu ra nước ngoài, lưu bao lâu, điểm an toàn ảnh hưởng thế nào tới ưu tiên nhận cuốc và thưởng phạt, cách khiếu nại và phản đối.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: nút khiếu nại trong app; nhân viên bộ phận Vận hành tài xế xem lại trong thời hạn cụ thể (đề xuất 24 giờ với khóa tài khoản, 5 ngày làm việc với điểm an toàn); trong lúc chờ được mở khóa tạm, kèm cách xác minh thay thế như gọi video với nhân viên; kết quả xem lại phải có giải thích.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: anh_khuon_mat – xóa ngay sau khi so khớp, ở cả CaseCo và FaceCheck; anh_cccd – xóa sau khi tạo vector mẫu, trừ khi Pháp chế xác nhận có luật buộc giữ; vector_khuon_mat – giữ đến khi tài xế nghỉ rồi xóa (giống H6); ket_qua_khop và thoi_diem_quet – giữ 6 tháng để xử lý khiếu nại (giả định); GPS thô – giữ 30 ngày để xử lý khiếu nại điểm tuần, sau đó xóa và chỉ giữ diem_an_toan cùng các sự kiện đã tổng hợp; bản sao lưu cũng theo đúng các thời hạn này khi xoay vòng.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: Phản đối qua nút trong app hoặc email DPO; phản hồi trong 2 ngày làm việc, thực hiện trong 15 ngày, hoặc 20 ngày nếu bên xử lý phải cùng làm (NĐ 356 Điều 5). Có phải báo FaceCheck và nhà cung cấp sao lưu nếu yêu cầu liên quan dữ liệu họ đang giữ; đó cũng là lý do áp hạn 20 ngày.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): Chắc chắn: nếu lộ ảnh, vector hoặc GPS thì phải thông báo trong 72 giờ (NĐ 356 Điều 29). Câu hỏi cho Pháp chế: (1) 72 giờ là hạn báo A05, báo tài xế hay cả hai; (2) dùng mẫu thông báo nào; (3) hồ sơ sự cố lưu bao lâu; (4) nếu lộ xảy ra ở FaceCheck hoặc đám mây Singapore thì hợp đồng phải buộc họ báo CaseCo trong bao lâu để CaseCo kịp hạn 72 giờ.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

Không chấp nhận phiên bản như đặc tả hiện tại; chỉ ký cho phiên bản đã áp đủ biện pháp ở rui-ro.csv. Nếu thiếu bất kỳ điều kiện "trước khi triển khai" nào thì kết luận chuyển thành DUNG.

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có):
  - Trước khi triển khai:
    1. P5 – tắt thu danh_ba_dien_thoai và danh_sach_ung_dung trong SDK hoặc gỡ SDK, yêu cầu bên SDK xóa dữ liệu đã nhận; việc này phải làm ngay dù tính năng có triển khai hay không, vì không có cơ sở pháp lý.
    2. P6 – ký lại hợp đồng với FaceCheck: cấm dùng ảnh cho mô hình của họ, xóa ảnh ngay sau khi so khớp, báo sự cố cho CaseCo ngay khi phát hiện; nếu không ký được thì không bật FaceCheck.
    3. Bỏ khóa tài khoản tự động, thay bằng nhân viên xem lại trong 24 giờ kèm xác minh thay thế và mở khóa tạm.
    4. Chỉ thu GPS khi đang chở hoặc đang đón khách, 5 giây một lần.
    5. Chỉ gửi anh_cccd một lần lúc đăng ký.
    6. Màn hình thông báo đầy đủ trước khi bật và nút khiếu nại trong app.
    7. Áp thời hạn lưu như mục 5.3.
    8. Lập hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài cho các chặng còn giữ (app → FaceCheck, kho → FaceCheck, kho → sao lưu).
  - Trong 3 tháng đầu:
    9. Nộp hồ sơ cho A05 trong hạn 60 ngày kể từ lần chuyển đầu tiên.
    10. Đo tỉ lệ so sai của FaceCheck theo từng nhóm tài xế và báo cáo.
    11. Đo số vụ cho mượn tài khoản và số khiếu nại điểm an toàn để đánh giá lại.
    12. Bỏ so_dien_thoai khỏi bản sao lưu hoặc bổ sung mục đích quản lý tài khoản.
    13. Pháp chế trả lời các câu hỏi còn treo (hạn 72 giờ báo ai, mẫu thông báo, có phải giữ anh_cccd không, căn cứ lưu hóa đơn).
  - Sau 3 tháng làm lại DPIA nếu số liệu cho thấy có thể giảm tần suất quét.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Rủi ro còn lại cao nhất là 3, gồm R1, R5 và R6, đều 1×3. R1 chấp nhận được có điều kiện: khả năng lộ đã giảm mạnh vì ảnh bị xóa ngay sau khi so khớp, chỉ còn vector và kết quả; đổi lại CaseCo chặn được khoảng 41 vụ cho mượn tài khoản mỗi quý, tức là bảo vệ an toàn cho hành khách. Các cách không dùng sinh trắc học như OTP hay khóa theo thiết bị không giải quyết được vấn đề, vì người cho mượn thường đưa luôn điện thoại hoặc mã OTP cho người mượn; chỉ khuôn mặt mới chứng minh được đúng người đang lái. Tuy vậy, nên dùng khóa theo thiết bị làm lớp đầu, và sau 3 tháng xem lại xem có thể chuyển sang quét ngẫu nhiên kèm quét khi có dấu hiệu bất thường hay không. R5 và R6 không phải là rủi ro được chấp nhận để đổi lấy lợi ích nào: hai việc này không có cơ sở pháp lý và phải dừng. Điểm 1×3 còn lại chỉ phản ánh dữ liệu đã lỡ gửi đi trước đây, không thu hồi chắc chắn được; vì vậy điều kiện là dừng ngay và yêu cầu xóa có xác nhận bằng văn bản.
- Người ký (owner nghiệp vụ): Trưởng vận hành tài xế · Nhân sự bảo vệ dữ liệu: DPO CaseCo · Ngày: 07/12/2026
