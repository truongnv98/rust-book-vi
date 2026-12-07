## Biến và mutability {#variables-and-mutability}

Như đã nói ở phần [“Lưu giá trị vào biến”][storing-values-with-variables]<!--
ignore -->, biến trong Rust mặc định là immutable. Đây là một trong nhiều cách
Rust khéo léo đẩy bạn viết code theo hướng tận dụng được sự an toàn và khả
năng chạy song song dễ dàng mà Rust mang lại. Dù vậy, bạn vẫn có thể cho biến
thành mutable. Phần này xem Rust khuyến khích dùng immutable như thế nào, vì
sao, và khi nào bạn nên làm khác đi.

Biến immutable nghĩa là một khi đã gắn giá trị vào tên biến thì không đổi giá
trị đó được nữa. Để thấy rõ, tạo dự án mới tên variables trong thư mục
projects bằng lệnh `cargo new variables`.

Vào thư mục variables vừa tạo, mở src/main.rs và thay toàn bộ code bằng đoạn
dưới đây. Đoạn này chưa compile được đâu:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

Lưu lại rồi chạy `cargo run`. Bạn sẽ nhận được lỗi về immutable như sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

Ví dụ này cho thấy compiler giúp bạn tìm lỗi trong chương trình ra sao. Lỗi
compile có thể làm bạn bực, nhưng thật ra chúng chỉ báo rằng chương trình chưa
làm đúng điều bạn muốn, theo cách an toàn. Gặp lỗi compile hoàn toàn không có
nghĩa là bạn code dở! Dân Rust lâu năm vẫn gặp lỗi compile như thường.

Bạn nhận lỗi `` cannot assign twice to immutable variable `x` `` vì đã cố gán
giá trị thứ hai cho biến immutable `x`.

Được báo lỗi ngay lúc compile (compile time) khi cố sửa một giá trị đã khai báo là
immutable là điều quan trọng, vì đây chính là kiểu tình huống sinh ra bug. Nếu
một phần code giả định giá trị không bao giờ đổi, còn phần khác lại đổi nó, thì
phần đầu có thể chạy sai so với thiết kế. Loại bug này rất khó lần ra nguyên
nhân về sau, nhất là khi phần code thứ hai chỉ thỉnh thoảng mới đổi giá trị,
lúc có lúc không. Compiler Rust đảm bảo: bạn đã nói giá trị không đổi thì nó
thật sự không đổi, bạn không phải tự theo dõi. Nhờ vậy code dễ suy luận hơn.

Nhưng mutable cũng rất có ích và giúp viết code tiện hơn. Biến mặc định là
immutable, nhưng bạn có thể cho nó mutable bằng cách thêm `mut` trước tên biến,
như đã làm ở [Chương 2][storing-values-with-variables]<!-- ignore -->. Thêm
`mut` còn là cách báo cho người đọc code sau này biết: chỗ khác trong code sẽ
đổi giá trị của biến này.

Ví dụ, sửa src/main.rs thành:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

Chạy lại chương trình, kết quả:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

Có `mut` thì được phép đổi giá trị của `x` từ `5` sang `6`. Rốt cuộc, dùng
mutable hay không là do bạn quyết, tuỳ xem cách nào rõ ràng nhất trong tình
huống cụ thể.

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### Khai báo hằng {#declaring-constants}

Giống biến immutable, hằng (constant) là giá trị gắn với một tên và không được
thay đổi. Nhưng hằng và biến có vài điểm khác nhau.

Thứ nhất, không được dùng `mut` với hằng. Hằng không chỉ immutable mặc định mà
là immutable vĩnh viễn. Hằng khai báo bằng từ khoá `const` thay vì `let`, và
bắt buộc phải khai báo kiểu (type annotation) cho giá trị. Kiểu và khai báo
kiểu sẽ nói ở phần sau, [“Kiểu dữ liệu”][data-types]<!-- ignore -->, nên giờ
bạn chưa cần để ý chi tiết. Chỉ cần nhớ: hằng luôn phải khai báo kiểu.

Hằng khai báo ở scope nào cũng được, kể cả scope toàn cục, nên rất hợp cho
những giá trị mà nhiều chỗ trong code cần biết.

