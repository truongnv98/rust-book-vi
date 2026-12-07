## Luồng điều khiển {#control-flow}

Chạy một đoạn code tuỳ theo điều kiện có `true` hay không, và chạy lặp lại một
đoạn code chừng nào điều kiện còn `true`, là những viên gạch cơ bản của hầu hết
ngôn ngữ lập trình. Trong Rust, hai công cụ hay dùng nhất để điều khiển luồng
chạy của code là biểu thức (expression) `if` và vòng lặp.

### Biểu thức `if` {#if-expressions}

Biểu thức `if` cho code rẽ nhánh theo điều kiện. Bạn đưa ra một điều kiện rồi
nói: “Nếu điều kiện này đúng thì chạy đoạn code này. Không đúng thì đừng chạy.”

Tạo dự án mới tên branches trong thư mục projects để thử biểu thức `if`. Gõ
vào file src/main.rs:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

Biểu thức `if` nào cũng bắt đầu bằng từ khoá `if`, theo sau là điều kiện. Ở
đây, điều kiện kiểm tra biến `number` có nhỏ hơn 5 không. Đoạn code cần chạy
khi điều kiện `true` đặt ngay sau điều kiện, trong cặp ngoặc nhọn. Các đoạn code
gắn với điều kiện trong `if` đôi khi cũng được gọi là arm, giống arm của
`match` đã gặp ở phần [“So sánh số đoán với số bí
mật”][comparing-the-guess-to-the-secret-number]<!-- ignore --> trong Chương 2.

Bạn có thể thêm biểu thức `else` (ở đây mình có thêm) để chương trình có đoạn
code khác chạy khi điều kiện là `false`. Nếu không có `else` mà điều kiện
`false`, chương trình sẽ bỏ qua block `if` và chạy tiếp phần code phía sau.

Chạy thử, bạn sẽ thấy:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

Giờ đổi giá trị `number` để điều kiện thành `false` xem sao:

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

Chạy lại và xem kết quả:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

Cũng cần biết: điều kiện trong code này bắt buộc phải là `bool`. Không phải
`bool` thì sẽ bị lỗi. Thử chạy đoạn code sau:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

Lần này điều kiện của `if` tính ra `3`, và Rust báo lỗi:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

Lỗi cho biết Rust cần `bool` nhưng lại nhận một số nguyên. Khác Ruby hay
JavaScript, Rust không tự chuyển kiểu khác sang boolean. Bạn phải viết rõ ràng
và luôn đưa cho `if` một điều kiện kiểu boolean. Ví dụ muốn block `if` chỉ chạy
khi số khác `0`, bạn sửa biểu thức `if` thành:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

Chạy code này sẽ in ra `number was something other than zero`.

#### Xử lý nhiều điều kiện với `else if` {#handling-multiple-conditions-with-else-if}

Muốn có nhiều điều kiện, bạn kết hợp `if` và `else` thành `else if`. Ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

Chương trình này có bốn nhánh có thể đi. Chạy thử, bạn sẽ thấy:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

Khi chạy, chương trình kiểm tra lần lượt từng biểu thức `if` và chạy thân của
điều kiện đầu tiên là `true`. Để ý dù 6 chia hết cho 2, bạn không thấy dòng
`number is divisible by 2`, cũng không thấy dòng `number is not divisible by 4,
3, or 2` của block `else`. Lý do là Rust chỉ chạy block của điều kiện `true`
đầu tiên, tìm được rồi thì không kiểm tra các điều kiện còn lại nữa.

Dùng quá nhiều `else if` làm code rối, nên có từ hai cái trở lên thì nên tính
chuyện refactor. Chương 6 sẽ giới thiệu `match`, một cách rẽ nhánh rất mạnh của
Rust dành cho những trường hợp này.

#### Dùng `if` trong câu lệnh `let` {#using-if-in-a-let-statement}

Vì `if` là biểu thức, bạn có thể đặt nó ở vế phải của câu lệnh (statement) `let` để gán kết
quả cho biến, như Listing 3-2.

<Listing number="3-2" file-name="src/main.rs" caption="Gán kết quả của biểu thức `if` cho biến">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

Biến `number` sẽ nhận giá trị tuỳ theo kết quả của biểu thức `if`. Chạy thử xem:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

Nhớ rằng block code tính ra giá trị của biểu thức cuối cùng bên trong nó, và
bản thân một con số cũng là biểu thức. Ở đây, giá trị của cả biểu thức `if` phụ
thuộc vào block nào được chạy. Nghĩa là các giá trị mà mỗi arm của `if` có thể
trả về phải cùng kiểu. Ở Listing 3-2, arm `if` và arm `else` đều trả về số
nguyên `i32`. Nếu khác kiểu như ví dụ sau thì sẽ bị lỗi:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

Compile đoạn code này sẽ bị lỗi. Arm `if` và arm `else` trả về hai kiểu không
khớp nhau, và Rust chỉ rõ chỗ có vấn đề trong chương trình:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

