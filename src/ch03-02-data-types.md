## Kiểu dữ liệu {#data-types}

Mọi giá trị trong Rust đều có một kiểu dữ liệu. Kiểu cho Rust biết đây là dữ
liệu loại gì để biết cách xử lý. Mình sẽ xem hai nhóm kiểu: kiểu vô hướng
(scalar type) và kiểu phức hợp (compound type).

Nhớ rằng Rust là ngôn ngữ kiểu tĩnh (statically typed): lúc compile (compile
time) phải biết kiểu của mọi biến. Thường thì compiler tự đoán được bạn muốn
kiểu gì dựa vào giá trị và cách bạn dùng nó. Khi có nhiều kiểu cùng hợp lệ, ví
dụ lúc chuyển `String` sang số bằng `parse` ở phần [“So sánh số đoán với số bí
mật”][comparing-the-guess-to-the-secret-number]<!-- ignore --> trong Chương 2,
bạn phải khai báo kiểu (type annotation), tức là ghi rõ kiểu cho biến, như sau:

```rust
let guess: u32 = "42".parse().expect("Not a number!");
```

Nếu bỏ phần khai báo kiểu `: u32` ở trên, Rust sẽ báo lỗi dưới đây, nghĩa là
compiler cần bạn cho thêm thông tin để biết bạn muốn dùng kiểu nào:

```console
{{#include ../listings/ch03-common-programming-concepts/output-only-01-no-type-annotations/output.txt}}
```

Với các kiểu dữ liệu khác, bạn sẽ thấy cách khai báo kiểu khác nhau.

### Kiểu vô hướng {#scalar-types}

Kiểu vô hướng biểu diễn một giá trị đơn lẻ. Rust có bốn kiểu vô hướng chính:
số nguyên, số thực dấu phẩy động, boolean và ký tự. Chắc bạn đã gặp chúng ở
các ngôn ngữ khác. Giờ xem chúng chạy thế nào trong Rust.

#### Kiểu số nguyên {#integer-types}

Số nguyên là số không có phần thập phân. Ở Chương 2 mình đã dùng một kiểu số
nguyên là `u32`. Kiểu này cho biết giá trị là số nguyên không dấu (kiểu có dấu
bắt đầu bằng `i` thay vì `u`) và chiếm 32 bit. Bảng 3-1 liệt kê các kiểu số
nguyên có sẵn trong Rust. Bạn dùng variant nào trong bảng cũng được để khai báo
kiểu cho một số nguyên.

<span class="caption">Bảng 3-1: Các kiểu số nguyên trong Rust</span>

| Độ dài  | Có dấu  | Không dấu |
| ------- | ------- | --------- |
| 8-bit   | `i8`    | `u8`      |
| 16-bit  | `i16`   | `u16`     |
| 32-bit  | `i32`   | `u32`     |
| 64-bit  | `i64`   | `u64`     |
| 128-bit | `i128`  | `u128`    |
| Tuỳ kiến trúc máy | `isize` | `usize` |

Mỗi variant có thể có dấu (signed) hoặc không dấu (unsigned), và có kích thước
cố định. Có dấu hay không dấu là chuyện số đó có thể âm hay không: số cần mang
dấu đi kèm (có dấu), hay chỉ bao giờ cũng dương nên không cần dấu (không dấu).
Giống viết số trên giấy: khi dấu quan trọng thì ghi dấu cộng hoặc trừ, còn khi
chắc chắn số dương thì không ghi dấu. Số có dấu được lưu theo dạng [bù
hai][twos-complement]<!-- ignore -->.

Mỗi variant có dấu lưu được số từ −(2<sup>n − 1</sup>) tới 2<sup>n −
1</sup> − 1, tính cả hai đầu, với n là số bit của variant đó. Vậy `i8` lưu được
từ −(2<sup>7</sup>) tới 2<sup>7</sup> − 1, tức là −128 tới 127. Variant không
dấu lưu được từ 0 tới 2<sup>n</sup> − 1, nên `u8` lưu được từ 0 tới
2<sup>8</sup> − 1, tức là 0 tới 255.

Riêng `isize` và `usize` phụ thuộc vào kiến trúc máy đang chạy chương trình:
64 bit nếu máy 64-bit, 32 bit nếu máy 32-bit.

Bạn có thể viết số nguyên theo các dạng trong Bảng 3-2. Một số có thể thuộc
nhiều kiểu thì được thêm hậu tố kiểu, ví dụ `57u8`, để chỉ rõ kiểu. Số cũng có
thể dùng `_` để ngăn cách cho dễ đọc, ví dụ `1_000` có giá trị y như `1000`.

