## Hàm {#functions}

Code Rust dùng hàm ở khắp nơi. Bạn đã gặp một trong những hàm quan trọng nhất:
hàm `main`, điểm bắt đầu của nhiều chương trình. Bạn cũng đã gặp từ khoá `fn`,
dùng để khai báo hàm mới.

Tên hàm và tên biến trong Rust theo quy ước snake case: viết thường toàn bộ,
các từ nối bằng dấu gạch dưới. Đây là một chương trình có định nghĩa hàm:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

Định nghĩa hàm trong Rust bằng `fn`, theo sau là tên hàm và cặp ngoặc tròn.
Cặp ngoặc nhọn cho compiler biết thân hàm bắt đầu và kết thúc ở đâu.

Gọi hàm nào đã định nghĩa thì viết tên hàm kèm cặp ngoặc tròn. Vì
`another_function` đã được định nghĩa trong chương trình, bạn gọi được nó từ
trong hàm `main`. Để ý là `another_function` định nghĩa sau hàm `main` trong
file code, nhưng định nghĩa trước cũng được. Rust không quan tâm bạn định nghĩa
hàm ở đâu, chỉ cần hàm nằm trong scope mà chỗ gọi nhìn thấy được.

Tạo dự án binary mới tên functions để thử thêm về hàm. Chép ví dụ
`another_function` vào src/main.rs rồi chạy. Bạn sẽ thấy:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

Các dòng chạy theo đúng thứ tự xuất hiện trong hàm `main`. Đầu tiên in ra
“Hello, world!”, sau đó gọi `another_function` và in ra thông báo của nó.

### Tham số {#parameters}

Hàm có thể có tham số (parameter): những biến đặc biệt thuộc signature của hàm.
Hàm có tham số thì khi gọi, bạn truyền giá trị cụ thể cho các tham số đó. Nói
chính xác, giá trị cụ thể truyền vào khi gọi hàm gọi là đối số (argument), còn
biến khai báo trong định nghĩa hàm mới là tham số. Nhưng khi nói chuyện bình
thường, người ta hay dùng lẫn hai từ này cho cả hai thứ.

Bản `another_function` này có thêm một tham số:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

Chạy thử, bạn sẽ thấy:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

`another_function` khai báo một tham số tên `x`, kiểu `i32`. Khi truyền `5` vào
`another_function`, macro `println!` đặt `5` vào chỗ cặp ngoặc nhọn chứa `x`
trong chuỗi định dạng.

Trong signature của hàm, bạn bắt buộc phải khai báo kiểu cho từng tham số. Đây
là quyết định có chủ ý trong thiết kế của Rust: bắt khai báo kiểu (type
annotation) ở định nghĩa hàm thì compiler gần như không bao giờ cần bạn khai
báo kiểu ở chỗ khác trong code để hiểu bạn muốn kiểu gì. Biết hàm cần kiểu gì,
compiler cũng báo lỗi dễ hiểu hơn.

Hàm có nhiều tham số thì khai báo cách nhau bằng dấu phẩy, như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

Ví dụ này tạo hàm `print_labeled_measurement` có hai tham số. Tham số đầu tên
`value`, kiểu `i32`. Tham số thứ hai tên `unit_label`, kiểu `char`. Hàm in ra
một dòng chứa cả `value` lẫn `unit_label`.

Chạy thử nhé. Thay code trong file src/main.rs của dự án functions bằng ví dụ
trên rồi chạy `cargo run`:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

Mình gọi hàm với đối số `5` cho `value` và `'h'` cho `unit_label`, nên kết quả
in ra có hai giá trị đó.

### Câu lệnh và biểu thức {#statements-and-expressions}

Thân hàm gồm một loạt câu lệnh (statement), và có thể kết thúc bằng một biểu
thức (expression). Các hàm từ đầu tới giờ chưa có biểu thức ở cuối, nhưng bạn
đã thấy biểu thức nằm trong câu lệnh. Rust là ngôn ngữ dựa trên biểu thức, nên
phân biệt được câu lệnh và biểu thức là rất quan trọng. Các ngôn ngữ khác không
phân biệt kiểu này, nên mình cùng xem câu lệnh, biểu thức là gì, và khác nhau
thế nào thì ảnh hưởng tới thân hàm ra sao.

- Câu lệnh là chỉ thị thực hiện một hành động nào đó, không trả về giá trị.
- Biểu thức được tính ra một giá trị.

Xem vài ví dụ.

Thật ra mình đã dùng cả câu lệnh lẫn biểu thức rồi. Tạo biến và gán giá trị
bằng `let` là một câu lệnh. Trong Listing 3-1, `let y = 6;` là một câu lệnh.

