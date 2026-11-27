[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · **日本語** · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — Google 電卓機能を備えた Okto スタイルの Android 電卓">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Android用ダウンロード"></a>&nbsp;&nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="新着情報"></a>

**Okto Calc は、Google 電卓の機能セットを備えた Android 電卓です。** パーセント、括弧、科学モードおよび計算履歴。のスタイルの暗いテーマと明るいテーマ [Okto](https://github.com/sailxx/Okto)。オフラインで動作し、許可を要求せず、広告も含まれません。

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="機能: 計算、科学モード、歴史、便利さ">

<details>
<summary><b>機能の詳細</b></summary>

### 計算

パーセントは、Google Calculator のように、左のオペランドから取得されます。: `50 + 10%` = 55, `50 × 10%` = 5. `( )` キーは、開始括弧または終了括弧を単独で選択し、欠落している括弧は評価時に閉じられ、暗黙的な乗算を行います。 (`2π`, `3(1+3)`) 正しく処理されます。べき乗、平方根、階乗がサポートされています。結果は有効数字 12 桁に四捨五入されます (`0.1 + 0.2` = 0.3 );非常に大きい数値と非常に小さい数値を使用します `1.5E12` 表記。エラーはプレーンテキストで報告されます:「0 で割ることはできません」、「入力が無効です」。

### 科学モード

の **f(x)** ディスプレイ上のボタンでパネルが開きます: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **投資家** 関数をその逆関数に切り替えます: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`。角度は度またはラジアンで表されます (DEG / RAD スイッチ)。などの値 `sin(180°)` 正確なゼロが得られます。横向きでは、科学キーは常にメインキーの左側に配置されます。

### 歴史

最新 100 回の計算がデバイスに保存されます。行をタップすると、その結果が現在の式に挿入されます。リストをクリアできます。

### 利便性

入力中の式の下に結果が表示されます。ディスプレイを長押しすると、結果がコピーされます。削除キーを長押しすると入力がクリアされます。長い数字の数字がグループ化されます (`1 234 567`)。触覚フィードバックは設定でオフにすることができます。

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="テーマ: Okto ダークとライト">

<details>
<summary><b>外観</b></summary>

ディスプレイ上の「設定」ボタンで設定を開きます。どちらのテーマでも、 [Okto](https://sailxx-apps.github.io/Okto/) レイアウト: 丸いキー、大きな数字を備えたフレームレス ディスプレイ、Golos Text および JetBrains Mono フォント。アクセントはアプリアイコンのオレンジ色、つまり等号キーと演算子記号です。丸いキーを押すと丸い四角形になります。

- **暗い** — グラファイトの背景、光の数字。
- **ライト** — 明るい背景に同じレイアウト。オペレータのオレンジ色は、読みやすくするために暗く表示されています。

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="数字で見ると: 1.5 MB、権限 0、広告 0、テーマ 2、科学キー 15">

<details>
<summary><b>インストール</b></summary>

1. ダウンロード [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. 携帯電話でファイルを開き、不明なソースからのインストールを許可します。
3. Android 8.0以降が必要です。

</details>

<details>
<summary><b>発達</b></summary>

Kotlin 2.2 および Jetpack Compose (マテリアル 3)、サードパーティ ライブラリなし。エバリュエーターは、単体テストでカバーされる手書きの再帰降下パーサーです。

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

JDK 17+ および Android SDK (プラットフォーム 35) が必要です。

README 画像は両方の言語で生成されます (テキストは `tools/readme/strings.json`); SVG は手動で編集されていません:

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

Golos Text および JetBrains Mono フォントは、SIL オープン フォント ライセンス 1.1 に基づいて配布されています。

</details>