<span class="caption">Bảng 3-2: Cách viết số nguyên trong Rust</span>

| Dạng số           | Ví dụ         |
| ----------------- | ------------- |
| Thập phân         | `98_222`      |
| Hex               | `0xff`        |
| Bát phân          | `0o77`        |
| Nhị phân          | `0b1111_0000` |
| Byte (chỉ `u8`)   | `b'A'`        |

Vậy chọn kiểu số nguyên nào? Nếu chưa chắc, cứ dùng mặc định của Rust: số
nguyên mặc định là `i32`. Trường hợp chính cần `isize` hay `usize` là khi đánh
chỉ số cho một collection nào đó.

> ##### Tràn số nguyên {#integer-overflow}
>
> Giả sử bạn có một biến kiểu `u8`, chứa được giá trị từ 0 tới 255. Nếu bạn gán
> cho nó giá trị nằm ngoài khoảng này, ví dụ 256, sẽ bị tràn số nguyên
> (integer overflow), và Rust xử lý theo một trong hai cách. Khi compile ở chế
> độ debug, Rust thêm code kiểm tra tràn số, làm chương trình panic lúc chạy
> (runtime) nếu bị tràn. Rust dùng từ panic khi chương trình thoát vì lỗi.
> Panic sẽ được nói kỹ ở phần [“Lỗi không thể phục hồi với
> `panic!`”][unrecoverable-errors-with-panic]<!-- ignore --> trong Chương 9.
>
> Khi compile ở chế độ release với cờ `--release`, Rust hoàn toàn không thêm
> code kiểm tra tràn số gây panic. Thay vào đó, nếu bị tràn, Rust làm wrap theo
> bù hai (two’s complement wrapping). Nói gọn, giá trị vượt quá mức tối đa của
> kiểu sẽ “quay vòng” về mức tối thiểu. Với `u8`, 256 thành 0, 257 thành 1, cứ
> thế. Chương trình không panic, nhưng biến sẽ mang giá trị mà có lẽ bạn không
> mong đợi. Dựa vào chuyện quay vòng khi tràn số bị coi là lỗi.
>
> Muốn chủ động xử lý khả năng tràn số, bạn có thể dùng các nhóm method thư
> viện chuẩn cung cấp cho các kiểu số nguyên thuỷ:
>
> - Luôn quay vòng ở mọi chế độ compile với các method `wrapping_*`, ví dụ
>   `wrapping_add`.
> - Trả về `None` nếu bị tràn với các method `checked_*`.
> - Trả về giá trị kèm một boolean cho biết có bị tràn không với các method
>   `overflowing_*`.
> - Chặn ở mức tối thiểu hoặc tối đa của kiểu với các method `saturating_*`.

#### Kiểu số thực dấu phẩy động {#floating-point-types}

Rust còn có hai kiểu nguyên thuỷ cho số thực dấu phẩy động, tức là số có phần
thập phân. Hai kiểu đó là `f32` và `f64`, lần lượt chiếm 32 bit và 64 bit. Mặc
định là `f64`, vì trên CPU hiện đại nó chạy nhanh gần bằng `f32` mà lại chính
xác hơn. Mọi kiểu số thực đều có dấu.

Ví dụ dùng số thực:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-06-floating-point/src/main.rs}}
```

Số thực được biểu diễn theo chuẩn IEEE-754.

#### Các phép toán số học {#numeric-operations}

Rust có đủ các phép toán cơ bản bạn cần cho mọi kiểu số: cộng, trừ, nhân, chia
và chia lấy dư. Chia số nguyên thì cắt bỏ phần thập phân, làm tròn về phía 0.
Đoạn code sau dùng từng phép toán trong câu lệnh (statement) `let`:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-07-numeric-operations/src/main.rs}}
```

Mỗi biểu thức (expression) ở đây dùng một toán tử, tính ra một giá trị, rồi gắn
giá trị đó vào biến. [Phụ lục B][appendix_b]<!-- ignore --> có danh sách mọi
toán tử trong Rust.

#### Kiểu boolean {#the-boolean-type}

