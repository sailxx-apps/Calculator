[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · **Italiano** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc: una calcolatrice Android in stile Okto con funzionalità di Google Calcolatrice">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Scarica per Android"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Cosa c&#x27;è di nuovo"></a>

**Okto Calc è una calcolatrice Android con il set di funzionalità di Google Calculator.** Percentuale, parentesi, modalità scientifica e cronologia dei calcoli; temi scuri e chiari nello stile di [Okto](https://github.com/sailxx/Okto). Funziona offline, non richiede autorizzazioni e non contiene pubblicità.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caratteristiche: calcoli, modalità scientifica, cronologia, comodità">

<details>
<summary><b>Dettagli delle funzionalità</b></summary>

### Calcoli

La percentuale viene presa dall'operando di sinistra, come in Google Calculator: `50 + 10%` = 55, `50 × 10%` = 5. Il `( )` il tasto seleziona da solo una parentesi di apertura o di chiusura, le parentesi mancanti vengono chiuse durante la valutazione e la moltiplicazione implicita (`2π`, `3(1+3)`) viene gestito correttamente. Sono supportate potenze, radice quadrata e fattoriale. I risultati vengono arrotondati a 12 cifre significative (`0.1 + 0.2` = 0.3 ); utilizzare numeri molto grandi e molto piccoli `1.5E12` notazione. Gli errori vengono riportati in testo semplice: “Impossibile dividere per 0”, “Input non valido”.

### Modalità scientifica

IL **f(x)** Il pulsante sul display apre un pannello: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **Inv** commuta le funzioni al loro inverso: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Gli angoli sono espressi in gradi o radianti (l'interruttore DEG / RAD); valori come `sin(180°)` dare uno zero esatto. Nell'orientamento orizzontale i tasti scientifici si trovano sempre a sinistra di quelli principali.

### Storia

Gli ultimi 100 calcoli vengono memorizzati sul dispositivo. Toccando una riga si inserisce il suo risultato nell'espressione corrente; l'elenco può essere cancellato.

### Convenienza

Il risultato viene visualizzato sotto l'espressione durante la digitazione. Una pressione prolungata sul display copia il risultato; una pressione prolungata sul tasto Elimina cancella l'input. Le cifre dei numeri lunghi vengono raggruppate (`1 234 567`). Il feedback tattile può essere disattivato nelle impostazioni.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Temi: Okto scuro e chiaro">

<details>
<summary><b>Aspetto</b></summary>

Le impostazioni si aprono con il pulsante “Impostazioni” sul display. Entrambi i temi utilizzano l'estensione [Okto](https://sailxx-apps.github.io/Okto/) layout: tasti rotondi, display senza cornice con cifre grandi, caratteri Golos Text e JetBrains Mono. L'accento è l'arancione dell'icona dell'app: il tasto uguale e i segni dell'operatore. Un tasto rotondo premuto si inserisce in un quadrato arrotondato.

- **Buio** — sfondo in grafite, cifre chiare.
- **Leggero** — lo stesso layout su sfondo chiaro; l'operatore arancione è oscurato per garantire la leggibilità.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="Dai numeri: 1.5 MB , 0 permessi, 0 annunci, 2 temi, 15 chiavi scientifiche">

<details>
<summary><b>Installazione</b></summary>

1. Scaricamento [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Apri il file sul tuo telefono e consenti l'installazione da fonti sconosciute.
3. È richiesto Android 8.0 o versione successiva.

</details>

<details>
<summary><b>Sviluppo</b></summary>

Kotlin 2.2 e Jetpack Compose (Materiale 3), nessuna libreria di terze parti. Il valutatore è un parser di discesa ricorsiva scritto a mano coperto da test unitari.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Richiede JDK 17+ e Android SDK (piattaforma 35).

Le immagini README vengono generate in entrambe le lingue (i testi vivono in `tools/readme/strings.json`); gli SVG non vengono modificati manualmente:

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

I font Golos Text e JetBrains Mono sono distribuiti sotto la licenza SIL Open Font 1.1.

</details>
