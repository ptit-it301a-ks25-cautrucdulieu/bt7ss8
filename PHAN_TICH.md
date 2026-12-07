# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head

Đặt `target = mine`, `source = shared`. Hai node cùng mã `ZM003` vẫn là
hai đối tượng khác nhau: `A3` do `mine` tạo, `B3` do `shared` tạo.

Trước lệnh nối:

```text
mine.head -> [A1: ZM001] -> [A2: ZM002] -> [A3: ZM003] -> None
                                         ^
                                         mine.tail

shared.head -> [B3: ZM003] -> [B4: ZM004] -> [B5: ZM005] -> None
                                           ^
                                           shared.tail
```

Sau `target.tail.next = source.head`:

```text
mine.head -> [A1: ZM001] -> [A2: ZM002] -> [A3: ZM003]
                                         ^       |
                                         mine.tail
                                                 |
                                                 v
shared.head ----------------------------> [B3: ZM003] -> [B4: ZM004] -> [B5: ZM005] -> None
                                                                        ^
                                                                        shared.tail
```

Các node `B3`, `B4`, `B5` được tạo cho `shared` nhưng giờ có thể đi tới từ
**cả hai** `head`. Lệnh nối không sao chép node; hai danh sách dùng chung
phần đuôi này. `mine.tail` vẫn là `A3`, dù `A3.next` không còn là `None`.
Sau `target.size += source.size`, `mine.size` bằng 6, trong khi nghiệp vụ
chỉ muốn 5 bài vì mã `ZM003` không được thêm lần nữa.

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

`shared.add_last("ZM006")` tạo node `B6`, gán `B5.next = B6` rồi cập nhật
`shared.tail = B6`. Do `mine` cũng đi qua `B5`, khi duyệt `mine` sẽ gặp thêm
`B6`. Đây là hậu quả của dùng chung node, không phải thao tác sao chép.

```text
mine.head -> A1 -> A2 -> A3 --+
                             v
shared.head ---------------> B3 -> B4 -> B5 -> B6 -> None
```

Lúc này `mine.size` vẫn là 6 dù duyệt thấy 7 node; `mine.tail` vẫn chỉ `A3`.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

`mine.tail` vẫn trỏ đến node `A3` chứa `ZM003` của danh sách đích ban đầu,
không phải `B5` chứa `ZM005`. Nếu gọi ngay `mine.add_last("ZM007")`, hàm
có sẵn tạo `A7`, gán `A3.next = A7` và cập nhật `mine.tail = A7`.

```text
mine.head -> [ZM001] -> [ZM002] -> [A3: ZM003] -> [A7: ZM007] -> None
                                                  ^
                                                  mine.tail

shared.head -> [B3: ZM003] -> [B4: ZM004] -> [B5: ZM005] -> None
                                           ^
                                           shared.tail
```

Liên kết từ `A3` sang `B3` bị ghi đè. `B3`, `B4`, `B5` không còn xuất hiện
khi duyệt danh sách của tôi, nhưng vẫn nguyên trong danh sách của bạn và
không bị xóa khỏi bộ nhớ vì `shared.head` vẫn giữ đường đi đến chúng.
`mine.size` tăng từ 6 lên 7 dù danh sách chỉ còn 4 node, nên vẫn sai.

Nếu thao tác này diễn ra **sau khi** bạn đã thêm `ZM006`, kết luận tương tự:
`mine` còn `ZM001, ZM002, ZM003, ZM007`; `shared` vẫn giữ cả `ZM006` ở cuối.

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Duyệt từng node của `source`, lấy **giá trị mã bài**, rồi gọi
`target.add_last(current.value)` nếu mã chưa có. `add_last` tạo một `Node`
mới cho `target`, nối vào cuối và tự cập nhật `head`, `tail`, `size`, kể cả
khi `target` rỗng. Không gán bất kỳ `next` nào của `target` vào node nguồn.

Sau khi sửa, với dữ liệu mẫu:

```text
mine.head -> [A1: ZM001] -> [A2: ZM002] -> [A3: ZM003]
                                                     |
                                                     v
                                      [A4: ZM004] -> [A5: ZM005] -> None
                                                     ^
                                                     mine.tail

shared.head -> [B3: ZM003] -> [B4: ZM004] -> [B5: ZM005] -> None
```

`A4` khác `B4`, `A5` khác `B5`, dù các cặp có cùng mã bài. Mã là chuỗi bất
biến nên dùng lại giá trị chuỗi là đủ; không cần sao chép sâu chuỗi. Phải
tạo node mới vì `next` là liên kết có thể thay đổi.

Các thao tác thêm/bớt node ở một danh sách không ảnh hưởng danh sách còn
lại. Hàm không thay đổi `head`, `tail`, `size`, giá trị hay liên kết nguồn.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng `target.find(current.value) is None`. Hàm `find` có sẵn trả **vị trí**
nếu có bài, hoặc `None` nếu không có. Không dùng `if not target.find(...)`
vì vị trí 0 của bài ở đầu cũng bị coi là sai, dẫn đến thêm trùng.

