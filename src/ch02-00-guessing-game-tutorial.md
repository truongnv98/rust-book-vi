# Lập trình trò chơi đoán số {#programming-a-guessing-game}

Cách học Rust nhanh nhất là bắt tay vào làm. Trong chương này, mình sẽ cùng
viết một chương trình nhỏ, và qua đó bạn sẽ gặp một loạt khái niệm hay dùng:
`let`, `match`, method, associated function, crate bên ngoài… Chương này chỉ
cần bạn biết dùng chúng ở mức cơ bản. Các chương sau mới đi vào chi tiết.

Chương trình là một bài kinh điển cho người mới: trò chơi đoán số. Máy chọn
ngẫu nhiên một số nguyên từ 1 đến 100, rồi bảo người chơi đoán. Mỗi lần đoán,
máy báo số đó nhỏ hơn hay lớn hơn đáp án. Đoán trúng thì máy chúc mừng và kết
thúc.

## Tạo dự án mới {#setting-up-a-new-project}

Vào thư mục projects bạn đã tạo ở Chương 1, rồi dùng Cargo tạo dự án mới:

```console
$ cargo new guessing_game
$ cd guessing_game
```

Lệnh `cargo new` nhận tên dự án (`guessing_game`) làm argument đầu tiên. Lệnh
thứ hai chuyển vào thư mục dự án vừa tạo.

Mở file Cargo.toml Cargo vừa sinh ra:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial
rm -rf no-listing-01-cargo-new
cargo new no-listing-01-cargo-new --name guessing_game
cd no-listing-01-cargo-new
cargo run > output.txt 2>&1
cd ../../..
-->

<span class="filename">Tên file: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

Giống ở Chương 1, `cargo new` đã viết sẵn một chương trình “Hello, world!”.
Xem file src/main.rs:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

Giờ compile và chạy luôn bằng một lệnh `cargo run`:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

`cargo run` rất tiện khi bạn sửa đi sửa lại liên tục: sửa một chút, chạy thử,
ổn rồi mới làm tiếp. Cả chương này mình sẽ làm đúng như vậy.

Mở lại src/main.rs. Toàn bộ code của trò chơi sẽ nằm trong file này.

## Xử lý một lần đoán {#processing-a-guess}

Phần đầu tiên: hỏi người chơi nhập số, đọc số đó vào, và kiểm tra xem có đúng
dạng không. Trước mắt, mình chỉ cần cho người chơi nhập số đoán. Gõ code trong
Listing 2-1 vào src/main.rs.

<Listing number="2-1" file-name="src/main.rs" caption="Nhận số đoán từ người chơi và in ra">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

Đoạn code này có khá nhiều thứ mới, mình đi qua từng dòng. Để đọc dữ liệu
người dùng nhập và in kết quả ra, cần đưa thư viện nhập/xuất `io` vào scope.
`io` nằm trong thư viện chuẩn của Rust, tên là `std`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

Rust tự đưa sẵn một số thứ trong thư viện chuẩn vào scope của mọi chương
trình. Nhóm này gọi là prelude. Bạn có thể xem prelude gồm những gì [trong
tài liệu thư viện chuẩn][prelude].

Thứ bạn cần mà không có trong prelude thì phải tự đưa vào scope bằng `use`. Ở
đây, `use std::io` cho bạn nhiều chức năng hữu ích, trong đó có đọc dữ liệu
người dùng nhập.

Như đã biết ở Chương 1, hàm `main` là nơi chương trình bắt đầu chạy:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

`fn` dùng để khai báo hàm. Cặp ngoặc `()` rỗng nghĩa là hàm không có parameter
(tham số).
Dấu `{` mở đầu thân hàm.

Cũng từ Chương 1, bạn biết `println!` là macro in chuỗi ra màn hình:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

Hai dòng này in ra tên trò chơi và nhắc người chơi nhập số.

### Lưu giá trị vào biến {#storing-values-with-variables}

Tiếp theo, tạo một biến để chứa thứ người chơi nhập:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

