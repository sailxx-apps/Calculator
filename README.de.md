[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc – ein Android-Rechner im Okto-Stil mit Google Calculator-Funktionen">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Herunterladen für Android"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Was ist neu"></a>

**Okto Calc ist ein Android-Rechner mit dem Funktionsumfang von Google Calculator.** Prozent, Klammern, ein wissenschaftlicher Modus und Berechnungsverlauf; dunkle und helle Themen im Stil von [Okto](https://github.com/sailxx/Okto). Es funktioniert offline, erfordert keine Berechtigungen und enthält keine Werbung.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Funktionen: Berechnungen, wissenschaftlicher Modus, Geschichte, Komfort">

<details>
<summary><b>Funktionsdetails</b></summary>

### Berechnungen

Der Prozentsatz wird vom linken Operanden übernommen, wie im Google-Rechner: `50 + 10%` = 55, `50 × 10%` = 5. Die `( )` Die Taste wählt selbst eine öffnende oder schließende Klammer aus. Fehlende Klammern werden bei der Auswertung und impliziter Multiplikation geschlossen (`2π`, `3(1+3)`) wird richtig gehandhabt. Potenzen, Quadratwurzel und Fakultät werden unterstützt. Die Ergebnisse werden auf 12 signifikante Stellen gerundet (`0.1 + 0.2` = 0.3 ); sehr große und sehr kleine Zahlen verwenden `1.5E12` Notation. Fehler werden im Klartext gemeldet: „Kann nicht durch 0 dividieren“, „Ungültige Eingabe“.

### Wissenschaftlicher Modus

Der **f(x)** Durch Klicken auf die Schaltfläche auf dem Display wird ein Fenster geöffnet: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **Inv** schaltet die Funktionen in ihre Umkehrungen um: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Winkel werden in Grad oder Bogenmaß angegeben (Schalter DEG / RAD); Werte wie z `sin(180°)` eine exakte Null ergeben. Im Querformat befinden sich die wissenschaftlichen Tasten immer links von den Haupttasten.

### Geschichte

Die letzten 100 Berechnungen werden auf dem Gerät gespeichert. Durch Tippen auf eine Zeile wird das Ergebnis in den aktuellen Ausdruck eingefügt. Die Liste kann gelöscht werden.

### Bequemlichkeit

Das Ergebnis wird während der Eingabe unter dem Ausdruck angezeigt. Ein langer Druck auf das Display kopiert das Ergebnis; Ein langer Druck auf die Entf-Taste löscht die Eingabe. Ziffern langer Zahlen werden gruppiert (`1 234 567`). Haptisches Feedback kann in den Einstellungen ausgeschaltet werden.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Themen: Okto dunkel und hell">

<details>
<summary><b>Aussehen</b></summary>

Die Einstellungen werden mit der Schaltfläche „Einstellungen“ auf dem Display geöffnet. Beide Themen verwenden die [Okto](https://sailxx-apps.github.io/Okto/) Layout: runde Tasten, rahmenloses Display mit großen Ziffern, Schriftarten Golos Text und JetBrains Mono. Der Akzent ist das Orange des App-Symbols: die Gleichheitstaste und die Operatorzeichen. Eine gedrückte runde Taste drückt sich in ein abgerundetes Quadrat.

- **Dunkel** — Graphithintergrund, helle Ziffern.
- **Licht** — das gleiche Layout auf hellem Hintergrund; Das Operator-Orange ist zur besseren Lesbarkeit abgedunkelt.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Nach Zahlen: 1.5 MB, 0 Berechtigungen, 0 Anzeigen, 2 Themen, 15 wissenschaftliche Schlüssel">

<details>
<summary><b>Installation</b></summary>

1. Herunterladen [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Öffnen Sie die Datei auf Ihrem Telefon und erlauben Sie die Installation aus unbekannten Quellen.
3. Android 8.0 oder neuer ist erforderlich.

</details>

<details>
<summary><b>Entwicklung</b></summary>

Kotlin 2.2 und Jetpack Compose (Material 3), keine Bibliotheken von Drittanbietern. Der Evaluator ist ein handgeschriebener rekursiver Parser, der durch Unit-Tests abgedeckt wird.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Erfordert JDK 17+ und Android SDK (Plattform 35).

README-Bilder werden in beiden Sprachen generiert (Texte leben in `tools/readme/strings.json`); Die SVGs werden nicht von Hand bearbeitet:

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

Die Schriftarten Golos Text und JetBrains Mono werden unter der SIL Open Font License 1.1 vertrieben.

</details>
