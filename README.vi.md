[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · **Tiếng Việt**

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — máy tính Android theo kiểu Okto với các tính năng của Máy tính Google">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Tải xuống cho Android"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Có gì mới"></a>

**Okto Calc là máy tính Android với bộ tính năng của Máy tính Google.** Phần trăm, dấu ngoặc, chế độ khoa học và lịch sử tính toán; chủ đề tối và sáng theo phong cách [Okto](https://github.com/sailxx/Okto). Nó hoạt động ngoại tuyến, không yêu cầu quyền và không chứa quảng cáo.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Tính năng: tính toán, chế độ khoa học, lịch sử, tiện lợi">

<details>
<summary><b>Chi tiết tính năng</b></summary>

### Tính toán

Phần trăm được lấy từ toán hạng bên trái, như trong Máy tính Google: `50 + 10%` = 55, `50 × 10%` = 5. Cái `( )` phím chọn chính nó một dấu ngoặc mở hoặc đóng, các dấu ngoặc bị thiếu sẽ được đóng khi đánh giá và phép nhân ẩn (`2π`, `3(1+3)`) được xử lý chính xác. Quyền hạn, căn bậc hai và giai thừa được hỗ trợ. Kết quả được làm tròn đến 12 chữ số có nghĩa (`0.1 + 0.2` = 0.3 ); sử dụng số rất lớn và rất nhỏ `1.5E12` ký hiệu. Các lỗi được báo cáo ở dạng văn bản thuần túy: “Không thể chia cho 0”, “Đầu vào không hợp lệ”.

### Chế độ khoa học

các **f(x)** nút trên màn hình sẽ mở một bảng điều khiển: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **mời** chuyển các hàm sang nghịch đảo của chúng: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Các góc được tính bằng độ hoặc radian (công tắc DEG / RAD); các giá trị như `sin(180°)` mang lại một con số 0 chính xác. Theo hướng ngang, các phím khoa học luôn nằm ở bên trái của các phím chính.

### Lịch sử

100 phép tính cuối cùng được lưu trữ trên thiết bị. Nhấn vào một hàng sẽ chèn kết quả của nó vào biểu thức hiện tại; danh sách có thể được xóa.

### Sự tiện lợi

Kết quả được hiển thị dưới biểu thức khi bạn gõ. Nhấn và giữ trên màn hình sẽ sao chép kết quả; nhấn và giữ phím xóa sẽ xóa đầu vào. Các chữ số của số dài được nhóm lại (`1 234 567`). Phản hồi xúc giác có thể được tắt trong cài đặt.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Chủ đề: Okto tối và sáng">

<details>
<summary><b>Vẻ bề ngoài</b></summary>

Cài đặt mở bằng nút “Cài đặt” trên màn hình. Cả hai chủ đề đều sử dụng [Okto](https://sailxx-apps.github.io/Okto/) bố cục: phím tròn, màn hình không khung với chữ số lớn, phông chữ Golos Text và JetBrains Mono. Điểm nhấn là màu cam từ biểu tượng ứng dụng: phím bằng và dấu toán tử. Một phím tròn được nhấn sẽ ép thành một hình vuông tròn.

- **Tối tăm** — nền than chì, chữ số nhẹ.
- **Ánh sáng** — bố cục tương tự trên nền sáng; toán tử màu cam được làm tối để dễ đọc.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Theo các con số: 1.5 MB, 0 quyền, 0 quảng cáo, 2 chủ đề, 15 khóa khoa học">

<details>
<summary><b>Cài đặt</b></summary>

1. Tải xuống [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Mở tệp trên điện thoại của bạn và cho phép cài đặt từ các nguồn không xác định.
3. Cần có Android 8.0 hoặc mới hơn.

</details>

<details>
<summary><b>Phát triển</b></summary>

Kotlin 2.2 và Jetpack Compose (Tài liệu 3), không có thư viện của bên thứ ba. Bộ đánh giá là một trình phân tích cú pháp đệ quy gốc viết tay được bao phủ bởi các bài kiểm tra đơn vị.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Yêu cầu JDK 17+ và Android SDK (nền tảng 35).

Hình ảnh README được tạo bằng cả hai ngôn ngữ (văn bản có ở `tools/readme/strings.json`); các SVG không được chỉnh sửa bằng tay:

```bash
cd tools/readme && npm install && node build.mjs
```

```
app/src/main/java/com/sailxx/oktocalc/
├── MainActivity.kt   — entry point, screens, theme
├── Engine.kt         — expression parsing, evaluation, formatting
├── CalcState.kt      — input, live preview, history
├── CalcScreen.kt     — display and layouts (portrait and landscape)
├── Keys.kt           — the key
├── Panels.kt         — history and settings
└── Theme.kt          — palettes, fonts, strings, settings
```

Các phông chữ Golos Text và JetBrains Mono được phân phối theo Giấy phép Phông chữ Mở SIL 1.1 .

</details>