Bắt đầu thú vị rồi đây! Dòng ngắn này làm khá nhiều việc. `let` dùng để tạo
biến. Thêm một ví dụ nữa:

```rust,ignore
let apples = 5;
```

Dòng này tạo biến `apples` có giá trị `5`. Trong Rust, biến mặc định là
immutable: gán giá trị rồi thì không sửa được nữa. Phần [“Biến và
mutability”][variables-and-mutability]<!-- ignore --> ở Chương 3 sẽ nói kỹ chuyện
này. Muốn biến sửa được (mutable), thêm `mut` trước tên biến:

```rust,ignore
let apples = 5; // immutable
let mut bananas = 5; // mutable
```

> Ghi chú: `//` mở đầu một comment, kéo dài tới hết dòng. Rust bỏ qua toàn bộ
> comment. [Chương 3][comments]<!-- ignore --> sẽ nói thêm về comment.

Quay lại trò chơi. Giờ bạn đã hiểu `let mut guess` tạo ra một biến mutable tên
`guess`. Dấu `=` nghĩa là gán giá trị cho biến ngay tại đây. Giá trị bên phải
là kết quả của `String::new`, một hàm trả về một instance `String` mới.
[`String`][string]<!-- ignore --> là kiểu chuỗi của thư viện chuẩn, mã hoá
UTF-8 và có thể nối thêm nội dung.

`::` trong `String::new` cho biết `new` là associated function của kiểu
`String`. Associated function là hàm gắn với một kiểu, ở đây là `String`, chứ
không gắn với một giá trị cụ thể. Hàm `new` này tạo ra một chuỗi rỗng. Rất
nhiều kiểu có hàm `new`, vì đây là cái tên quen thuộc cho hàm tạo giá trị mới.

Tóm lại, `let mut guess = String::new();` tạo một biến mutable, đang chứa một
chuỗi rỗng. Xong dòng đầu tiên!

### Đọc dữ liệu người chơi nhập {#receiving-user-input}

Dòng đầu chương trình có `use std::io;` để lấy chức năng nhập/xuất từ thư viện
chuẩn. Giờ mình gọi hàm `stdin` trong module `io` để đọc dữ liệu người chơi
nhập:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

Nếu đầu file không có `use std::io;`, bạn vẫn gọi được hàm này bằng tên đầy đủ
`std::io::stdin`. Hàm `stdin` trả về một instance
[`std::io::Stdin`][iostdin]<!-- ignore -->, là handle tới stdin (đầu vào chuẩn)
của terminal.

Tiếp theo, `.read_line(&mut guess)` gọi method [`read_line`][read_line]<!--
ignore --> trên handle đó để đọc thứ người chơi gõ. `read_line` lấy mọi thứ
người chơi gõ vào stdin rồi nối vào cuối một chuỗi (không xoá nội dung cũ).
Vì vậy mình truyền `&mut guess` vào để chỉ cho nó biết nối vào chuỗi nào.
Chuỗi đó phải mutable thì method mới sửa được nội dung.

Dấu `&` nghĩa là argument này là một reference. Reference cho nhiều chỗ trong
code cùng dùng một dữ liệu mà không phải copy dữ liệu đó ra nhiều lần trong bộ
nhớ. Reference là phần khá phức tạp, và một trong những điểm mạnh lớn của Rust
là dùng reference vừa an toàn vừa dễ. Để làm xong chương trình này, bạn chưa
cần biết nhiều. Chỉ cần nhớ: giống biến, reference mặc định cũng immutable.
Muốn sửa được thì phải viết `&mut guess` chứ không phải `&guess`. (Chương 4 sẽ
giải thích reference kỹ hơn.)

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

### Xử lý lỗi có thể xảy ra bằng `Result` {#handling-potential-failure-with-result}

Vẫn là statement (câu lệnh) đó. Phần tiếp theo nằm trên dòng thứ ba, nhưng về
mặt code nó vẫn thuộc cùng một statement:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

Bạn cũng có thể viết gọn trên một dòng:

