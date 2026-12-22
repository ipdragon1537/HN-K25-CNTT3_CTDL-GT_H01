# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Trần Nhật Long
- **Lớp:** CNTT3
- **Link repository:** https://github.com/ipdragon1537/HN-K25-CNTT3_CTDL-GT_H01.git
- **Hệ điều hành (Windows/macOS):** Window 
- **Phiên bản Python (gõ `python --version`):** 3.14.2

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Phải duyệt hết toàn bộ danh sách và kiểm tra xem nó có trùng với mã tiêm hay không thì tốn O(1) |
| loc_trung | O(n^2) | Vì 2 lồng vòng for lồng nhau |
| goi_het | O(n) | Vì đây là gọi lần lượt |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size
 
## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [ ] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [ ] hoan_tac đẩy thao tác vào _lam_lai
- [ ] lam_lai
- [ ] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
ABBA

```

### b) Tên lỗi Python báo

```text
IndexError: list index out of the range

```

### b) Nguyên nhân

Vì điều kiện len(ma) == 1 gặp cả 2 trường hợp đúng cho đệ quy, hàm vẫn chạy đúng với những trường hợp đúng và kể cả là trường hợp sai