Điểm khác cuối cùng: hằng chỉ được gán bằng một biểu thức hằng (constant
expression), tức là giá trị tính ra được ngay lúc compile, không được gán bằng
giá trị chỉ tính được lúc chạy (runtime).

Ví dụ khai báo một hằng:

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

Hằng này tên `THREE_HOURS_IN_SECONDS`, giá trị là 60 (số giây trong một
phút) nhân 60 (số phút trong một giờ) nhân 3 (số giờ mình muốn đếm trong chương
trình). Quy ước đặt tên hằng trong Rust là viết hoa toàn bộ, các từ nối
bằng dấu gạch dưới. Compiler tính được một số phép toán ngay lúc compile,
nên mình có thể viết giá trị theo cách dễ hiểu, dễ kiểm tra, thay vì ghi thẳng
10800. Xem [phần constant evaluation trong Rust Reference][const-eval] để biết
được dùng những phép toán nào khi khai báo hằng.

Hằng tồn tại suốt thời gian chương trình chạy, trong scope nơi nó được khai
báo. Vì vậy hằng hợp với những giá trị trong nghiệp vụ mà nhiều phần của
chương trình cần biết, ví dụ số điểm tối đa một người chơi được nhận trong
game, hay tốc độ ánh sáng.

Đặt tên hằng cho các giá trị hardcode dùng khắp chương trình giúp người bảo
trì code sau này hiểu giá trị đó có ý nghĩa gì. Nó cũng giúp bạn chỉ cần sửa
một chỗ nếu sau này giá trị đó phải đổi.

### Shadowing {#shadowing}

Ở trò chơi đoán số trong [Chương 2][comparing-the-guess-to-the-secret-number]<!--
ignore -->, bạn đã thấy có thể khai báo biến mới trùng tên với biến trước đó.
Dân Rust gọi là biến thứ nhất bị biến thứ hai shadow: khi bạn dùng tên biến đó,
compiler sẽ thấy biến thứ hai. Biến thứ hai che khuất biến thứ nhất, mọi chỗ
dùng tên biến đều trỏ về nó, cho tới khi chính nó bị shadow tiếp hoặc hết
scope. Để shadow một biến, dùng lại đúng tên biến đó với `let` như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

Đầu tiên chương trình gắn `x` với giá trị `5`. Sau đó `let x =` tạo biến `x`
mới, lấy giá trị cũ cộng `1`, nên `x` bằng `6`. Tiếp theo, trong một scope bên
trong tạo bởi cặp ngoặc nhọn, câu lệnh (statement) `let` thứ ba lại shadow `x`, tạo biến
mới bằng giá trị trước nhân `2`, nên `x` bằng `12`. Hết scope đó thì shadowing
bên trong cũng hết, `x` quay lại bằng `6`. Chạy chương trình sẽ in ra:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

Shadowing khác với đánh dấu biến là `mut`. Nếu lỡ gán lại giá trị cho biến mà
không có `let`, bạn sẽ bị lỗi compile. Dùng `let`, bạn có thể biến đổi giá trị
vài lần, nhưng sau khi biến đổi xong thì biến vẫn immutable.

Điểm khác nữa giữa `mut` và shadowing: dùng lại `let` thực chất là tạo biến mới,
nên bạn có thể đổi kiểu của giá trị mà vẫn giữ tên cũ. Ví dụ chương trình hỏi
người dùng muốn bao nhiêu khoảng trắng giữa các đoạn chữ bằng cách gõ ký tự
khoảng trắng, rồi mình muốn lưu thành số:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

Biến `spaces` đầu tiên có kiểu chuỗi, biến `spaces` thứ hai có kiểu số. Nhờ
shadowing, bạn không phải nghĩ ra tên khác kiểu `spaces_str` và `spaces_num`,
cứ dùng lại tên `spaces` cho gọn. Còn nếu dùng `mut` như dưới đây thì sẽ bị lỗi
compile:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

Lỗi báo rằng không được đổi kiểu của biến:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

Giờ bạn đã biết biến hoạt động thế nào, mình xem tiếp các kiểu dữ liệu mà biến
có thể có.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: ../reference/const_eval.html