```rust,ignore
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

Nhưng một dòng dài như vậy khó đọc. Khi gọi nhiều method nối nhau kiểu
`.method_name()`, nên xuống dòng cho dễ nhìn. Giờ xem dòng này làm gì.

Ngoài việc ghi dữ liệu người chơi nhập vào chuỗi, `read_line` còn trả về một
giá trị kiểu [`Result`][result]<!-- ignore -->. `Result` là một [enum][enums]<!-- ignore -->,
tức là kiểu chỉ nhận một trong vài giá trị cố định. Mỗi giá trị đó gọi là một
variant. [Chương 6][enums]<!-- ignore --> sẽ nói kỹ về enum.

`Result` dùng để báo kết quả thành công hay lỗi. Nó có hai variant:

- `Ok`: chạy thành công, bên trong chứa giá trị kết quả.
- `Err`: có lỗi, bên trong chứa thông tin lỗi gì, vì sao.

Giống mọi kiểu khác, `Result` có các method riêng, trong đó có
[`expect`][expect]<!-- ignore -->. Nếu giá trị là `Err`, `expect` làm chương
trình crash và in ra thông báo bạn truyền vào. Với `read_line`, lỗi kiểu này
thường đến từ hệ điều hành. Nếu giá trị là `Ok`, `expect` lấy giá trị bên
trong `Ok` ra trả về cho bạn dùng. Ở đây, giá trị đó là số byte người chơi đã
nhập.

Nếu không gọi `expect`, chương trình vẫn compile được, nhưng Rust sẽ cảnh báo:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

Rust nhắc bạn chưa dùng giá trị `Result` mà `read_line` trả về, tức là chương
trình đang bỏ qua một lỗi có thể xảy ra.

Cách đúng để hết cảnh báo là viết code xử lý lỗi hẳn hoi. Nhưng ở đây, có lỗi
thì cho chương trình dừng luôn cũng được, nên dùng `expect` là đủ. Cách xử lý
lỗi mà không dừng chương trình nằm ở [Chương 9][recover]<!-- ignore -->.

### In giá trị bằng placeholder của `println!` {#printing-values-with-println-placeholders}

Ngoài dấu `}` đóng hàm, chỉ còn một dòng nữa:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

Dòng này in ra chuỗi người chơi vừa nhập. `{}` là placeholder, tức là chỗ để
điền giá trị vào. Bạn cứ hình dung `{}` như đôi càng cua kẹp giữ một giá trị.

- In giá trị của biến: viết tên biến vào trong ngoặc, ví dụ `{x}`.
- In kết quả của một expression (biểu thức): để `{}` rỗng trong chuỗi, rồi liệt
  kê các expression sau chuỗi, cách nhau bằng dấu phẩy, theo đúng thứ tự các `{}`.

Ví dụ in cả biến lẫn expression trong một lần gọi `println!`:

```rust
let x = 5;
let y = 10;