Như hầu hết ngôn ngữ khác, kiểu boolean trong Rust có hai giá trị: `true` và
`false`. Boolean chiếm một byte. Trong Rust, kiểu boolean viết là `bool`. Ví
dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-08-boolean/src/main.rs}}
```

Boolean chủ yếu dùng trong điều kiện, ví dụ biểu thức `if`. Cách `if` hoạt động
trong Rust sẽ nói ở phần [“Luồng điều khiển”][control-flow]<!-- ignore -->.

#### Kiểu ký tự {#the-character-type}

`char` là kiểu chữ cái nguyên thuỷ nhất của Rust. Vài ví dụ khai báo giá trị
`char`:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-09-char/src/main.rs}}
```

Để ý `char` viết trong dấu nháy đơn, còn chuỗi viết trong dấu nháy kép. Kiểu
`char` của Rust chiếm 4 byte và là một Unicode scalar value, nên biểu diễn được
nhiều hơn hẳn ASCII. Chữ có dấu (như tiếng Việt), chữ Trung, Nhật, Hàn, emoji,
ký tự khoảng trắng độ rộng 0 đều là giá trị `char` hợp lệ. Unicode scalar value
nằm trong khoảng `U+0000` tới `U+D7FF` và `U+E000` tới `U+10FFFF`, tính cả hai
đầu. Có điều, Unicode không thật sự có khái niệm “ký tự”, nên cái bạn hình dung
là một ký tự chưa chắc khớp với `char` trong Rust. Chuyện này sẽ nói kỹ ở phần
[“Lưu chuỗi UTF-8 bằng String”][strings]<!-- ignore --> trong Chương 8.

### Kiểu phức hợp {#compound-types}

Kiểu phức hợp gom nhiều giá trị vào một kiểu. Rust có hai kiểu phức hợp nguyên
thuỷ: tuple và mảng (array).

#### Kiểu tuple {#the-tuple-type}

Tuple là cách chung để gom nhiều giá trị, có thể khác kiểu nhau, vào một kiểu
phức hợp. Tuple có độ dài cố định: khai báo rồi thì không thêm bớt phần tử
được.

Tạo tuple bằng cách viết danh sách giá trị cách nhau bởi dấu phẩy, đặt trong
ngoặc tròn. Mỗi vị trí trong tuple có kiểu riêng, các giá trị không cần cùng
kiểu. Ví dụ dưới có khai báo kiểu, dù không bắt buộc:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-10-tuples/src/main.rs}}
```

Biến `tup` gắn với cả tuple, vì tuple được coi là một phần tử phức hợp duy
nhất. Muốn lấy từng giá trị ra, bạn có thể dùng pattern để tách tuple, như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-11-destructuring-tuples/src/main.rs}}
```

Chương trình này tạo một tuple và gắn vào biến `tup`. Sau đó dùng pattern với
`let` để tách `tup` thành ba biến riêng `x`, `y` và `z`. Cách này gọi là
destructuring, vì nó phá một tuple thành ba phần. Cuối cùng chương trình in ra
giá trị của `y` là `6.4`.

Bạn cũng có thể lấy thẳng một phần tử của tuple bằng dấu chấm (`.`) theo sau là
chỉ số của phần tử đó. Ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-12-tuple-indexing/src/main.rs}}
```

Chương trình này tạo tuple `x` rồi lấy từng phần tử theo chỉ số. Như hầu hết
ngôn ngữ, chỉ số đầu tiên của tuple là 0.

Tuple không có giá trị nào có tên riêng là unit. Cả giá trị lẫn kiểu của nó đều
viết là `()`, đại diện cho giá trị rỗng hoặc kiểu trả về rỗng. Biểu thức nào
không trả về giá trị gì khác thì ngầm trả về unit.

#### Kiểu mảng {#the-array-type}

Một cách khác để chứa nhiều giá trị là mảng. Khác tuple, mọi phần tử của mảng
phải cùng kiểu. Và khác mảng ở một số ngôn ngữ, mảng trong Rust có độ dài cố
định.

Viết các giá trị của mảng thành danh sách cách nhau bởi dấu phẩy, đặt trong
ngoặc vuông:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-13-arrays/src/main.rs}}
```

Mảng có ích khi bạn muốn dữ liệu nằm trên stack, giống các kiểu đã gặp từ đầu
tới giờ, thay vì trên heap (stack và heap sẽ nói kỹ ở [Chương
4][stack-and-heap]<!-- ignore -->), hoặc khi muốn chắc chắn số phần tử luôn cố
định. Tuy vậy mảng không linh hoạt bằng vector. Vector là kiểu collection tương
tự do thư viện chuẩn cung cấp, và khác mảng ở chỗ được phép thêm bớt phần tử,
vì nội dung nằm trên heap. Nếu phân vân giữa mảng và vector thì khả năng cao
bạn nên dùng vector. [Chương 8][vectors]<!-- ignore --> nói kỹ hơn về vector.

