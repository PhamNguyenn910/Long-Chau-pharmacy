# TH2 Nhập bổ sung hàng (non-repeatable read)

Phần của Hiếu, dùng cho mục 4.2 của outline. Mặt hàng `MH0002` tồn 0 trong `LongChau_Locking`. NV1 tra cứu tồn kho cho khách, mời khách chờ 15 giây rồi đọc lại trong cùng giao tác. Trong lúc đó NV2 nhập thêm 10 sản phẩm và commit. Nếu hai lần đọc của NV1 khác nhau thì có non-repeatable read.

## Các file

| File | Việc |
| --- | --- |
| `TH2_0_TaoThuTuc.sql` | Tạo `TraCuuTonKhoRoiKiemTraLai` (NV1, mức cô lập truyền qua `@MucCoLap`) và `NhapBoSungHang` (NV2, luôn `READ COMMITTED`). Chạy 1 lần. |
| `TH2_1_Reset.sql` | Đưa `MH0002` về tồn 0. Chạy trước mỗi lượt. |
| `TH2_2_KiemTra.sql` | So tồn cuối với 10 (0 ban đầu + 10 NV2 nhập). Chạy sau mỗi lượt. |
| `NR0x_.../..._NV1_...sql`, `..._NV2_...sql` | Script cho 2 cửa sổ của từng cấu hình. |
| `NR02_RepeatableRead/NR02_TheoDoiKhoa.sql` | Xem khóa trên dòng `MH0002` trong lúc NV2 đang chờ. |
| `NR0x_verify/` | Ảnh Results và Messages của lượt chạy. |

## Cách chạy một lượt

1. Chạy `TH2_1_Reset.sql`.
2. Mở script NV1 và NV2 của cùng một cấu hình ở 2 cửa sổ riêng.
3. Chạy NV1. Khi Messages hiện "Đọc lần 1", chạy NV2 trong vòng vài giây.
4. Với NR02, trong lúc NV2 đang chờ, chạy `NR02_TheoDoiKhoa.sql` ở cửa sổ thứ ba.
5. Khi cả hai xong, chạy `TH2_2_KiemTra.sql` và chụp Results, Messages của từng cửa sổ.

## Kết quả

Chạy ngày 04/12/2026 trên SQL Server của Hiếu (SSMS, Windows), CSDL `LongChau_Locking` (RCSI tắt, cho phép SNAPSHOT). Giờ lấy từ Messages.

| Cấu hình | Mức cô lập NV1 | Kỳ vọng | Quan sát | NV2 chạy (giây) | Tồn cuối | Bằng chứng |
| --- | --- | --- | --- | ---: | --- | --- |
| NR01 | `READ COMMITTED` | Có non-repeatable read, NV2 không phải chờ | Đọc lần 1 = 0 (16:54:40), NV2 nhập xong 16:54:43, đọc lần 2 = 10 (16:54:55) | 0,0 | 10, đúng | [NR01_verify](NR01_verify/) |
| NR02 | `REPEATABLE READ` | Không có non-repeatable read, NV2 bị chặn đến khi NV1 commit | Đọc 0 và 0. NV2 bắt đầu 16:38:28, chỉ xong lúc 16:38:40 ngay sau NV1 commit. Khóa: NV1 `S` GRANT, NV2 `X` WAIT trên cùng một dòng | 11,9 | 10, đúng | [NR02_verify](NR02_verify/) |
| NR03 | `SNAPSHOT` | Không có non-repeatable read, NV2 không phải chờ | Đọc 0 và 0, dù NV2 đã nhập xong và commit lúc 16:48:28 | 0,0 | 10, đúng | [NR03_verify](NR03_verify/) |

Cả ba cấu hình có `MaKetQua = 0` ở NV1 và NV2, NV1 chạy 15,0 giây (đúng bằng thời gian chờ khách).

## Giải thích cho báo cáo

- **READ COMMITTED (dùng khóa):** khóa S của câu đọc được nhả ngay khi đọc xong, nên NV2 cập nhật được ngay. Lần đọc thứ hai thấy giá trị NV2 vừa commit. Đây là non-repeatable read: cùng một giao tác đọc cùng một dòng hai lần ra hai giá trị.
- **REPEATABLE READ:** khóa S được giữ đến khi NV1 commit. Câu `UPDATE` của NV2 xin khóa X trên dòng đó và phải chờ (`X` WAIT). Hiện tượng bị chặn, đổi lại NV2 mất khoảng 12 giây chờ. Câu `UPDATE` tìm dòng thẳng theo khóa chính nên xin X ngay, không có khóa U.
- **SNAPSHOT:** NV1 đọc phiên bản dòng tại thời điểm giao tác bắt đầu (lưu trong version store ở tempdb), nên đọc lại vẫn ra 0. NV2 không bị chặn. Cái giá là dung lượng tempdb, xem [ChiPhiTempdb](../ChiPhiTempdb/README.md).
- Cả ba cấu hình đều cho tồn cuối đúng 10. Non-repeatable read không làm sai dữ liệu lưu trữ. Rủi ro nằm ở quyết định dựa trên lần đọc đầu, ví dụ báo khách hết hàng trong khi hàng đã về.

## Khuyến nghị cho tình huống này

Tra cứu tồn kho để tư vấn khách nên dùng `READ COMMITTED`, và kiểm tra lại tồn kho ngay lúc bán (trong câu `UPDATE` có điều kiện đủ hàng). Không nên giữ `REPEATABLE READ` qua thời gian chờ khách vì nó chặn việc nhập hàng. Nếu cần một giao tác đọc nhất quán mà không chặn người ghi, ví dụ báo cáo, thì dùng `SNAPSHOT` và chấp nhận chi phí tempdb.
