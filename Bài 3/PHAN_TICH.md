# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output


| Chức năng | Dữ liệu nhập (kiểu)            | Kết quả in ra khi hợp lệ                                                 | Thông báo trong các bẫy                                                                                                                                                                                                                                                                                            |
| ----------- | ---------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1           | Tiêu chí dạng chuỗi: 1, 2, 3   | In danh sách suất chiếu đã sắp xếp theo tiêu chí đã chọn         | Tiêu chí khác 1, 2, 3 (kể cả chuỗi rỗng) báo Lỗi: Tiêu chí phải là 1, 2 hoặc 3. Lịch gốc không bị thay đổi.                                                                                                                                                                                        |
| 2           | Mã suất và số vé dạng chuỗi | Cập nhật ghế trống, in Đã đặt vé suất <mã>, còn<n> ghế          | Mã không tồn tại báo Lỗi: Không có suất <mã>. Mã không phân biệt hoa thường và được bỏ khoảng trắng hai đầu. Suất 0 ghế báo Lỗi: Suất <mã> đã hết vé. Số vé không phải số nguyên, nhỏ hơn 1 hoặc lớn hơn ghế trống báo Lỗi: Số vé phải từ 1 đến <ghế trống>. |
| 3           | Không cần input                  | Chỉ in suất có ghế trống lớn hơn 0, theo giờ tăng rồi phòng tăng | Suất vừa đặt hết vé bị loại khỏi danh sách. Suất ban đầu 0 ghế cũng không xuất hiện.                                                                                                                                                                                                                 |
| 4           | Lựa chọn 4                       | In Tạm biệt! và kết thúc                                                | Lựa chọn menu chính không thuộc 1 –\ 4\  báo Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. rồi quay lại menu.                                                                                                                                                                              |

## 2. Luồng chương trình
1. Tạo lịch ban đầu bằng make_shows().
2. Lặp: in menu chính và đọc lựa chọn.
3. Nếu chọn 1: in menu tiêu chí, đọc tiêu chí, gọi sort_shows() và in danh sách. Nếu tiêu chí sai, bắt ValueError, in Lỗi: ... và tiếp tục vòng lặp.
4. Nếu chọn 2: đọc mã suất và số vé, gọi book(). Hàm tìm suất, kiểm tra hết vé, kiểm tra số vé hợp lệ rồi mới trừ ghế. Nếu lỗi, in Lỗi: ...; lịch không bị trừ ghế khi dữ liệu đặt vé không hợp lệ.
5. Nếu chọn 3: gọi still_open() và in danh sách còn vé.
6. Nếu chọn 4: in Tạm biệt! và kết thúc. Lựa chọn khác in thông báo menu không hợp lệ rồi lặp lại.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2
Mỗi suất có cấu trúc [mã, phim, giờ, phòng, ghế trống], tương ứng các chỉ số 0 đến 4.
- Tiêu chí 1: (giờ, phòng) — giờ tăng dần; nếu giờ bằng nhau thì phòng tăng dần.
- Tiêu chí 2: (-ghế_trống, giờ, phòng) — số ghế giảm dần nhờ đổi dấu; nếu số ghế bằng nhau thì giờ tăng dần, rồi phòng tăng dần.
- Tiêu chí 3: (tên_phim, giờ) — tên phim tăng theo thứ tự từ điển A-Z; nếu phim bằng nhau thì giờ tăng dần.
Python so sánh tuple lần lượt từ trái sang phải. Nó xét phần tử đầu tiên; nếu hai phần tử bằng nhau thì xét phần tử tiếp theo, tiếp tục như vậy cho đến khi tìm được phần tử khác nhau. Nếu mọi phần tử tương ứng đều bằng nhau thì hai khóa bằng nhau.

Chạy tay tiêu chí 2
Mã	Ghế trống	Giờ	Phòng	Khóa (-ghế, giờ, phòng)
S01	42	19:30	3	"(-42, ""19:30"", 3)"
S02	120	09:15	1	"(-120, ""09:15"", 1)"
S03	42	09:15	2	"(-42, ""09:15"", 2)"
S04	0	21:50	1	"(0, ""21:50"", 1)"
S05	80	14:00	2	"(-80, ""14:00"", 2)"
S06	42	19:30	1	"(-42, ""19:30"", 1)"

## 4. Vì sao reverse=True sai
reverse=True đảo chiều so sánh của toàn bộ khóa tuple, không chỉ số ghế. Với khóa (ghế_trống, giờ, phòng), nhóm cùng 42 ghế sẽ được xếp giờ giảm dần; ở cùng giờ, phòng cũng giảm dần.
Vì vậy nhóm 42 ghế sẽ sai thành S01, S06, S03: hai suất 19:30 xuất hiện trước suất 09:15, và tại 19:30 phòng 3 xuất hiện trước phòng 1. Thứ tự đúng là S03, S06, S01. Cách đúng là dùng khóa (-ghế_trống, giờ, phòng) và không truyền reverse=True.

## 5. Big-O, sorted và list.sort()
Với n suất, sort_shows() tạo khóa tuple có số thành phần cố định và gọi sorted() đúng một lần. Độ phức tạp thời gian sắp xếp trung bình và xấu nhất là O(n log n); phần tạo list kết quả và lưu trữ kết quả cần O(n) bộ nhớ phụ. Việc tính khóa cho mỗi suất là O(1), tổng O(n).
sorted(iterable, key=...) trả về một list mới, nên dữ liệu shows ban đầu không đổi. Ngược lại, list.sort() sắp xếp trực tiếp list hiện có (in-place) và trả về None; vì vậy gọi shows.sort() sẽ làm thay đổi thứ tự lịch gốc. Bài này cần giữ lịch gốc nên dùng sorted().