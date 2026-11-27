[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — Android 計算器，採用 Okto 風格，具有 Google 計算器功能">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="下載Android"></a>&nbsp;;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="什麼是新的"></a>

**Okto Calc 是一款 Android 計算器，具有 Google 計算器的功能集。** 百分比、括號、科學模式和計算歷史；深色和淺色主題的風格 [Okto](https://github.com/sailxx/Okto)。它可以離線工作，不需要任何權限，也不包含廣告。

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="特點：計算、科學模式、歷史、便捷">

<details>
<summary><b>功能詳情</b></summary>

### 計算

百分比取自左側運算元，如 Google 計算器: `50 + 10%` = 55, `50 × 10%` = 5. 的 `( )` 鍵自行選擇左括號或右括號，缺少的括號在求值時關閉，且隱式乘法 (`2π`, `3(1+3)`) 處理正確。支援冪、平方根和階乘。結果四捨五入至 12 位有效數字 (`0.1 + 0.2` = 0.3 );非常大和非常小的數字使用 `1.5E12` 符號。錯誤以純文字報告：「無法除以 0」、「輸入無效」。

### 科學模式

這 **f(x)** 顯示幕上的按鈕開啟面板: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **庫存** 將函數切換為其反函數: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`。角度以度或弧度為單位（DEG / RAD 開關）；值例如 `sin(180°)` 產生精確的零。在橫向方向上，科學鍵始終位於主要鍵的左側。

### 歷史

最後 100 次計算結果儲存在設備上。點擊一行會將其結果插入到目前表達式中；該清單可以清除。

### 方便

當您鍵入時，結果顯示在表達式下方。長按顯示幕即可複製結果；長按刪除鍵可清除輸入。長數字的數字被分組 (`1 234 567`)。可以在設定中關閉觸覺回饋。

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="主題：Okto 黑暗與光明">

<details>
<summary><b>外貌</b></summary>

透過顯示幕上的「設定」按鈕開啟設定。兩個主題都使用 [Okto](https://sailxx-apps.github.io/Okto/) 版面：圓形按鍵、大數字無框顯示器、Golos Text 和 JetBrains Mono 字型。重音是應用程式圖示中的橘色：等號鍵和運算符號。按下的圓形鍵會擠壓成圓角正方形。

- **黑暗的** — 石墨背景，淺色數字。
- **光** — 淺色背景上的相同佈局；為了方便閱讀，操作員橙色變暗。

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="按數字：1.5 MB，0個權限，0個廣告，2個主題，15個科學金鑰">

<details>
<summary><b>安裝</b></summary>

1. 下載 [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. 在手機上開啟該檔案並允許來自未知來源的安裝。
3. 需要 Android 8.0 或更新版本。

</details>

<details>
<summary><b>發展</b></summary>

Kotlin 2.2 和 Jetpack Compose（材料 3），無第三方函式庫。評估器是一個手寫的遞歸下降解析器，包含單元測試。

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

需要 JDK 17+ 和 Android SDK（平台 35）。

README 圖像以兩種語言產生（文字以 `tools/readme/strings.json`); SVG 不是手工編輯的:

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

Golos Text 和 JetBrains Mono 字型依據 SIL 開放式字型授權 1.1 分發。

</details>
