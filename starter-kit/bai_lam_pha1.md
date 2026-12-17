# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Nguyễn Ngô Quốc Thịnh 
- **Lớp:** CNTT5
- **Link repository:** https://github.com/CTDLGT/HCM-K25-CNTT5__CTDL-GT_H09 
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** 3.12.9
 
## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Vòng lặp **for** duyệt tối đa **n** khách và mỗi lần chạy chỉ so sánh trực tiếp trong O(1) |
| loc_trung | O(n^2) | Vòng lặp **for** chạy **n** lần, bên trong mỗi lần chạy **not in ket_qua** tốn O(n) |
| goi_het | O(n^2) | Vòng lặp **while** chạy **n** lần, mỗi khi gọi **ds_cho.pop(0)** phải dồn toàn bộ tất cả phần tử mất O(n) |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
VXXV

```

### b) Tên lỗi Python báo

```text
IndexError

```

### b) Nguyên nhân
Do khi chạy đối chiếu **len(ma) == 1** dẫn đến không đối xứng được khi tới chạy tới ma[0] nên lỗi.