Biểu thức trong block `if` tính ra số nguyên, còn biểu thức trong block `else`
tính ra chuỗi. Không được như vậy, vì mỗi biến chỉ có một kiểu, và Rust cần
biết chắc chắn ngay lúc compile (compile time) biến `number` có kiểu gì. Biết kiểu của
`number`, compiler mới kiểm tra được kiểu đó hợp lệ ở mọi chỗ dùng `number`.
Nếu kiểu của `number` chỉ xác định được lúc chạy (runtime) thì Rust không làm vậy được.
Compiler sẽ phức tạp hơn và đảm bảo được ít điều hơn về code nếu phải theo dõi
nhiều kiểu giả định cho mỗi biến.

### Lặp lại với vòng lặp {#repetition-with-loops}

Chạy một đoạn code nhiều lần là chuyện rất hay gặp. Rust có vài loại vòng
lặp cho việc này: chạy hết thân vòng lặp rồi quay lại từ đầu ngay. Để thử, tạo
dự án mới tên loops.

Rust có ba loại vòng lặp: `loop`, `while` và `for`. Mình thử từng loại.

#### Lặp code với `loop` {#repeating-code-with-loop}

Từ khoá `loop` bảo Rust chạy đi chạy lại một đoạn code, mãi mãi hoặc tới khi
bạn chủ động bảo dừng.

Ví dụ, sửa file src/main.rs trong thư mục loops thành:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

Chạy chương trình, bạn sẽ thấy `again!` in ra liên tục cho tới khi tự tay dừng
chương trình. Hầu hết terminal hỗ trợ phím tắt <kbd>ctrl</kbd>-<kbd>C</kbd> để
ngắt chương trình đang kẹt trong vòng lặp vô tận. Thử xem:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-32-loop
cargo run
CTRL-C
-->

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

Ký hiệu `^C` là chỗ bạn bấm <kbd>ctrl</kbd>-<kbd>C</kbd>.

Sau `^C` có thể có hoặc không có thêm chữ `again!`, tuỳ lúc nhận tín hiệu ngắt
thì code đang chạy tới đâu trong vòng lặp.

May là Rust cũng cho bạn thoát vòng lặp bằng code. Đặt từ khoá `break` trong
vòng lặp để báo chương trình khi nào thì dừng. Nhớ lại ở phần [“Thoát khi đoán
trúng”][quitting-after-a-correct-guess]<!-- ignore --> trong Chương 2, mình đã
làm vậy để thoát chương trình khi người chơi đoán đúng số.

Trò chơi đoán số cũng dùng `continue`. Trong vòng lặp, `continue` bảo chương
trình bỏ qua phần code còn lại của lượt lặp hiện tại và sang lượt tiếp theo.

#### Trả giá trị ra khỏi vòng lặp {#returning-values-from-loops}

Một cách dùng `loop` là thử lại một thao tác có thể thất bại, ví dụ kiểm tra
một thread đã chạy xong chưa. Có khi bạn còn cần đưa kết quả của thao tác đó ra
ngoài vòng lặp cho phần code còn lại dùng. Muốn vậy, ghi giá trị cần trả về
ngay sau biểu thức `break` dùng để dừng vòng lặp. Giá trị đó sẽ được trả ra
ngoài vòng lặp để bạn dùng, như sau:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

Trước vòng lặp, mình khai báo biến `counter` và khởi tạo bằng `0`. Sau đó khai
báo biến `result` để chứa giá trị vòng lặp trả về. Mỗi lượt lặp, mình cộng `1`
vào `counter` rồi kiểm tra `counter` đã bằng `10` chưa. Bằng rồi thì dùng
`break` kèm giá trị `counter * 2`. Sau vòng lặp có dấu chấm phẩy để kết thúc
câu lệnh gán giá trị cho `result`. Cuối cùng in ra giá trị của `result`, ở đây
là `20`.

Bạn cũng có thể `return` từ bên trong vòng lặp. `break` chỉ thoát vòng lặp hiện
tại, còn `return` luôn thoát khỏi hàm hiện tại.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### Phân biệt các vòng lặp bằng nhãn {#disambiguating-with-loop-labels}

Khi có vòng lặp lồng nhau, `break` và `continue` tác dụng lên vòng lặp trong
cùng tại chỗ đó. Bạn có thể gắn nhãn (label) cho một vòng lặp, rồi dùng nhãn đó với
`break` hoặc `continue` để chỉ định chúng tác dụng lên vòng lặp có nhãn chứ
không phải vòng trong cùng. Nhãn của vòng lặp phải bắt đầu bằng một dấu nháy
đơn. Ví dụ với hai vòng lặp lồng nhau:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

