Phân tích lỗi: ô "Chuyến rẻ nhất"
1. Cây chia và các lần trộn của mã hiện tại
Dữ liệu ban đầu:
trips = [
    ("05:30", 250, "FT101"),
    ("06:30", 290, "FT108"),
    ("07:00", 310, "FT102"),
    ("09:15", 250, "FT103"),
    ("10:00", 275, "FT110"),
    ("13:00", 290, "FT105")
]


Merge Sort chia danh sách thành hai nửa, sau đó tiếp tục chia đến khi mỗi phần chỉ còn một phần tử.

Cây chia:
                  [FT101 FT108 FT102 FT103 FT110 FT105]
                       /                         \
             [FT101 FT108 FT102]            [FT103 FT110 FT105]
                /          \                   /          \
            [FT101]     [FT108 FT102]       [FT103]    [FT110 FT105]
                         /       \                       /       \
                      [FT108]  [FT102]                [FT110]  [FT105]


Các lần trộn:
Lần trộn	Kết quả
FT108 và FT102	FT108, FT102
FT101 và phần bên trái	FT101, FT108, FT102
FT110 và FT105	FT110, FT105
FT103 và phần bên phải	FT103, FT110, FT105
Trộn hai nửa cuối cùng	FT103, FT101, FT110, FT105, FT108, FT102
2. Lần trộn đưa FT103 lên trước
Ở lần trộn cuối cùng, hai danh sách là:
Bên trái:  FT101(250), FT108(290), FT102(310)
Bên phải:  FT103(250), FT110(275), FT105(290)


Mã hiện tại sử dụng:
if key(left[i]) < key(right[j]):


Khi so sánh FT101 và FT103:
250 < 250  → False


Do điều kiện sai, chương trình lấy FT103 ở bên phải trước FT101 ở bên trái.

Điều này khiến thứ tự hai chuyến cùng giá bị đảo ngược.

Kết quả mã hiện tại:
['FT103', 'FT101', 'FT110', 'FT105', 'FT108', 'FT102']


3. Tính ổn định và dấu so sánh
Merge Sort ổn định nghĩa là các phần tử có cùng khóa sắp xếp vẫn giữ nguyên thứ tự ban đầu.

Trong bài này:
- FT101 khởi hành lúc 05:30, giá 250.
- FT103 khởi hành lúc 09:15, giá 250.
FT101 khởi hành sớm hơn nên phải đứng trước FT103.

Cách sửa:
if key(left[i]) <= key(right[j]):


Khi hai chuyến có cùng giá, chương trình ưu tiên lấy phần tử bên trái trước.

Kết quả đúng:
['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']


4. Vì sao lỗi không lộ khi giá khác nhau
Khi hai chuyến có giá khác nhau, dấu < vẫn so sánh đúng giá trị và đưa chuyến rẻ hơn lên trước.

Ví dụ:
250 < 275 → True


Chương trình lấy chuyến có giá 250 trước chuyến có giá 275.

Lỗi chỉ xuất hiện khi hai chuyến có cùng giá vì:
250 < 250 → False


Do đó, cần kiểm tra dữ liệu có các phần tử trùng khóa để phát hiện lỗi mất tính ổn định.
5. Lát cắt với k âm và cách sửa
Mã hiện tại:
ranked = merge_sort_by(trips, lambda t: t[1])
return [t[2] for t in ranked[:k]]


Trong Python, lát cắt với số âm có ý nghĩa lấy phần tử từ đầu danh sách và bỏ đi một số phần tử cuối.

Ví dụ:
ranked[: -1]


Nó lấy tất cả phần tử trừ phần tử cuối cùng, không trả về danh sách rỗng.

Vì yêu cầu của đề bài là k <= 0 phải trả về [], cần sửa:
def cheapest(trips, k):
    if k <= 0:
        return []

    ranked = merge_sort_by(trips, lambda t: t[1])
    return [t[2] for t in ranked[:k]]


6. Dùng sorted thay thế
Có thể sử dụng sorted() để sắp xếp theo giá:
def cheapest(trips, k):
    if k <= 0:
        return []

    ranked = sorted(trips, key=lambda t: t[1])
    return [t[2] for t in ranked[:k]]


Tuy nhiên, bài tập yêu cầu tự cài đặt Merge Sort và không sử dụng sorted() hoặc sort().

Vì vậy, không nên dùng cách này trong bài nộp.
7. Độ phức tạp và ý tưởng khi k nhỏ
Thao tác	Độ phức tạp
Chia danh sách	O(log n) mức
Trộn các danh sách	O(n) mỗi mức
Merge Sort	O(n log n)
Lấy k mã chuyến	O(k)
Bộ nhớ phụ	O(n)
Tổng độ phức tạp thời gian của cheapest() là O(n log n).

Nếu k rất nhỏ so với n, có thể cân nhắc dùng Min/Max Heap phù hợp để chọn k chuyến rẻ nhất, thay vì sắp xếp toàn bộ danh sách.

Tuy nhiên, trong bài này cần giữ Merge Sort theo yêu cầu đề bài.
8. Bộ dữ liệu thử
Dữ liệu	Kết quả mong đợi	Kết quả sau khi sửa
Dữ liệu mẫu, k = 3	FT101, FT103, FT110	FT101, FT103, FT110
Dữ liệu mẫu, k = 2	FT101, FT103	FT101, FT103
Dữ liệu mẫu, k = -1	Danh sách rỗng	Danh sách rỗng
Dữ liệu mẫu, k = 0	Danh sách rỗng	Danh sách rỗng
Dữ liệu mẫu, k = 10	Cả 6 chuyến đã sắp xếp	Cả 6 chuyến đã sắp xếp
Danh sách rỗng, k = 3	Danh sách rỗng	Danh sách rỗng
Ba chuyến cùng giá, theo thứ tự FT201, FT202, FT203	FT201, FT202, FT203	FT201, FT202, FT203