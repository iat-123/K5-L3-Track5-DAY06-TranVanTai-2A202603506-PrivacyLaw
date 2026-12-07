# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["app_tai_xe"] ==>|"anh_khuon_mat ⚠"| n1["facecheck_sg"]
    n2["kho_tai_xe"] ==>|"anh_cccd ⚠"| n1["facecheck_sg"]
    n1["facecheck_sg"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n2["kho_tai_xe"]
    n0["app_tai_xe"] -->|"tai_xe_id, anh_khuon_mat, thoi_diem_quet, toa_do_gps, toc_do ⚠"| n2["kho_tai_xe"]
    n2["kho_tai_xe"] -->|"tai_xe_id, toa_do_gps, toc_do, gia_toc ⚠"| n3["mo_hinh_diem"]
    n3["mo_hinh_diem"] -->|"tai_xe_id, diem_an_toan, muc_uu_tien"| n4["xep_chuyen"]
    n3["mo_hinh_diem"] -->|"tai_xe_id, ho_ten, diem_an_toan"| n5["bo_phan_thuong"]
    n2["kho_tai_xe"] ==>|"tai_xe_id, ho_ten, so_dien_thoai, anh_khuon_mat, vector_khuo ⚠"| n6["sao_luu_sg"]
    n0["app_tai_xe"] ==>|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n7["sdk_ben_thu_ba"]
    n1["facecheck_sg"] ==>|"anh_khuon_mat ⚠"| n8["facecheck_cai_thien_mo_hinh"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: app_tai_xe → facecheck_sg (1 trường, nhạy cảm: anh_khuon_mat)
- Ra nước ngoài: kho_tai_xe → facecheck_sg (1 trường, nhạy cảm: anh_cccd)
- Ra nước ngoài: kho_tai_xe → sao_luu_sg (13 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, anh_cccd, toa_do_gps)
- Ra nước ngoài: app_tai_xe → sdk_ben_thu_ba (2 trường, nhạy cảm: danh_sach_ung_dung)
- Ra nước ngoài: facecheck_sg → facecheck_cai_thien_mo_hinh (1 trường, nhạy cảm: anh_khuon_mat)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): danh_ba_dien_thoai, danh_sach_ung_dung, so_dien_thoai