<Listing number="3-1" file-name="src/main.rs" caption="Hàm `main` chứa một câu lệnh">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

Định nghĩa hàm cũng là câu lệnh: cả ví dụ trên tự nó là một câu lệnh. (Nhưng
lát nữa bạn sẽ thấy, gọi hàm thì không phải câu lệnh.)

Câu lệnh không trả về giá trị. Vì vậy bạn không gán được câu lệnh `let` cho
biến khác như đoạn code dưới đây, sẽ bị lỗi:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

Chạy chương trình này, bạn sẽ nhận lỗi như sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

Câu lệnh `let y = 6` không trả về giá trị, nên `x` chẳng có gì để gắn vào. Điểm
này khác các ngôn ngữ như C hay Ruby, nơi phép gán trả về giá trị được gán. Ở
những ngôn ngữ đó, bạn viết được `x = y = 6` để cả `x` và `y` cùng bằng `6`.
Rust thì không.

Biểu thức tính ra một giá trị, và chiếm phần lớn code bạn sẽ viết trong Rust.
Ví dụ phép toán `5 + 6` là một biểu thức, tính ra `11`. Biểu thức có thể nằm
trong câu lệnh: ở Listing 3-1, số `6` trong câu lệnh `let y = 6;` là một biểu
thức tính ra `6`. Gọi hàm là biểu thức. Gọi macro là biểu thức. Một block scope
mới tạo bằng cặp ngoặc nhọn cũng là biểu thức, ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

Biểu thức này:

```rust,ignore
{
    let x = 3;
    x + 1
}
```

là một block, trong trường hợp này tính ra `4`. Giá trị đó được gắn vào `y`
trong câu lệnh `let`. Để ý dòng `x + 1` không có dấu chấm phẩy ở cuối, khác hầu
hết các dòng bạn thấy từ đầu tới giờ. Biểu thức không có dấu chấm phẩy ở cuối.
Thêm dấu chấm phẩy vào cuối biểu thức là biến nó thành câu lệnh, và khi đó nó
không trả về giá trị nữa. Nhớ điều này khi đọc tiếp phần giá trị trả về của hàm
và biểu thức.

### Hàm có giá trị trả về {#functions-with-return-values}

Hàm có thể trả giá trị về cho code gọi nó. Giá trị trả về không cần đặt tên,
nhưng phải khai báo kiểu sau mũi tên (`->`). Trong Rust, giá trị trả về của hàm
chính là giá trị của biểu thức cuối cùng trong thân hàm. Bạn có thể trả về sớm
bằng từ khoá `return` kèm giá trị, nhưng phần lớn hàm ngầm trả về biểu thức
cuối. Ví dụ một hàm có giá trị trả về:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

Hàm `five` không gọi hàm nào, không gọi macro, thậm chí không có câu lệnh `let`
nào, chỉ có mỗi số `5`. Đó là một hàm hoàn toàn hợp lệ trong Rust. Để ý kiểu
trả về cũng được khai báo là `-> i32`. Chạy thử, kết quả sẽ như sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

Số `5` trong `five` là giá trị trả về của hàm, nên kiểu trả về là `i32`. Xem kỹ
hơn, có hai điểm quan trọng. Thứ nhất, dòng `let x = five();` cho thấy mình
dùng giá trị trả về của hàm để khởi tạo biến. Hàm `five` trả về `5`, nên dòng
đó tương đương:

```rust
let x = 5;
```

Thứ hai, hàm `five` không có tham số và có khai báo kiểu trả về, còn thân hàm
chỉ có mỗi số `5` không kèm dấu chấm phẩy, vì đó là biểu thức có giá trị mình
muốn trả về.

Xem thêm một ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

Chạy code này sẽ in ra `The value of x is: 6`. Nhưng nếu thêm dấu chấm phẩy vào
cuối dòng `x + 1`, biến nó từ biểu thức thành câu lệnh, thì sao?

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

Compile đoạn code này sẽ bị lỗi như sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

Thông báo lỗi chính, `mismatched types`, chỉ ra đúng vấn đề của đoạn code. Định
nghĩa hàm `plus_one` nói sẽ trả về `i32`, nhưng câu lệnh không tính ra giá trị,
mà được biểu diễn bằng `()`, kiểu unit. Vậy là hàm không trả về gì, trái với
định nghĩa, nên bị lỗi. Ở kết quả trên, Rust còn gợi ý cách sửa: bỏ dấu chấm
phẩy đi là hết lỗi.