println!("x = {x} and y + 2 = {}", y + 2);
```

Kết quả in ra là `x = 5 and y + 2 = 12`.

### Chạy thử phần đầu {#testing-the-first-part}

Chạy thử bằng `cargo run`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-01/
cargo clean
cargo run
input 6 -->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

Xong phần đầu: chương trình đã đọc được số từ bàn phím và in ra lại.

## Tạo số bí mật {#generating-a-secret-number}

Tiếp theo cần một số bí mật để người chơi đoán. Mỗi lần chơi phải ra số khác
nhau thì mới chơi lại được nhiều lần. Mình chọn số ngẫu nhiên từ 1 đến 100 để
không quá khó. Thư viện chuẩn của Rust chưa có chức năng sinh số ngẫu nhiên,
nhưng team Rust có làm sẵn [crate `rand`][randcrate] cho việc này.

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

### Thêm chức năng bằng crate {#increasing-functionality-with-a-crate}

Nhắc lại: crate là một gói mã nguồn Rust. Dự án mình đang làm là binary
crate, tức là chạy được. Còn `rand` là library crate: chứa code để các
chương trình khác dùng, tự nó không chạy được.

Quản lý crate bên ngoài là chỗ Cargo làm tốt nhất. Muốn dùng `rand`, trước
hết phải khai báo nó là dependency trong Cargo.toml. Mở file đó và thêm dòng
dưới đây vào cuối, ngay dưới mục `[dependencies]` Cargo đã tạo sẵn. Nhớ ghi
đúng phiên bản như dưới, nếu không code ví dụ trong bài có thể không chạy:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Tên file: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

Trong Cargo.toml, mọi dòng sau một tiêu đề mục đều thuộc mục đó, cho tới khi
gặp mục khác. Mục `[dependencies]` khai báo dự án cần những crate nào, phiên
bản nào. Ở đây mình khai báo `rand` phiên bản `0.10.1`. Cargo hiểu [Semantic
Versioning][semver]<!-- ignore --> (gọi tắt là SemVer), một chuẩn đánh số
phiên bản. Viết `0.10.1` thực ra là viết tắt của `^0.10.1`, nghĩa là mọi phiên
bản từ 0.10.1 trở lên nhưng dưới 0.11.0.

Theo SemVer, các phiên bản trong khoảng đó có API tương thích với 0.10.1. Nhờ
vậy bạn luôn lấy được bản vá mới nhất mà code trong chương này vẫn chạy. Còn từ
0.11.0 trở lên thì không đảm bảo API giống như trong các ví dụ.

Giờ chưa sửa code gì, cứ build thử dự án như Listing 2-2.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
rm Cargo.lock
cargo clean
cargo build -->

<Listing number="2-2" caption="Kết quả `cargo build` sau khi thêm crate `rand` vào dependency">

```console
$ cargo build
    Updating crates.io index
     Locking 8 packages to latest Rust 1.96.0 compatible versions
  Downloaded rand_core v0.10.1
  Downloaded chacha20 v0.10.1
  Downloaded rand v0.10.1
  Downloaded 3 crates (162.9KiB) in 0.59s
   Compiling libc v0.2.186
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.3
   Compiling cfg-if v1.0.4
   Compiling chacha20 v0.10.1
   Compiling rand v0.10.1
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.03s
```

</Listing>

Máy bạn có thể ra số phiên bản khác (nhờ SemVer nên vẫn chạy với code này),
các dòng khác tuỳ hệ điều hành, và thứ tự các dòng cũng có thể khác.

Khi có dependency mới, Cargo tải phiên bản mới nhất của mọi thứ dependency đó
cần từ registry. Registry là bản sao dữ liệu của [Crates.io][cratesio], nơi
cộng đồng Rust đăng các crate mã nguồn mở cho mọi người dùng.

Cập nhật registry xong, Cargo xem mục `[dependencies]` và tải những crate chưa
có trên máy. Bạn chỉ khai báo mỗi `rand`, nhưng Cargo tải thêm cả các crate mà
`rand` cần. Tải xong, Rust compile các crate đó trước, rồi mới compile dự án
của bạn.

Chạy lại `cargo build` ngay mà không sửa gì thì bạn chỉ thấy đúng dòng
`Finished`. Cargo biết dependency đã tải và compile rồi, Cargo.toml không đổi,
code của bạn cũng không đổi, nên chẳng có gì phải làm.

Còn nếu bạn sửa nhẹ src/main.rs, lưu lại rồi build, sẽ chỉ có hai dòng:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
touch src/main.rs
cargo build -->

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

Cargo chỉ compile lại phần bạn vừa sửa trong src/main.rs. Dependency không
đổi nên dùng lại bản đã compile.

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

#### Build lần nào cũng ra cùng kết quả {#ensuring-reproducible-builds}

Cargo đảm bảo bạn hay bất kỳ ai build code này đều ra cùng một kết quả: nó chỉ
dùng đúng các phiên bản dependency đã chọn, cho tới khi bạn bảo đổi.

Ví dụ, tuần sau `rand` ra bản 0.10.2, sửa một lỗi quan trọng nhưng lại sinh
lỗi mới làm hỏng code của bạn. Để tránh chuyện này, lần đầu chạy `cargo build`
Rust tạo file Cargo.lock. Giờ trong thư mục guessing_game đã có file này.

Lần build đầu tiên, Cargo tìm các phiên bản dependency phù hợp rồi ghi hết vào
Cargo.lock. Những lần sau, thấy đã có Cargo.lock, Cargo dùng luôn các phiên
bản ghi trong đó thay vì tìm lại. Nhờ vậy dự án của bạn sẽ đứng yên ở 0.10.1
cho tới khi bạn chủ động nâng cấp. Vì quan trọng như vậy nên Cargo.lock
thường được commit vào git cùng với code.

#### Nâng cấp crate lên phiên bản mới {#updating-a-crate-to-get-a-new-version}

Khi nào thật sự muốn nâng cấp, bạn dùng lệnh `cargo update`. Lệnh này bỏ qua
Cargo.lock, tìm các phiên bản mới nhất còn khớp với khai báo trong
Cargo.toml, rồi ghi lại vào Cargo.lock. Với khai báo hiện tại, Cargo chỉ
tìm trong khoảng từ 0.10.1 tới dưới 0.11.0. Giả sử `rand` vừa ra hai bản
0.10.2 và 0.999.0, chạy `cargo update` sẽ thấy:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
cargo update
assuming there is a new version of rand; otherwise use another update
as a guide to creating the hypothetical output shown here -->

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.96.0 compatible version
    Updating rand v0.10.1 -> v0.10.2 (available: v0.999.0)
```