Biến `added` khởi tạo bằng 0, chỉ tăng sau khi thực sự gọi thành công
`target.add_last(...)`. Bài trùng bị bỏ qua nên không tăng đếm. Mỗi lần
kiểm tra trên `target` hiện tại, bao gồm các bài vừa thêm, nhờ đó mã lặp
nhiều lần trong chính `source` cũng chỉ được thêm một lần.

```text
added = 0
current = source.head
Trong khi current khác None:
    Nếu target.find(current.value) là None:
        target.add_last(current.value)
        added += 1
    current = current.next
Trả về added
```

Thứ tự các bài mới giữ đúng thứ tự xuất hiện đầu tiên ở nguồn. Các bài
đích đã có không bị sửa, kể cả khi đích vốn chứa mã lặp từ trước. Hàm chỉ
ngăn **thêm** trùng, không có nhiệm vụ dọn trùng dữ liệu đích cũ.

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

Khi `target` rỗng, `target.tail` là `None`. Lệnh `target.tail.next = ...`
truy cập thuộc tính `next` của `None`, gây `AttributeError`.

Cách mới không cần tách trường hợp đích rỗng trong `append_all`: `find`
trên danh sách rỗng trả `None`, còn `add_last` đã xử lý thêm node đầu tiên
bằng cách gán cả `head` lẫn `tail`. Những lần thêm sau dùng nhánh nối đuôi.

- Nguồn rỗng: vòng lặp không chạy, trả 0; đích không đổi.
- Cả hai rỗng: trả 0; `head = tail = None`, `size = 0`.
- Mọi bài nguồn đã có: trả 0; đích không đổi.
- `target is source`: mọi mã đều được tìm thấy, không thêm node nên không
  tạo vòng lặp vô hạn; trả 0. Yêu cầu hai danh sách độc lập được hiểu là
  với hai đối tượng danh sách khác nhau.

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Gọi `n` là số bài đích **ban đầu**, `m` là số bài nguồn, `k <= m` là số bài
thực sự thêm. Coi so sánh mã bài có độ dài cố định là `O(1)`.

- Duyệt nguồn đúng `m` node: `O(m)`.
- Mỗi lần `find` có thể phải duyệt đích đang tăng từ `n` lên tối đa `n + k`
  node. Đây là phần tốn nhất.
- Mỗi lần `add_last` chỉ tạo node và sửa vài liên kết: `O(1)`.

Khi tất cả bài đều mới, số node phải xét trong các lần tìm là:

```text
n + (n + 1) + ... + (n + m - 1) = mn + m(m - 1)/2
```

Vì vậy trường hợp xấu nhất là `O(mn + m² + m)`, thường viết
**`O(m(n + m))`** với `m > 0`. Không chỉ là `O(nm)`, vì khi đích ban đầu
rỗng, các lần tìm vẫn phải duyệt những node vừa thêm và tổng có thể là
`O(m²)`. Khi `m = 0`, hàm kết thúc trong `O(1)`.

Bộ nhớ phụ cho biến duyệt và đếm là `O(1)`; các node kết quả mới tốn
`O(k)`. Không dùng list Python hay set để lưu các bài trong `append_all`;
list trong `to_text` và dữ liệu chạy thử là mã khởi đầu, giữ nguyên theo đề.

Cách nối thẳng chỉ tốn `O(1)` nhưng không thực hiện kiểm tra trùng và sao
chép node, nên không đáp ứng cùng hợp đồng nghiệp vụ để thay thế cách này.

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Ví dụ ghép hai hàng đợi công việc bằng cách **chuyển quyền sở hữu** toàn bộ
node của hàng đợi nguồn sang đích. Có thể nối trong `O(1)` nếu:

1. Nguồn và đích là hai danh sách khác nhau, không dùng chung node, không
   có chu trình; không còn nơi khác giữ node để tiếp tục sửa như danh sách cũ.
2. Cho phép giá trị trùng, hoặc đã có bảo đảm hai tập mã không trùng. Nếu
   vẫn phải dò trùng thì toàn bộ thao tác không còn bảo đảm `O(1)`.
3. Xử lý nguồn rỗng và đích rỗng; nếu đích rỗng thì nhận cả `source.head`.
4. Đặt `target.tail = source.tail` khi nguồn không rỗng, tăng `target.size`
   đúng số node chuyển, giữ `target.tail.next is None`.
5. Sau khi chuyển, đặt `source.head = source.tail = None`, `source.size = 0`
   để nguồn trở thành rỗng, không tiếp tục quản lý chung các node.

Tình huống này cho phép tiêu thụ danh sách nguồn, khác với bài hiện tại
yêu cầu nguồn giữ nguyên và hai danh sách tiếp tục hoạt động độc lập.