Còn khi biết chắc số phần tử không cần thay đổi thì mảng lại hợp hơn. Ví dụ
chương trình cần tên các tháng trong năm thì nên dùng mảng thay vì vector, vì
lúc nào cũng đúng 12 phần tử:

```rust
let months = ["January", "February", "March", "April", "May", "June", "July",
              "August", "September", "October", "November", "December"];
```

Kiểu của mảng viết trong ngoặc vuông: kiểu của mỗi phần tử, dấu chấm phẩy, rồi
số phần tử, như sau:

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

Ở đây `i32` là kiểu của mỗi phần tử. Số `5` sau dấu chấm phẩy cho biết mảng có
năm phần tử.

Bạn cũng có thể tạo mảng mà mọi phần tử cùng một giá trị, bằng cách ghi giá trị
ban đầu, dấu chấm phẩy, rồi độ dài mảng, tất cả trong ngoặc vuông:

```rust
let a = [3; 5];
```

Mảng `a` sẽ có `5` phần tử, ban đầu đều bằng `3`. Viết vậy tương đương
`let a = [3, 3, 3, 3, 3];` nhưng gọn hơn.

<!-- Old headings. Do not remove or links may break. -->
<a id="accessing-array-elements"></a>

#### Truy cập phần tử mảng {#array-element-access}

Mảng là một vùng nhớ liền, kích thước biết trước và cố định, có thể cấp phát
trên stack. Bạn lấy phần tử của mảng bằng chỉ số, như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-14-array-indexing/src/main.rs}}
```

Trong ví dụ này, biến `first` nhận giá trị `1` vì đó là giá trị ở chỉ số `[0]`
của mảng. Biến `second` nhận giá trị `2` ở chỉ số `[1]`.

#### Truy cập phần tử mảng không hợp lệ {#invalid-array-element-access}

Thử xem chuyện gì xảy ra nếu lấy phần tử vượt quá cuối mảng. Giả sử bạn chạy
đoạn code dưới đây, giống trò chơi đoán số ở Chương 2, để lấy chỉ số mảng từ
người dùng:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,panics
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access/src/main.rs}}
```

Code này compile bình thường. Chạy bằng `cargo run` rồi nhập `0`, `1`, `2`,
`3` hoặc `4`, chương trình sẽ in ra giá trị ở chỉ số tương ứng. Còn nếu nhập
số vượt quá cuối mảng, ví dụ `10`, bạn sẽ thấy kết quả như sau:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access
cargo run
10
-->

```console
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Chương trình gặp lỗi lúc chạy, ngay tại chỗ dùng giá trị không hợp lệ làm chỉ
số. Nó thoát kèm thông báo lỗi và không chạy tới câu lệnh `println!` cuối cùng.
Mỗi khi bạn lấy phần tử bằng chỉ số, Rust kiểm tra chỉ số đó có nhỏ hơn độ dài
mảng không. Nếu lớn hơn hoặc bằng độ dài, Rust sẽ panic. Bước kiểm tra này buộc
phải làm lúc chạy, nhất là trong trường hợp này, vì compiler không thể biết
trước người dùng sẽ nhập gì khi chạy chương trình.

Đây là ví dụ về các nguyên tắc an toàn bộ nhớ của Rust. Nhiều ngôn ngữ cấp thấp
không kiểm tra chuyện này, và khi bạn đưa chỉ số sai, chương trình có thể đọc
vào vùng nhớ không hợp lệ. Rust chặn loại lỗi này bằng cách thoát ngay, không
cho truy cập vùng nhớ rồi chạy tiếp. Chương 9 nói thêm về cách Rust xử lý lỗi,
và cách viết code dễ đọc, an toàn, không panic mà cũng không truy cập vùng nhớ
không hợp lệ.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[twos-complement]: https://en.wikipedia.org/wiki/Two%27s_complement
[control-flow]: ch03-05-control-flow.html#control-flow
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[stack-and-heap]: ch04-01-what-is-ownership.html#the-stack-and-the-heap
[vectors]: ch08-01-vectors.html
[unrecoverable-errors-with-panic]: ch09-01-unrecoverable-errors-with-panic.html
[appendix_b]: appendix-02-operators.md