Cargo bỏ qua bản 0.999.0, và Cargo.lock đổi sang ghi `rand` 0.10.2. Muốn
dùng 0.999.0 hoặc các bản 0.999.x, bạn phải sửa Cargo.toml thành như dưới
(đừng sửa thật, vì các ví dụ tiếp theo vẫn dùng `rand` 0.10):

```toml
[dependencies]
rand = "0.999.0"
```

Lần `cargo build` tiếp theo, Cargo sẽ cập nhật registry và chọn lại phiên bản
`rand` theo khai báo mới.

Về [Cargo][doccargo]<!-- ignore --> và [hệ sinh thái crate][doccratesio]<!--
ignore --> còn nhiều thứ để nói, Chương 14 sẽ quay lại. Giờ bạn biết vậy là đủ.
Vì Cargo giúp dùng lại thư viện rất dễ, dân Rust thường viết các dự án nhỏ gọn,
ghép lại từ nhiều package có sẵn.

### Sinh số ngẫu nhiên {#generating-a-random-number}

Giờ dùng `rand` để sinh số bí mật. Sửa src/main.rs như Listing 2-3.

<Listing number="2-3" file-name="src/main.rs" caption="Thêm code sinh số ngẫu nhiên">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

Đầu tiên là dòng `use rand::prelude::*;`. Module `prelude` của `rand` gom
những thứ hay dùng nhất của crate này, và `use` đưa chúng vào scope.

Tiếp theo là hai dòng mới ở giữa. Dòng thứ nhất gọi `rand::rng` để lấy bộ sinh
số ngẫu nhiên. Bộ này riêng cho thread đang chạy, và được hệ điều hành cấp
seed. Sau đó gọi method `random_range` trên bộ sinh số. Method này thuộc trait
`RngExt`, nằm trong `rand::prelude` mà mình vừa `use` ở trên. `random_range`
nhận một range và trả về một số ngẫu nhiên trong range đó. Range dạng
`start..=end` lấy cả hai đầu, nên viết `1..=100` là từ 1 đến 100.

> Ghi chú: Không ai tự nhiên biết crate có những hàm, method gì để dùng, nên
> crate nào cũng có tài liệu hướng dẫn. Cargo có một lệnh rất tiện:
> `cargo doc --open` build tài liệu của tất cả dependency ngay trên máy bạn và
> mở ra trong trình duyệt. Ví dụ muốn xem `rand` còn làm được gì, chạy
> `cargo doc --open` rồi bấm vào `rand` ở cột bên trái.

Dòng mới thứ hai in số bí mật ra. In ra để dễ thử trong lúc viết code thôi,
bản cuối sẽ xoá đi. Vừa chạy đã lộ đáp án thì còn gì là trò chơi!

Chạy thử vài lần:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-03/
cargo run
4
cargo run
5
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

