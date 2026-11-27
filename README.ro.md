[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · **Română** · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — un calculator Android în stilul Okto cu funcții Google Calculator">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Descărcați pentru Android"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Ce este nou"></a>

**Okto Calc este un calculator Android cu setul de funcții Google Calculator.** Procent, paranteze, un mod științific și istoric de calcul; teme întunecate și luminoase în stilul de [Okto](https://github.com/sailxx/Okto). Funcționează offline, nu solicită permisiuni și nu conține anunțuri.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caracteristici: calcule, mod științific, istorie, comoditate">

<details>
<summary><b>Detalii caracteristici</b></summary>

### Calcule

Procentul este luat din operandul din stânga, ca în Google Calculator: `50 + 10%` = 55, `50 × 10%` = 5. Cel `( )` cheia alege o paranteză de deschidere sau de închidere singură, parantezele lipsă sunt închise la evaluare și înmulțirea implicită (`2π`, `3(1+3)`) este tratat corect. Puterile, rădăcina pătrată și factorial sunt acceptate. Rezultatele sunt rotunjite la 12 cifre semnificative (`0.1 + 0.2` = 0.3); se folosesc numere foarte mari și foarte mici `1.5E12` notaţie. Erorile sunt raportate în text simplu: „Nu se poate împărți cu 0”, „Intrare nevalidă”.

### Modul științific

The **f(x)** butonul de pe afișaj deschide un panou: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **Inv** comută funcțiile la inversele lor: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Unghiurile sunt în grade sau radiani (comutatorul DEG / RAD); valori precum `sin(180°)` da un zero exact. În orientare peisaj, cheile științifice stau întotdeauna în stânga celor principale.

### Istorie

Ultimele 100 de calcule sunt stocate pe dispozitiv. Atingerea unui rând inserează rezultatul acestuia în expresia curentă; lista poate fi ștearsă.

### Comoditate

Rezultatul este afișat sub expresie în timp ce tastați. O apăsare lungă pe afișaj copiază rezultatul; o apăsare lungă pe tasta de ștergere șterge intrarea. Cifrele numerelor lungi sunt grupate (`1 234 567`). Feedbackul haptic poate fi dezactivat din setări.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Teme: Okto întuneric și lumină">

<details>
<summary><b>Aspect</b></summary>

Setările se deschid cu butonul „Setări” de pe afișaj. Ambele teme folosesc [Okto](https://sailxx-apps.github.io/Okto/) aspect: taste rotunde, un afișaj fără cadru cu cifre mari, fonturi Golos Text și JetBrains Mono. Accentul este portocaliul din pictograma aplicației: tasta egal și semnele operatorului. O tastă rotundă apăsată se strânge într-un pătrat rotunjit.

- **Întuneric** — fundal grafit, cifre ușoare.
- **Aprinde** — același aspect pe un fundal deschis; portocaliul operator este întunecat pentru lizibilitate.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="După numere: 1.5 MB , 0 permisiuni, 0 reclame, 2 teme, 15 chei științifice">

<details>
<summary><b>Instalare</b></summary>

1. Descărcați [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Deschideți fișierul pe telefon și permiteți instalarea din surse necunoscute.
3. Android 8.0 sau mai nou este necesar.

</details>

<details>
<summary><b>Dezvoltare</b></summary>

Kotlin 2.2 și Jetpack Compose (Material 3), fără biblioteci terțe. Evaluatorul este un parser recursiv-descent scris de mână acoperit de teste unitare.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Necesită JDK 17+ și Android SDK (platforma 35).

Imaginile README sunt generate în ambele limbi (textele trăiesc în `tools/readme/strings.json`); SVG-urile nu sunt editate manual:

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

Fonturile Golos Text și JetBrains Mono sunt distribuite sub Licența pentru fonturi deschise SIL 1.1.

</details>
