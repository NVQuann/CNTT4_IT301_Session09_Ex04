# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử | Thứ tự 1 hoặc 2 (chuỗi) | Chuỗi các mục nối bằng " -> " kết thúc "None", rồi "<n> mục" | Thứ tự sai: "Lựa chọn không hợp lệ."; rỗng in "None" và "0 mục" |
| 2. Xem một phim | Tên phim (chuỗi) | "Đã ghi <tên> vào lịch sử."; vượt 6 mục thêm "Đã bỏ mục cũ nhất: <tên>." | Tên trống hoặc dài hơn 40 ký tự: "Lỗi: Tên phim phải có từ 1 đến 40 ký tự" |
| 3. Xóa mục vừa xem | Không | "Đã xóa <tên> khỏi lịch sử." | Rỗng: "Lỗi: Lịch sử xem đang trống" |
| 4. Nhập mục cũ | Tên phim (chuỗi) | "Đã nhập <tên> vào đầu lịch sử." | Đủ 6 mục: "Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ"; tên sai như chức năng 2 |
| 5. Thoát | Không | "Hẹn gặp lại trên Galaxy Play!" | Menu chính sai: "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." |

## 2. Luồng chương trình

1. Tạo lịch sử mẫu bằng make_history
2. Lặp: in menu, đọc lựa chọn
3. Chọn 1: đọc thứ tự, in to_text_backward hoặc to_text, in size
4. Chọn 2: check_title, add_last, nếu size lớn hơn 6 thì remove_first
5. Chọn 3: nếu size bằng 0 báo lỗi, ngược lại remove_last
6. Chọn 4: check_title, nếu size đủ 6 báo lỗi, ngược lại add_first
7. Chọn 5: in lời chào và thoát vòng lặp
8. ValueError được bắt trong vòng lặp và in "Lỗi: <thông báo>", chương trình không dừng

## 3. Sơ đồ prev, next

remove_first, 3 node:

    Trước: None <- A <-> B <-> C -> None   (head = A, tail = C, size = 3)
    Sau:   None <- B <-> C -> None         (head = B, tail = C, size = 2)

remove_last, 3 node:

    Trước: None <- A <-> B <-> C -> None   (head = A, tail = C, size = 3)
    Sau:   None <- A <-> B -> None         (head = A, tail = B, size = 2)

remove_first hoặc remove_last, 1 node:

    Trước: None <- A -> None   (head = A, tail = A, size = 1)
    Sau:   head = None, tail = None, size = 0

## 4. Danh sách đơn và danh sách đôi

| Thao tác | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú |
|---|---|---|---|
| add_first | O(1) | O(1) | Cả hai đều có head |
| add_last | O(1) nếu có tail | O(1) | Đơn không có tail thì O(n) |
| remove_first | O(1) | O(1) | Chỉ cần dời head |
| remove_last | O(n) | O(1) | Đơn phải duyệt tìm node trước tail, đôi dùng tail.prev |
| In mới nhất trước | O(n) và cần đảo hoặc dùng thêm bộ nhớ | O(n) duyệt ngược từ tail | Đôi không cần đảo danh sách |

Bộ nhớ thêm mỗi node: danh sách đơn 1 con trỏ (next), danh sách đôi 2 con trỏ (prev, next)