Mỗi lần chạy sẽ ra một số khác nhau, luôn nằm trong khoảng 1 đến 100. Có cảnh
báo thì bỏ qua được. Nếu báo lỗi, kiểm tra xem Cargo.toml đã có
`rand = "0.10.1"` chưa. Các bản `rand` sau này có thể đổi API, nhưng mọi bản
`0.10.x` đều chạy được với code trong chương này.

## So sánh số đoán với số bí mật {#comparing-the-guess-to-the-secret-number}

Có số người chơi đoán và số bí mật rồi, giờ so sánh hai số. Code ở Listing
2-4. Lưu ý đoạn này chưa compile được, lát nữa sẽ giải thích vì sao.

<Listing number="2-4" file-name="src/main.rs" caption="Xử lý các kết quả có thể có khi so sánh hai số">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

Đầu tiên, thêm một dòng `use` để đưa `std::cmp::Ordering` từ thư viện chuẩn
vào scope. `Ordering` cũng là một enum, gồm ba variant `Less`, `Greater` và
`Equal`, ứng với ba kết quả khi so sánh hai giá trị: nhỏ hơn, lớn hơn, bằng.

Sau đó là năm dòng mới ở cuối, dùng tới `Ordering`. Method `cmp` so sánh hai
giá trị, và gọi được trên mọi thứ so sánh được. Nó nhận một reference tới giá
trị cần so sánh cùng: ở đây là so `guess` với `secret_number`. Kết quả trả về
là một variant của `Ordering`. Mình dùng expression [`match`][match]<!-- ignore
--> để quyết định làm gì tiếp, tuỳ theo `cmp` trả về variant nào.

Một expression `match` gồm nhiều arm. Mỗi arm có một pattern để so khớp, và
đoạn code sẽ chạy nếu giá trị khớp với pattern đó. Rust lấy giá trị đưa vào
`match` rồi so lần lượt với pattern của từng arm. Pattern và `match` là hai tính
năng rất mạnh của Rust: bạn mô tả được đủ mọi trường hợp code có thể gặp, và
compiler đảm bảo bạn không bỏ sót trường hợp nào. Chương 6 và Chương 19 sẽ nói
kỹ về hai tính năng này.

Thử đi qua một ví dụ. Giả sử người chơi đoán 50, còn số bí mật lần này là 38.

So 50 với 38, `cmp` trả về `Ordering::Greater` vì 50 lớn hơn. `match` nhận
`Ordering::Greater` và bắt đầu so từng arm. Arm đầu tiên có pattern
`Ordering::Less`, không khớp, bỏ qua. Arm thứ hai có pattern
`Ordering::Greater`, khớp! Code của arm này chạy và in `Too big!` ra màn hình.
`match` dừng ngay ở arm khớp đầu tiên, nên arm cuối không được xét tới.

Nhưng như đã nói, code ở Listing 2-4 chưa compile được. Thử xem:

<!--
The error numbers in this output should be that of the code **WITHOUT** the
anchor or snip comments
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

Lỗi chính là `mismatched types`: hai kiểu không khớp nhau. Rust kiểm tra kiểu
rất chặt ngay lúc compile time, nhưng cũng có type inference, tức là tự đoán kiểu
được. Khi viết `let mut guess = String::new()`, Rust tự hiểu `guess` là
`String` nên bạn không phải ghi kiểu. Còn `secret_number` là kiểu số. Rust có
nhiều kiểu số chứa được giá trị từ 1 đến 100: `i32` (số 32-bit), `u32` (số
32-bit không dấu), `i64` (số 64-bit)… Không có gì gợi ý khác thì Rust mặc định
dùng `i32`, nên `secret_number` đang là `i32`. Lỗi xảy ra vì Rust không cho so
sánh chuỗi với số.

Vậy cần đổi `String` người chơi nhập sang kiểu số rồi mới so với số bí mật.
Thêm dòng này vào thân hàm `main`:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

Dòng đó là:

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