Vòng ngoài có nhãn `'counting_up`, đếm từ 0 tới 2. Vòng trong không có nhãn,
đếm ngược từ 10 xuống 9. `break` đầu tiên không ghi nhãn nên chỉ thoát vòng
trong. Câu lệnh `break 'counting_up;` thì thoát vòng ngoài. Code này in ra:

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### Viết gọn vòng lặp có điều kiện với while {#streamlining-conditional-loops-with-while}

Chương trình thường cần kiểm tra một điều kiện bên trong vòng lặp. Điều kiện
còn `true` thì vòng lặp còn chạy. Điều kiện hết `true` thì chương trình gọi
`break` để dừng. Bạn có thể làm vậy bằng cách kết hợp `loop`, `if`, `else` và
`break`, thích thì thử viết luôn. Nhưng cách này phổ biến tới mức Rust có sẵn
một cấu trúc riêng cho nó, gọi là vòng lặp `while`. Ở Listing 3-3, mình dùng
`while` để lặp ba lần, mỗi lần đếm ngược một số, rồi sau vòng lặp in ra một
thông báo và thoát.

<Listing number="3-3" file-name="src/main.rs" caption="Dùng vòng lặp `while` để chạy code chừng nào điều kiện còn `true`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

Cách này bỏ được khá nhiều tầng lồng nhau so với dùng `loop`, `if`, `else` và
`break`, mà lại rõ ràng hơn. Điều kiện còn `true` thì code chạy, không thì
thoát vòng lặp.

#### Duyệt collection với `for` {#looping-through-a-collection-with-for}

Bạn có thể dùng `while` để duyệt qua các phần tử của một collection, ví dụ một
mảng (array). Chẳng hạn vòng lặp ở Listing 3-4 in ra từng phần tử của mảng `a`.

<Listing number="3-4" file-name="src/main.rs" caption="Duyệt qua từng phần tử của collection bằng vòng lặp `while`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

Ở đây code đếm tăng dần qua các phần tử của mảng. Bắt đầu từ chỉ số `0`, lặp
cho tới chỉ số cuối cùng (tức là tới khi `index < 5` không còn `true`). Chạy
code này sẽ in ra mọi phần tử của mảng:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

Cả năm giá trị đều hiện ra trên terminal, đúng như mong đợi. Dù `index` có lúc
đạt tới `5`, vòng lặp đã dừng trước khi cố lấy giá trị thứ sáu.

Nhưng cách này dễ sai: chỉ cần chỉ số hoặc điều kiện kiểm tra sai là chương
trình có thể panic. Ví dụ bạn sửa mảng `a` còn bốn phần tử mà quên sửa điều
kiện thành `while index < 4` thì code sẽ panic. Nó cũng chậm, vì compiler phải
thêm code kiểm tra chỉ số có nằm trong mảng không ở mỗi lượt lặp.

Gọn hơn, bạn có thể dùng vòng lặp `for` để chạy code cho từng phần tử trong
collection. Vòng lặp `for` trông như Listing 3-5.

<Listing number="3-5" file-name="src/main.rs" caption="Duyệt qua từng phần tử của collection bằng vòng lặp `for`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

Chạy code này sẽ ra kết quả giống Listing 3-4. Quan trọng hơn, code giờ an toàn
hơn, hết hẳn nguy cơ bug do chạy quá cuối mảng hoặc chạy chưa tới cuối mà bỏ
sót phần tử. Mã máy sinh ra từ vòng lặp `for` cũng có thể hiệu quả hơn, vì
không phải so sánh chỉ số với độ dài mảng ở mỗi lượt lặp.

Dùng `for`, bạn đổi số phần tử của mảng mà không cần nhớ sửa chỗ nào khác,
không như cách làm ở Listing 3-4.

An toàn và gọn gàng nên `for` là loại vòng lặp được dùng nhiều nhất trong Rust.
Kể cả khi muốn chạy code một số lần nhất định, như ví dụ đếm ngược dùng `while`
ở Listing 3-3, phần lớn dân Rust vẫn dùng `for`. Cách làm là dùng `Range` của
thư viện chuẩn, sinh ra lần lượt các số bắt đầu từ một số và dừng trước một số
khác.

Đây là bản đếm ngược dùng vòng lặp `for` và một method chưa nói tới là `rev`,
để đảo ngược range:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

Trông gọn hơn hẳn, đúng không?

## Tóm tắt {#summary}

Xong rồi! Chương này khá dài: bạn đã học về biến, kiểu vô hướng và kiểu
phức hợp, hàm, comment, biểu thức `if` và vòng lặp! Để luyện tập các khái niệm
trong chương, thử viết chương trình làm những việc sau:

- Đổi nhiệt độ qua lại giữa độ F và độ C.
- Tính số Fibonacci thứ n.
- In lời bài hát Giáng sinh “The Twelve Days of Christmas”, tận dụng các đoạn
  lặp lại trong bài.

Sẵn sàng rồi thì mình sang một khái niệm mà ngôn ngữ khác hiếm khi có, còn Rust
thì có: ownership.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess
