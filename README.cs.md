[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **Čeština** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — Android kalkulačka ve stylu Okto s funkcemi Google Calculator">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Stáhnout pro Android"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Co je nového"></a>

**Okto Calc je kalkulačka Android se sadou funkcí Kalkulačka Google.** Procenta, závorky, vědecký režim a historie výpočtu; tmavé a světlé motivy ve stylu [Okto](https://github.com/sailxx/Okto). Funguje offline, nevyžaduje žádná oprávnění a neobsahuje žádné reklamy.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Funkce: výpočty, vědecký režim, historie, pohodlí">

<details>
<summary><b>Podrobnosti funkce</b></summary>

### Výpočty

Procento se bere z levého operandu jako v Google Calculator: `50 + 10%` = 55, `50 × 10%` = 5 `( )` klíč vybere otevírací nebo uzavírací závorku sám, chybějící závorky jsou uzavřeny při vyhodnocení a implicitní násobení (`2π`, `3(1+3)`) je zacházeno správně. Podporovány jsou mocniny, druhá odmocnina a faktoriál. Výsledky jsou zaokrouhleny na 12 platných číslic (`0.1 + 0.2` = 0.3); použití velmi velkých a velmi malých čísel `1.5E12` notový zápis. Chyby jsou hlášeny jako prostý text: „Nelze dělit 0“, „Neplatný vstup“.

### Vědecký režim

The **f(x)** tlačítko na displeji otevře panel: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **Inv** přepne funkce na jejich inverze: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Úhly jsou ve stupních nebo radiánech (přepínač DEG / RAD); hodnoty jako např `sin(180°)` dát přesnou nulu. Při orientaci na šířku jsou vědecké klávesy vždy vlevo od hlavních.

### Dějiny

V zařízení je uloženo posledních 100 výpočtů. Klepnutím na řádek vložíte jeho výsledek do aktuálního výrazu; seznam lze vymazat.

### Pohodlí

Výsledek se při psaní zobrazuje pod výrazem. Dlouhé stisknutí na displeji zkopíruje výsledek; dlouhým stisknutím klávesy Delete vymažete zadání. Číslice dlouhých čísel jsou seskupeny (`1 234 567`). Haptickou odezvu lze vypnout v nastavení.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Motivy: Okto tmavé a světlé">

<details>
<summary><b>Vzhled</b></summary>

Nastavení otevřete tlačítkem „Nastavení“ na displeji. Obě témata využívají [Okto](https://sailxx-apps.github.io/Okto/) rozložení: kulaté klávesy, bezrámečkový displej s velkými číslicemi, fonty Golos Text a JetBrains Mono. Akcent je oranžová z ikony aplikace: klávesa rovná se a znaky operátora. Stlačená kulatá klávesa se vmáčkne do zaobleného čtverce.

- **Tmavý** — grafitové pozadí, světlé číslice.
- **Světlo** — stejné rozložení na světlém pozadí; Oranžový ovladač je ztmavený kvůli čitelnosti.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Podle čísel: 1.5 MB , 0 oprávnění, 0 reklam, 2 motivy, 15 vědeckých klíčů">

<details>
<summary><b>Instalace</b></summary>

1. Stáhnout [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Otevřete soubor v telefonu a povolte instalaci z neznámých zdrojů.
3. Android Je vyžadován 8.0 nebo novější.

</details>

<details>
<summary><b>Rozvoj</b></summary>

Kotlin 2.2 a Jetpack Compose (materiál 3), žádné knihovny třetích stran. Hodnotitel je ručně psaný rekurzivní sestupový analyzátor pokrytý jednotkovými testy.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Vyžaduje JDK 17+ a Android SDK (platforma 35).

Obrázky README jsou generovány v obou jazycích (texty jsou živé `tools/readme/strings.json`); SVG se neupravují ručně:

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

Písma Golos Text a JetBrains Mono jsou distribuována pod licencí SIL Open Font License 1.1.

</details>
