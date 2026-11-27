[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Polski** · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — kalkulator Android w stylu Okto z funkcjami kalkulatora Google">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Pobierz dla Android"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Co nowego"></a>

**Okto Calc to kalkulator Android z zestawem funkcji Kalkulatora Google.** Procenty, nawiasy, tryb naukowy i historia obliczeń; ciemne i jasne motywy w stylu [Okto](https://github.com/sailxx/Okto). Działa w trybie offline, nie żąda żadnych uprawnień i nie zawiera reklam.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Funkcje: obliczenia, tryb naukowy, historia, wygoda">

<details>
<summary><b>Szczegóły funkcji</b></summary>

### Obliczenia

Procent jest pobierany z lewego operandu, tak jak w Kalkulatorze Google: `50 + 10%` = 55, `50 × 10%` = 5. The `( )` key wybiera samodzielnie nawias otwierający lub zamykający, brakujące nawiasy są zamykane po ocenie i niejawnym mnożeniu (`2π`, `3(1+3)`) jest obsługiwany prawidłowo. Obsługiwane są potęgi, pierwiastki kwadratowe i silnia. Wyniki zaokrągla się do 12 cyfr znaczących (`0.1 + 0.2` = 0.3); używane są bardzo duże i bardzo małe liczby `1.5E12` notacja. Błędy są zgłaszane zwykłym tekstem: „Nie można dzielić przez 0”, „Nieprawidłowe dane wejściowe”.

### Tryb naukowy

The **k(x)** przycisk na wyświetlaczu otwiera panel: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **nr inw** zamienia funkcje na ich odwrotności: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Kąty podawane są w stopniach lub radianach (przełącznik DEG / RAD); wartości takie jak `sin(180°)` dać dokładne zero. W orientacji poziomej klucze naukowe zawsze znajdują się na lewo od głównych.

### Historia

Na urządzeniu przechowywanych jest 100 ostatnich obliczeń. Kliknięcie wiersza wstawia jego wynik do bieżącego wyrażenia; listę można wyczyścić.

### Wygoda

Wynik jest wyświetlany pod wyrażeniem podczas wpisywania. Długie naciśnięcie wyświetlacza kopiuje wynik; długie naciśnięcie klawisza usuwania kasuje wprowadzone dane. Cyfry długich liczb są pogrupowane (`1 234 567`). Reakcję dotykową można wyłączyć w ustawieniach.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Motywy: Okto ciemny i jasny">

<details>
<summary><b>Wygląd</b></summary>

Ustawienia otwiera się przyciskiem „Ustawienia” na wyświetlaczu. Obydwa motywy korzystają z [Okto](https://sailxx-apps.github.io/Okto/) układ: okrągłe klawisze, bezramkowy wyświetlacz z dużymi cyframi, czcionki Golos Text i JetBrains Mono. Akcentem jest pomarańcza z ikony aplikacji: klawisz równości i znak operatora. Wciśnięty okrągły klawisz wciska się w zaokrąglony kwadrat.

- **Ciemny** — grafitowe tło, jasne cyfry.
- **Światło** — ten sam układ na jasnym tle; pomarańczowy operator jest przyciemniony dla czytelności.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="W liczbach: 1.5 MB, 0 uprawnień, 0 reklam, 2 motywy, 15 kluczy naukowych">

<details>
<summary><b>Instalacja</b></summary>

1. Pobierać [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Otwórz plik na swoim telefonie i zezwól na instalację z nieznanych źródeł.
3. Wymagany jest Android 8.0 lub nowszy.

</details>

<details>
<summary><b>Rozwój</b></summary>

Kotlin 2.2 i Jetpack Compose (Materiał 3), brak bibliotek innych firm. Narzędzie oceniające to napisany odręcznie parser zstępujący rekursywnie objęty testami jednostkowymi.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Wymaga JDK 17+ i Android SDK (platforma 35).

Obrazy README są generowane w obu językach (teksty znajdują się w formacie `tools/readme/strings.json`); pliki SVG nie są edytowane ręcznie:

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

Czcionki Golos Text i JetBrains Mono są dystrybuowane w ramach licencji SIL Open Font License 1.1.

</details>
