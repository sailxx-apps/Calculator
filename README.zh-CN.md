[English](README.md) · [العربية](README.ar.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — Android 计算器，采用 Okto 风格，具有 Google 计算器功能">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="下载Android"></a>&nbsp;;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="什么是新的"></a>

**Okto Calc 是一款 Android 计算器，具有 Google 计算器的功能集。** 百分比、括号、科学模式和计算历史；深色和浅色主题的风格 [Okto](https://github.com/sailxx/Okto)。它可以离线工作，不需要任何权限，也不包含广告。

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="特点：计算、科学模式、历史、便捷">

<details>
<summary><b>功能详情</b></summary>

### 计算

百分比取自左侧操作数，如 Google 计算器: `50 + 10%` = 55, `50 × 10%` = 5. 的 `( )` 键自行选择左括号或右括号，缺失的括号在求值时关闭，并且隐式乘法 (`2π`, `3(1+3)`) 处理正确。支持幂、平方根和阶乘。结果四舍五入至 12 位有效数字 (`0.1 + 0.2` = 0.3 );非常大和非常小的数字使用 `1.5E12` 符号。错误以纯文本形式报告：“无法除以 0”、“输入无效”。

### 科学模式

这 **f(x)** 显示屏上的按钮打开面板: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **库存** 将函数切换为其反函数: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`。角度以度或弧度为单位（DEG / RAD 开关）；值例如 `sin(180°)` 产生精确的零。在横向方向上，科学键始终位于主要键的左侧。

### 历史

最后 100 次计算结果存储在设备上。点击一行会将其结果插入到当前表达式中；该列表可以被清除。

### 方便

当您键入时，结果显示在表达式下方。长按显示屏即可复制结果；长按删除键可清除输入。长数字的数字被分组 (`1 234 567`)。可以在设置中关闭触觉反馈。

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="主题：Okto 黑暗与光明">

<details>
<summary><b>外貌</b></summary>

通过显示屏上的“设置”按钮打开设置。两个主题都使用 [Okto](https://sailxx-apps.github.io/Okto/) 布局：圆形按键、大数字无框显示屏、Golos Text 和 JetBrains Mono 字体。重音是应用程序图标中的橙色：等号键和运算符号。按下的圆形键会挤压成圆角正方形。

- **黑暗的** — 石墨背景，浅色数字。
- **光** — 浅色背景上的相同布局；为了便于阅读，操作员橙色变暗。

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="按数字：1.5 MB，0个权限，0个广告，2个主题，15个科学密钥">

<details>
<summary><b>安装</b></summary>

1. 下载 [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. 在手机上打开该文件并允许来自未知来源的安装。
3. 需要 Android 8.0 或更新版本。

</details>

<details>
<summary><b>发展</b></summary>

Kotlin 2.2 和 Jetpack Compose（材料 3），无第三方库。评估器是一个手写的递归下降解析器，包含单元测试。

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

需要 JDK 17+ 和 Android SDK（平台 35）。

README 图像以两种语言生成（文本以 `tools/readme/strings.json`); SVG 不是手工编辑的:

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

Golos Text 和 JetBrains Mono 字体根据 SIL 开放字体许可证 1.1 分发。

</details>
