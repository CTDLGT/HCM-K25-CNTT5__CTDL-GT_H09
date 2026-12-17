# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Nguyễn Ngô Quốc Thịnh 
- **Lớp:** CNTT5
- **Link repository:** https://github.com/CTDLGT/HCM-K25-CNTT5__CTDL-GT_H09 
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  https://chatgpt.com/share/6b235285-ac94-83ec-b9fc-0cf0567e52ff

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
..                                                                       [100%]
2 passed in 0.05s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng | Đúng | |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | Đúng | |
| TH4. Mã tiêm chủng không có trong hàng | Đúng | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Nếu mã không có trong hàng, phải duyệt cả n node. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cần cập nhật một số cố định các liên kết, đầu hoặc cuối hàng và bộ đếm. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, toàn bộ roi_hang vẫn có độ phức tạp O(n) trong trường hợp xấu nhất. Liên kết ngược không giúp tìm nhanh hơn lần xuất hiện đầu tiên của value, còn bước gỡ khi biết node đứng trước đã là O(1).