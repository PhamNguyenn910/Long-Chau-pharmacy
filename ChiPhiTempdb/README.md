# Đo chi phí tempdb của row versioning

Phần của Hiếu, dùng cho mục 2.4 và 5.4 của outline. Quản lý chạy báo cáo bảng giá ở mức `SNAPSHOT` khoảng 60 giây. Trong lúc đó một nhân viên điều chỉnh giá hàng loạt. Đo dung lượng version store trong tempdb trước, trong và sau báo cáo.

## Các file

| File | Việc |
| --- | --- |
| `CP_0_TaoThuTuc.sql` | Tạo `LapBaoCaoBangGia` (SNAPSHOT, đọc tổng giá, chờ 30 giây, đọc lại, chờ thêm 30 giây rồi commit) và `DieuChinhGiaHangLoat` (mỗi lượt là một giao tác: tăng giá 1000 rồi giảm 1000). Chạy 1 lần. |
| `CP_1_DoDungLuong.sql` | Đo version store của CSDL và của cả tempdb, kèm danh sách giao tác SNAPSHOT đang mở. |
| `CP01_Snapshot/BaoCao.sql` | Cửa sổ quản lý chạy báo cáo. |
| `CP01_Snapshot/CapNhat.sql` | Cửa sổ nhân viên chạy 500 lượt điều chỉnh giá. |
| `test_runs/` | Ảnh kết quả. |

Mỗi lượt điều chỉnh là một giao tác riêng, vì trong một giao tác mỗi dòng chỉ sinh một phiên bản cũ. Giá tăng rồi giảm nên bảng giá cuối cùng không đổi.

## Cách chạy

1. Chạy `CP_1_DoDungLuong.sql` (lần đo 1, trước).
2. Chạy `BaoCao.sql`, rồi ngay sau đó chạy `CapNhat.sql`.
3. Khi `CapNhat` xong mà báo cáo còn chạy, chạy `CP_1_DoDungLuong.sql` (lần đo 2).
4. Khi báo cáo xong, chờ khoảng 1 phút rồi chạy `CP_1_DoDungLuong.sql` (lần đo 3).

## Kết quả

Chạy ngày 04/12/2026 trên SQL Server của Hiếu, CSDL `LongChau_Locking` (ADR tắt, nên version store nằm trong tempdb).

| Lần đo | Thời điểm | Kỳ vọng | Version store CSDL (KB) | Version store tempdb (KB) | Giao tác SNAPSHOT đang mở | Bằng chứng |
| --- | --- | --- | ---: | ---: | --- | --- |
| 1. Trước | 17:24:43 | Gần 0 | 0 | 0 | Không có | [Ảnh](test_runs/do_1_truoc.png) |
| 2. Báo cáo đang mở | 17:28:39 | Tăng | 8.832 | 8.832 | Phiên 58, đã mở 13 giây | [Ảnh](test_runs/do_2_snapshot_dangmo.png) |
| 3. Sau báo cáo khoảng 1 phút | 17:31:10 | Về gần 0 | 0 | 0 | Không có | [Ảnh](test_runs/do_3_sau_commit.png) |

Báo cáo chạy 60,0 giây, hai lần đọc tổng giá bằng nhau (12.907.000), `MaKetQua = 0`. [Ảnh báo cáo](test_runs/bao_cao.png). Cập nhật 500 lượt chạy 1,9 giây, không bị báo cáo chặn. [Ảnh cập nhật](test_runs/cap_nhat.png)

## Giải thích cho báo cáo

- Mỗi lần cập nhật một dòng khi CSDL cho phép SNAPSHOT, SQL Server chép phiên bản cũ của dòng vào version store trong tempdb.
- Khi còn một giao tác SNAPSHOT đang mở, các phiên bản này phải được giữ lại vì giao tác đó có thể cần đọc. Vì vậy dung lượng tăng lên 8.832 KB, dù dữ liệu thật trong bảng không đổi.
- Khi báo cáo kết thúc, tiến trình dọn dẹp nền xóa các phiên bản không còn ai cần, dung lượng về 0.
- Đánh đổi: SNAPSHOT và RCSI giúp người đọc không chặn người ghi (cập nhật chỉ mất 1,9 giây), nhưng tốn tempdb. Giao tác SNAPSHOT càng dài và cập nhật càng nhiều thì version store càng lớn. Cần theo dõi tempdb và tránh giữ giao tác SNAPSHOT mở lâu.
