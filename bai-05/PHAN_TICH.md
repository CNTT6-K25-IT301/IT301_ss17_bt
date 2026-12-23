Phân tích lỗi: thứ tự gọi khách lên xe
1. Chạy tay mã hiện tại
Dữ liệu ban đầu:
- app: V512 (07:05), V430 (07:20), V601 (08:00).
- counter: V108 (07:05), V220 (07:40), V305 (09:10).
Vòng	app còn lại	counter còn lại	Cặp so sánh	result
1	V512, V430, V601	V220, V305	V512 và V108	V108
2	V430, V601	V220, V305	V512 và V220	V108, V512
3	V601	V220, V305	V430 và V220	V108, V512, V430
4	V601	V305	V601 và V220	V108, V512, V430, V220
5	Rỗng	V305	V601 và V305	V108, V512, V430, V220, V601
Sau vòng lặp, counter còn V305 nhưng hai vòng for đều duyệt app, nên V305 bị bỏ sót.
2. Lỗi cùng giờ đặt
Điều kiện hiện tại:
if app[0] <= counter[0]:


Điều kiện so sánh cả tuple gồm giờ đặt và mã vé. Khi hai vé cùng giờ, chương trình so sánh tiếp mã vé, dẫn đến V108 được chọn trước V512.

Theo yêu cầu, vé bán qua ứng dụng phải được ưu tiên khi cùng giờ.
3. Lỗi bỏ sót khách
Hai vòng for cuối đều duyệt app:
for time, code in app:
    result.append(code)

for time, code in app:
    result.append(code)


Vòng for thứ hai phải duyệt counter. Nếu không, khách còn lại trong counter sẽ bị bỏ sót.
4. Lỗi sửa list vào và cách dùng chỉ số
- pop(0) xóa phần tử đầu tiên, làm thay đổi trực tiếp list ban đầu.
- pop(0) còn khiến các phần tử phía sau phải dịch chuyển vị trí.
- Nên sử dụng hai biến chỉ số i, j để duyệt hai list.
- Tăng chỉ số sau mỗi lần lấy phần tử, không làm thay đổi dữ liệu đầu vào.
5. Lỗi ứng với bước nào
Bước	Lỗi	Cách sửa
So sánh giờ	So sánh cả tuple	Chỉ so sánh giờ đặt
Xử lý cùng giờ	Mã vé có thể làm thay đổi thứ tự ưu tiên	Dùng <= để ưu tiên app
Lấy phần tử	Dùng pop(0)	Dùng chỉ số i, j
Xử lý phần dư	Cả hai vòng đều duyệt app	Một vòng duyệt app, một vòng duyệt counter
6. Số phép so sánh và độ phức tạp
Với dữ liệu mẫu, vòng lặp chính thực hiện 5 phép so sánh giờ đặt.

Gọi:
- m là số vé trong app.
- n là số vé trong counter.
Độ phức tạp thời gian: O(m + n).

Độ phức tạp bộ nhớ phụ: O(m + n) do tạo list result.
7. Nếu đổi quy định cùng giờ
Nếu vé bán tại quầy được ưu tiên khi cùng giờ, thay:
if app[i][0] <= counter[j][0]:


Bằng:
if app[i][0] < counter[j][0]:


Khi hai vé cùng giờ, chương trình sẽ chọn vé tại quầy trước.
8. Bộ dữ liệu thử
Dữ liệu	Kết quả mong đợi	Kết quả sau khi sửa
app rỗng, counter có V101, V102	V101, V102	V101, V102
Hai nguồn có vé cùng giờ: app V512, counter V108	V512, V108	V512, V108
app hết trước, counter còn vé	V101, V201, V202, V203	V101, V201, V202, V203
counter hết trước, app còn vé	V101, V102, V201, V103	V101, V102, V201, V103