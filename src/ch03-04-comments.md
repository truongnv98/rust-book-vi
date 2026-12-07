## Comment {#comments}

Lập trình viên nào cũng cố viết code dễ hiểu, nhưng đôi khi vẫn cần giải thích
thêm. Lúc đó họ để lại comment trong code. Compiler bỏ qua comment, nhưng
người đọc code thì có thể thấy chúng hữu ích.

Một comment đơn giản:

```rust
// hello, world
```

Trong Rust, kiểu comment chuẩn bắt đầu bằng hai dấu gạch chéo và kéo dài tới
hết dòng. Comment dài hơn một dòng thì mỗi dòng đều phải có `//`, như sau:

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

Comment cũng có thể đặt ở cuối dòng code:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

Nhưng bạn sẽ hay gặp kiểu này hơn: comment nằm riêng một dòng, ngay trên đoạn
code nó giải thích:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

Rust còn một loại comment nữa là documentation comment, sẽ nói ở phần [“Đưa
crate lên Crates.io”][publishing]<!-- ignore --> trong Chương 14.

[publishing]: ch14-02-publishing-to-crates-io.html
