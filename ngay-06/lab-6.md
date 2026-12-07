# Lab 6 · Ghi kết quả · Nhóm TranVanTai

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H4), và kết luận sau khi chữa: kết luận LUAT_KHAC. Lúc đầu KHAN_CAP_AN_NINH nghe hợp lý vì có cơ quan điều tra, nhưng đây là một văn bản yêu cầu điều tra bình thường, không phải tình huống khẩn cấp; cơ quan điều tra lấy tài liệu theo Bộ luật Tố tụng hình sự nên cơ sở là luật khác. Có cơ sở rồi vẫn phải tối thiểu: chỉ gửi đúng chuyến được yêu cầu và ghi nhật ký bàn giao.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H2 – cùng là vị trí và lịch sử chuyến, dùng để chở khách thì cần cho hợp đồng nên được; dùng để gửi quảng cáo là mục đích khác, phải có đồng ý riêng, khách chưa bật ô thì không được. Kết luận đổi theo mục đích chứ không theo loại dữ liệu.
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: B là màn hình duy nhất hợp lệ; C hỏng điều kiện tự nguyện (bấm "Để sau" thì không nhận được cuốc). C đạt "từng mục đích" vì chỉ xin cho một mục đích xác thực; C đạt "biết rõ" nhưng thông tin bị đẩy sau link "Xem chi tiết" nên dễ bị hỏi lại; B đạt "biết rõ" nhưng "90 ngày gần nhất" là khoảng dữ liệu dùng để chọn ưu đãi chứ chưa phải thời hạn lưu.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Không – có bản sao trái phép không phải lý do để kéo dài hạn, vì đó là lỗi của CaseCo chứ không phải của khách; nếu 30 ngày không có căn cứ riêng thì hạn đúng là 20 ngày (có bên xử lý cùng làm), tức 25/11, và hoàn thành 04/12 là trễ |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý – 15 ngày, chỉ CaseCo xử lý, phản hồi trễ 1 ngày |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý – 20 ngày vì nhà mạng gửi SMS là bên xử lý phải cùng làm; lưu ý script tính "hôm nay" là 08/12, tính theo ngày 07/12 thì hạn phản hồi hết trong hôm nay nên mai mới trễ |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Không – cùng lý do như Y02, hạn nên là 20 ngày tức 20/12, và bản sao ở đối tác bảo hiểm phải được xử lý như một sự cố riêng |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: file_excel_doi_tac (nhân viên xuất Excel từ kho_phan_tich gửi đối tác bảo hiểm, tháng 9/2026); đã thêm vào bản đồ với mục đích KHAC, cơ sở KHONG_CO.
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: he_thong_ke_toan – hóa đơn, chứng từ phải lưu theo thời hạn luật kế toán buộc; hạn chế truy cập rồi xóa khi hết hạn.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: tuổi gộp khoảng 10 năm, giữ quận, giữ giới tính; k = 3, l = 1, 4 nhóm, không bỏ dòng nào.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: Quận 3 · Nữ · 30–39 – cả 3 người cùng đến Bệnh viện Ung bướu, nên biết một người thuộc nhóm là suy ra chắc chắn điểm đến (tấn công đồng nhất, l = 1).
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: chưa làm.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 5 · số trường thu thừa: 3 (danh_ba_dien_thoai, danh_sach_ung_dung, so_dien_thoai)
- Rủi ro còn lại cao nhất sau biện pháp: 3 (R1, R5, R6) · kết luận trong `dpia.md`: CHAP_NHAN_CO_DIEU_KIEN
- Câu hỏi nhóm muốn gửi Pháp chế: (1) hạn 72 giờ là báo A05, báo tài xế hay cả hai; (2) thông báo sự cố dùng mẫu nào; (3) hồ sơ sự cố lưu bao lâu; (4) hợp đồng phải buộc FaceCheck và đám mây Singapore báo sự cố cho CaseCo trong bao lâu; (5) căn cứ và thời hạn lưu hóa đơn, chứng từ theo Luật Kế toán 88/2015 (Điều 41?) và Nghị định 174/2016; (6) có luật nào buộc giữ anh_cccd sau khi đã tuyển xong không.

**Kết luận:** Bấm Đồng ý không có nghĩa là công ty làm gì cũng được: đồng ý chỉ hợp lệ khi tự nguyện, cho từng mục đích, biết rõ, có hành động khẳng định và rút lại được; nhiều việc không cần đồng ý vẫn hợp pháp, còn có việc như bán dữ liệu thì đồng ý cũng không cứu được. Câu cần hỏi không phải "khách đã bấm chưa" mà là "việc này dựa trên cơ sở nào, cho mục đích nào, và có làm quá mức cần không".
