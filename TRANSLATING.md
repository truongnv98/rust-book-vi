# Quy tắc dịch sách sang tiếng Việt

Người đọc là dev Việt Nam. Mục tiêu: đọc như một anh senior đang giảng cho dev
mới vào team, không phải đọc một bản dịch.

## Văn phong

- Dịch theo ý của cả đoạn, không dịch từng câu. Được tách câu dài, gộp câu
  ngắn, bỏ chữ thừa. Không được đổi ý kỹ thuật hay bỏ thông tin.
- Xưng "bạn" với người đọc. Khi nói "cùng làm" thì dùng "mình". Không dùng
  "ta", "chúng ta" lẫn lộn.
- Tránh văn dịch: "một cách", "việc + động từ", câu bị động với "được" khi
  không cần, "nó" đứng đầu câu liên tục.
- Câu đùa, thành ngữ tiếng Anh: viết lại cho tự nhiên bằng tiếng Việt, hoặc
  bỏ nếu không hợp. Không dịch nguyên văn.
- Không dùng in nghiêng (`_..._`, `*...*`), vì khó đọc. Bản gốc in nghiêng ở
  mấy kiểu chỗ sau:
  - Giới thiệu thuật ngữ (`_tuple_`, `_shadow_`): viết chữ thường.
  - Nhấn mạnh (`_not_`, `_must_`): viết lại câu cho tự nó đủ ý nhấn, ví dụ
    thêm "bắt buộc", "hoàn toàn không". Không đổi sang in đậm.
  - Tên file, thư mục (`_src/main.rs_`, `_projects_`): viết chữ thường.
  - Chữ trích nguyên từ lỗi compiler (`_mismatched types_`): để trong backtick.
- Giữ nguyên: code, lệnh, kết quả chạy chương trình, tên file, link, các comment
  HTML (`<!-- ... -->`), các dòng `{{#include ...}}`.
- Tiêu đề dịch sang tiếng Việt nhưng phải gắn ID tiếng Anh cũ ở cuối, ví dụ
  `## So sánh số đoán với số bí mật {#comparing-the-guess-to-the-secret-number}`,
  để link từ các chương khác không bị gãy. Tiêu đề không ghi tiếng Anh trong
  ngoặc, ví dụ `### Câu lệnh và biểu thức {#statements-and-expressions}`.

## Thuật ngữ

Thuật ngữ chia ba nhóm:

1. Dịch tiếng Việt, lần đầu kèm tiếng Anh trong ngoặc. Dùng cho thuật ngữ có
   từ tiếng Việt quen thuộc, nhưng người đọc vẫn cần nhận ra từ tiếng Anh vì sẽ
   gặp nó trong lỗi compiler, tài liệu Rust, keyword, hoặc khi search. Ví dụ
   compiler báo `expected expression`, `type annotations needed`.
2. Giữ tiếng Anh. Dùng cho thuật ngữ dev Việt nói thẳng bằng tiếng Anh, hoặc
   dịch ra nghe gượng (crate, scope, trait, tuple…).
3. Dịch tiếng Việt luôn. Dùng cho từ thông thường, không cần biết từ tiếng Anh
   (biến, hàm, vòng lặp…).

Còn phân vân giữa nhóm 1 và 3 thì chọn nhóm 1.

### Cách viết

- Nhóm 1: lần đầu xuất hiện trong mỗi file, viết "tiếng Việt (tiếng Anh)", ví
  dụ "biểu thức (expression)". Từ lần sau trong file đó chỉ viết tiếng Việt.
  Nếu phần đó đang dạy chính thuật ngữ này, giải thích nghĩa bằng lời ngay sau.
- Nhóm 2: lần đầu xuất hiện thì giải thích bằng lời thường. Không ghi tiếng
  Việt trong ngoặc.
- Đoạn văn chỉ nhắc lại chữ y nguyên trong lỗi compiler thì để trong backtick,
  ví dụ `mismatched types`.

### Nhóm 1: tiếng Việt, lần đầu kèm tiếng Anh

| Tiếng Anh | Tiếng Việt |
| --- | --- |
| statement | câu lệnh |
| expression | biểu thức |
| parameter | tham số (biến khai báo trong định nghĩa hàm) |
| argument | đối số (giá trị truyền vào khi gọi hàm) |
| constant | hằng |
| type annotation | khai báo kiểu |
| integer overflow | tràn số nguyên |
| scalar type | kiểu vô hướng |
| compound type | kiểu phức hợp |
| statically typed | kiểu tĩnh |
| array | mảng |
| compile time | lúc compile |
| runtime | lúc chạy |
| label (của vòng lặp) | nhãn |
| signed, unsigned | có dấu, không dấu |

### Nhóm 2: giữ tiếng Anh

| Thuật ngữ | Ghi chú |
| --- | --- |
| crate, package, dependency, registry | |
| build, compile, run | động từ: "build dự án", "compile lại" |
| scope | "đưa vào scope" |
| reference, borrow, ownership | |
| mutable, immutable | |
| shadowing, shadow | |
| tuple, unit | |
| collection | |
| destructuring | |
| signature | "signature của hàm" |
| snake case | |
| trait, enum, variant, struct | |
| method, associated function | |
| instance | |
| pattern, match, arm | "arm của `match`" |
| prelude, macro, module | |
| placeholder | |
| panic, crash | |
| type inference | lần đầu giải thích: Rust tự đoán kiểu |
| SemVer | |
| handle | |

### Nhóm 3: dịch tiếng Việt

| Tiếng Anh | Tiếng Việt |
| --- | --- |
| variable | biến |
| function | hàm |
| type | kiểu |
| string | chuỗi |
| return value | giá trị trả về |
| loop | vòng lặp |
| error | lỗi |
| standard library | thư viện chuẩn |
| standard input | stdin (hoặc "đầu vào chuẩn" khi cần giải thích) |
| comment | comment |
| warning | cảnh báo |
| project | dự án |
| directory | thư mục |
| integer | số nguyên |
| floating-point number | số thực dấu phẩy động |
| keyword | từ khoá |
| Listing | Listing (giữ nguyên, khớp với nhãn do plugin sinh ra) |
| Filename | Tên file |
