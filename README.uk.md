[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Українська** · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — калькулятор Android в стилі Okto з функціями Google Calculator">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Завантажити для Android"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Що нового"></a>

**Okto Calc — це калькулятор Android із набором функцій Google Calculator.** Відсотки, дужки, науковий режим і історія розрахунків; темні і світлі теми в стилі [Okto](https://github.com/sailxx/Okto). Він працює в автономному режимі, не вимагає дозволів і не містить реклами.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Особливості: розрахунки, науковий режим, історія, зручність">

<details>
<summary><b>Деталі функції</b></summary>

### Розрахунки

Відсоток береться з лівого операнда, як у Google Calculator: `50 + 10%` = 55, `50 × 10%` = 5. The `( )` клавіша самостійно вибирає відкриваючу або закриваючу дужку, відсутні дужки закриваються під час оцінки та неявне множення (`2π`, `3(1+3)`) обробляється правильно. Підтримуються степені, квадратний корінь і факториал. Результати округлюються до 12 значущих цифр (`0.1 + 0.2` = 0.3 ); використання дуже великих і дуже малих чисел `1.5E12` позначення. Помилки повідомляються відкритим текстом: «Неможливо поділити на 0», «Невірне введення».

### Науковий режим

The **f(x)** кнопка на дисплеї відкриває панель: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **інв** перемикає функції на їх зворотні: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Кути вказані в градусах або радіанах (перемикач DEG / RAD); такі цінності, як `sin(180°)` дають точний нуль. У альбомній орієнтації наукові клавіші завжди розташовані ліворуч від основних.

### історія

Останні 100 обчислень зберігаються на пристрої. Торкання рядка вставляє його результат у поточний вираз; список можна очистити.

### зручність

Результат відображається під виразом під час введення. Тривале натискання на дисплеї копіює результат; тривале натискання клавіші видалення очищає введені дані. Цифри довгих чисел групуються (`1 234 567`). Тактильний відгук можна вимкнути в налаштуваннях.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Теми: Okto темний і світлий">

<details>
<summary><b>Зовнішній вигляд</b></summary>

Налаштування відкриваються за допомогою кнопки «Налаштування» на дисплеї. Обидві теми використовують [Okto](https://sailxx-apps.github.io/Okto/) розкладка: круглі клавіші, безрамковий дисплей з великими цифрами, шрифти Golos Text і JetBrains Mono. Акцент – помаранчевий колір із значка програми: клавіша дорівнює та знаки оператора. Натиснута кругла клавіша стискається в округлий квадрат.

- **Темний** — графітовий фон, світлі цифри.
- **світло** — такий же макет на світлому фоні; оранжевий оператор затемнений для читабельності.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="За цифрами: 1.5 MB , 0 дозволів, 0 оголошень, 2 теми, 15 наукових ключів">

<details>
<summary><b>монтаж</b></summary>

1. Завантажити [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Відкрийте файл на телефоні та дозвольте встановлення з невідомих джерел.
3. Потрібен Android 8.0 або новіший.

</details>

<details>
<summary><b>розвиток</b></summary>

Kotlin 2.2 і Jetpack Compose (Матеріал 3), без сторонніх бібліотек. Оцінювач — це рукописний синтаксичний аналізатор з рекурсивним спуском, який покривається модульними тестами.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Потрібен JDK 17+ і Android SDK (платформа 35).

Зображення README генеруються обома мовами (тексти живуть у `tools/readme/strings.json`); SVG не редагуються вручну:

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

Шрифти Golos Text і JetBrains Mono розповсюджуються за ліцензією SIL Open Font License 1.1.

</details>