Ở đây tạo một biến tên `guess`. Khoan, chẳng phải đã có biến `guess` rồi sao?
Đúng vậy, nhưng Rust cho phép khai báo biến mới trùng tên để thay biến cũ, gọi
là shadowing. Nhờ shadowing, bạn dùng lại được tên `guess` mà không phải đặt
hai tên kiểu `guess_str` và `guess`. [Chương 3][shadowing]<!-- ignore --> sẽ
nói kỹ hơn. Tạm thời chỉ cần biết shadowing hay được dùng khi đổi một giá trị
từ kiểu này sang kiểu khác.

Biến mới này nhận giá trị của expression `guess.trim().parse()`. Chữ `guess`
trong expression là biến `guess` cũ, đang chứa chuỗi người chơi nhập.

- `trim` xoá khoảng trắng ở đầu và cuối chuỗi. Bước này bắt buộc, vì `u32` chỉ
  chứa số. Người chơi phải bấm <kbd>enter</kbd> thì `read_line` mới nhận, và
  phím enter thêm một ký tự xuống dòng vào chuỗi. Ví dụ gõ <kbd>5</kbd> rồi
  bấm <kbd>enter</kbd> thì `guess` là `5\n`, với `\n` là ký tự xuống dòng.
  (Trên Windows, enter sinh ra `\r\n`.) `trim` xoá `\n` hoặc `\r\n`, chỉ còn
  lại `5`.
- [`parse`][parse]<!-- ignore --> đổi chuỗi sang kiểu khác, ở đây là sang số.
  Phải nói rõ cho Rust biết muốn kiểu số nào, bằng cách viết `let guess: u32`.
  Dấu `:` sau `guess` là để ghi kiểu cho biến. `u32` là số nguyên 32-bit
  không dấu, lựa chọn hợp lý cho một số dương nhỏ. Các kiểu số khác nằm ở
  [Chương 3][integers]<!-- ignore -->.

Thêm nữa, vì `guess` giờ là `u32` và được so với `secret_number`, Rust tự suy
ra `secret_number` cũng phải là `u32`. Vậy là hai bên cùng kiểu, so được rồi!

