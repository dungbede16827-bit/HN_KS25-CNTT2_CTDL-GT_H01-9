# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:Phạm Tấn Dũng
- **Lớp:CNNT-2
- **Link repository:https://github.com/dungbede16827-bit/HN_KS25-CNTT2_CTDL-GT_H01-9.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://share.gemini.google/wtsxrNh92h83

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

Về pytest (Mục 4.7): "Hãy viết hoàn chỉnh 2 hàm test_roi_khach_tiem_cuoi_hang() và test_roi_khach_tiem_dau_hang() trong test_roi_hang.py để kiểm tra giá trị trả về, danh sách phần tử, kích thước và con trỏ head/tail sau khi rời hàng (kèm thêm phần tử mới khi xoá cuối)."
Về kiểm chứng và độ phức tạp (Mục 4.8): "Dựa vào kiem_chung.py và cấu trúc bai_lam_pha2.md, hãy cho biết kết quả kỳ vọng của TH1 đến TH4, cách điền bảng 4.8(a), độ phức tạp xấu nhất của từng bước trong roi_hang, và giải thích vì sao đổi sang danh sách liên kết đôi thì độ phức tạp tổng thể của roi_hang vẫn không giảm."
> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

````text
2 passed in 0.01s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```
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
| TH1. Hàng rỗng |Đúng | |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng |Đúng | |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới |Đúng | |
| TH4. Mã tiêm chủng không có trong hàng |Đúng | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n)| Trong trường hợp xấu nhất phải duyệt tuần tự qua toàn bộ n node của danh sách liên kết đơn.|
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) |O(1) |Chỉ cần cập nhật lại con trỏ next của node đứng trước và tail (nếu xoá node cuối) trong thời gian hằng số. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, vì bước tìm node có giá trị value vẫn phải duyệt tuần tự tối đa n phần tử nên tổng độ phức tạp vẫn là O(n); danh sách liên kết đôi chỉ giúp thao tác gỡ node hoặc tìm node đứng trước đạt O(1) khi đã có sẵn con trỏ tới node đó.
