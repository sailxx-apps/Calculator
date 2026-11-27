[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — une calculatrice Android dans le style Okto avec les fonctionnalités de Google Calculator">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Télécharger pour Android"></a>&nbsp;;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Quoi de neuf"></a>

**Okto Calc est une calculatrice Android dotée de l'ensemble des fonctionnalités de Google Calculator.** Pourcentage, parenthèses, mode scientifique et historique des calculs ; thèmes sombres et clairs dans le style de [Okto](https://github.com/sailxx/Okto). Il fonctionne hors ligne, ne demande aucune autorisation et ne contient aucune publicité.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Caractéristiques : calculs, mode scientifique, historique, commodité">

<details>
<summary><b>Détails des fonctionnalités</b></summary>

### Calculs

Le pourcentage est extrait de l'opérande de gauche, comme dans Google Calculator: `50 + 10%` = 55, `50 × 10%` = 5. Le `( )` la clé sélectionne elle-même une parenthèse ouvrante ou fermante, les parenthèses manquantes sont fermées lors de l'évaluation et de la multiplication implicite (`2π`, `3(1+3)`) est géré correctement. Les puissances, la racine carrée et la factorielle sont prises en charge. Les résultats sont arrondis à 12 chiffres significatifs (`0.1 + 0.2` = 0.3 ); les très grands et les très petits nombres utilisent `1.5E12` notation. Les erreurs sont signalées en texte clair : « Impossible de diviser par 0 », « Entrée invalide ».

### Mode scientifique

Le **f(x)** Le bouton sur l'écran ouvre un panneau: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **Inv.** commute les fonctions vers leurs inverses: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Les angles sont en degrés ou en radians (le commutateur DEG / RAD) ; des valeurs telles que `sin(180°)` donne un zéro exact. En orientation paysage, les clés scientifiques se trouvent toujours à gauche des clés principales.

### Histoire

Les 100 derniers calculs sont stockés sur l'appareil. Appuyer sur une ligne insère son résultat dans l'expression actuelle ; la liste peut être effacée.

### Commodité

Le résultat s'affiche sous l'expression pendant que vous tapez. Un appui long sur l'écran copie le résultat ; un appui long sur la touche Suppr efface la saisie. Les chiffres des nombres longs sont regroupés (`1 234 567`). Le retour haptique peut être désactivé dans les paramètres.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Thèmes : Okto sombre et clair">

<details>
<summary><b>Apparence</b></summary>

Les paramètres s'ouvrent avec le bouton « Paramètres » sur l'écran. Les deux thèmes utilisent le [Okto](https://sailxx-apps.github.io/Okto/) disposition : touches rondes, affichage sans cadre avec de grands chiffres, polices Golos Text et JetBrains Mono. L'accent est l'orange de l'icône de l'application : la touche égale et les signes de l'opérateur. Une touche ronde enfoncée se serre dans un carré arrondi.

- **Sombre** — fond graphite, chiffres clairs.
- **Lumière** — la même disposition sur fond clair ; l'opérateur orange est assombri pour plus de lisibilité.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="En chiffres : 1.5 MB , 0 autorisations, 0 publicité, 2 thèmes, 15 clés scientifiques">

<details>
<summary><b>Installation</b></summary>

1. Télécharger [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Ouvrez le fichier sur votre téléphone et autorisez l'installation à partir de sources inconnues.
3. Android 8.0 ou une version plus récente est requise.

</details>

<details>
<summary><b>Développement</b></summary>

Kotlin 2.2 et Jetpack Compose (Matériau 3), pas de bibliothèques tierces. L'évaluateur est un analyseur de descente récursive écrit à la main et couvert par des tests unitaires.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Nécessite le JDK 17+ et le Android SDK (plateforme 35).

Les images README sont générées dans les deux langues (les textes sont en direct dans `tools/readme/strings.json`); les SVG ne sont pas édités à la main:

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

Les polices Golos Text et JetBrains Mono sont distribuées sous la licence de police ouverte SIL 1.1.

</details>