`parse` chỉ chạy được khi chuỗi thật sự là số, nên rất dễ lỗi. Ví dụ chuỗi
`A👍%` thì không cách nào đổi ra số. Vì có thể lỗi, `parse` trả về `Result`,
giống `read_line` (xem lại phần [“Xử lý lỗi có thể xảy ra bằng
`Result`”](#handling-potential-failure-with-result)<!-- ignore -->). Mình xử lý
y như lần trước, dùng `expect`. Nếu `parse` trả về `Err` vì chuỗi không phải
số, `expect` làm trò chơi crash và in ra thông báo mình đã viết. Nếu đổi được,
`parse` trả về `Ok`, và `expect` lấy con số bên trong `Ok` ra.

Chạy thử:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/
touch src/main.rs
cargo run
  76
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

Ngon! Dù gõ thừa mấy dấu cách phía trước, chương trình vẫn hiểu người chơi
đoán 76. Chạy thêm vài lần, thử đủ các trường hợp: đoán trúng, đoán lớn quá,
đoán nhỏ quá.

Trò chơi gần xong rồi, nhưng người chơi mới đoán được một lần. Thêm vòng lặp
để sửa chuyện đó.

## Cho đoán nhiều lần bằng vòng lặp {#allowing-multiple-guesses-with-looping}

Từ khoá `loop` tạo một vòng lặp vô hạn. Thêm vòng lặp để người chơi được đoán
nhiều lần:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

Mọi thứ từ chỗ hỏi số đoán trở xuống giờ đã nằm trong vòng lặp. Nhớ thụt các
dòng trong vòng lặp vào thêm bốn dấu cách, rồi chạy lại. Chương trình giờ sẽ
hỏi mãi không thôi, và lại sinh ra vấn đề mới: người chơi không thoát ra được!

Người chơi lúc nào cũng có thể bấm <kbd>ctrl</kbd>-<kbd>C</kbd> để ngắt chương
trình. Ngoài ra còn một cách thoát khác, như đã nhắc ở phần [“So sánh số đoán
với số bí mật”](#comparing-the-guess-to-the-secret-number)<!-- ignore -->: nhập
thứ gì không phải số thì chương trình crash. Tận dụng điều đó để thoát:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-04-looping/
touch src/main.rs
cargo run
(too small guess)
(too big guess)
(correct guess)
quit
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' (6694925) panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Gõ `quit` thì thoát được thật, nhưng gõ bất cứ thứ gì không phải số cũng thoát.
Thế này chưa ổn. Đoán trúng thì trò chơi phải tự dừng.

### Thoát khi đoán trúng {#quitting-after-a-correct-guess}

Thêm lệnh `break` để thoát khi người chơi thắng:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

Có `break` ngay sau `You win!`, đoán trúng là thoát vòng lặp. Vòng lặp là phần
cuối của `main`, nên thoát vòng lặp cũng là kết thúc chương trình.

### Xử lý khi nhập sai {#handling-invalid-input}

Làm thêm một bước cho trò chơi tử tế hơn: người chơi nhập thứ không phải số
thì bỏ qua và cho đoán tiếp, thay vì crash. Sửa dòng đổi `guess` từ `String`
sang `u32` như Listing 2-5.

<Listing number="2-5" file-name="src/main.rs" caption="Nhập không phải số thì bỏ qua và hỏi lại, không crash chương trình">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

Thay `expect` bằng `match`, tức là chuyển từ "lỗi thì crash" sang "lỗi thì tự
xử lý". `parse` trả về `Result`, mà `Result` là enum có hai variant `Ok` và
`Err`. Vì vậy dùng `match` được, y như đã làm với kết quả `Ordering` của `cmp`.

- Nếu `parse` đổi được chuỗi ra số, nó trả về `Ok` chứa con số đó. `Ok` khớp
  với pattern ở arm đầu, và `match` trả về luôn giá trị `num` nằm trong `Ok`.
  Con số này được gán vào biến `guess` mới, đúng như mình muốn.
- Nếu `parse` không đổi được, nó trả về `Err` chứa thông tin lỗi. `Err` không
  khớp với `Ok(num)` ở arm đầu, nhưng khớp với `Err(_)` ở arm thứ hai. Dấu `_`
  nghĩa là khớp với mọi giá trị: ở đây là bắt mọi `Err`, bên trong chứa gì cũng
  được. Khi đó chương trình chạy code của arm thứ hai là `continue`, tức là nhảy
  sang lượt lặp tiếp theo của `loop` và hỏi số đoán mới.

Kết quả là chương trình bỏ qua mọi lỗi `parse` gặp phải!

Giờ mọi thứ đã chạy đúng. Thử xem:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-05/
cargo run
(too small guess)
(too big guess)
foo
(correct guess)
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

Tuyệt! Còn một chỉnh sửa nhỏ cuối cùng. Chương trình vẫn đang in số bí mật ra,
tiện cho lúc thử nhưng làm hỏng trò chơi. Xoá dòng `println!` in số bí mật đi.
Listing 2-6 là code hoàn chỉnh.

<Listing number="2-6" file-name="src/main.rs" caption="Code hoàn chỉnh của trò chơi đoán số">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

Vậy là bạn đã viết xong trò chơi đoán số. Chúc mừng!

## Tóm tắt {#summary}

Qua dự án này, bạn đã làm quen với khá nhiều thứ mới của Rust: `let`, `match`,
hàm, cách dùng crate bên ngoài… Mấy chương tới sẽ đi kỹ vào từng thứ:

- Chương 3: những khái niệm ngôn ngữ nào cũng có như biến, kiểu dữ liệu, hàm,
  và cách dùng chúng trong Rust.
- Chương 4: ownership, tính năng làm Rust khác hẳn các ngôn ngữ khác.
- Chương 5: struct và cách viết method.
- Chương 6: enum hoạt động thế nào.

[prelude]: ../std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: ../std/string/struct.String.html
[iostdin]: ../std/io/struct.Stdin.html
[read_line]: ../std/io/struct.Stdin.html#method.read_line
[result]: ../std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: ../std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: ../std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
