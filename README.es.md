[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · **Español** · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc: una calculadora Android al estilo Okto con funciones de Google Calculator">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Descargar para Android"></a>&nbsp;;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="Qué hay de nuevo"></a>

**Okto Calc es una calculadora Android con el conjunto de funciones de Google Calculator.** Porcentaje, paréntesis, modo científico e historial de cálculo; temas oscuros y claros al estilo de [Okto](https://github.com/sailxx/Okto). Funciona sin conexión, no solicita permisos y no contiene anuncios.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="Características: cálculos, modo científico, historia, conveniencia.">

<details>
<summary><b>Detalles de las funciones</b></summary>

### Cálculos

El porcentaje se toma del operando izquierdo, como en la Calculadora de Google.: `50 + 10%` = 55, `50 × 10%` = 5. El `( )` La clave elige un paréntesis de apertura o cierre por sí sola, los paréntesis faltantes se cierran en la evaluación y la multiplicación implícita (`2π`, `3(1+3)`) se maneja correctamente. Se admiten potencias, raíz cuadrada y factorial. Los resultados se redondean a 12 dígitos significativos. (`0.1 + 0.2` =0.3); Se utilizan números muy grandes y muy pequeños. `1.5E12` notación. Los errores se informan en texto sin formato: "No se puede dividir entre 0", "Entrada no válida".

### Modo científico

El **f(x)** El botón en la pantalla abre un panel.: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **inv** cambia las funciones a sus inversas: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. Los ángulos están en grados o radianes (el interruptor DEG / RAD); valores como `sin(180°)` dar un cero exacto. En orientación horizontal, las claves científicas siempre se encuentran a la izquierda de las principales.

### Historia

Los últimos 100 cálculos se almacenan en el dispositivo. Al tocar una fila se inserta su resultado en la expresión actual; la lista se puede borrar.

### Conveniencia

El resultado se muestra debajo de la expresión mientras escribe. Una pulsación larga en la pantalla copia el resultado; una pulsación prolongada de la tecla Eliminar borra la entrada. Los dígitos de números largos están agrupados. (`1 234 567`). La retroalimentación háptica se puede desactivar en la configuración.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="Temas: Okto oscuro y claro.">

<details>
<summary><b>Apariencia</b></summary>

La configuración se abre con el botón "Configuración" en la pantalla. Ambos temas utilizan el [Okto](https://sailxx-apps.github.io/Okto/) Diseño: teclas redondas, pantalla sin marco con dígitos grandes, fuentes Golos Text y JetBrains Mono. El acento es el color naranja del ícono de la aplicación: la tecla igual y los signos del operador. Una tecla redonda presionada se convierte en un cuadrado redondeado.

- **Oscuro** — fondo de grafito, dígitos claros.
- **Luz** — el mismo diseño sobre un fondo claro; el naranja del operador está oscurecido para mayor legibilidad.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="En números: 1.5 MB, 0 permisos, 0 anuncios, 2 temas, 15 claves científicas">

<details>
<summary><b>Instalación</b></summary>

1. Descargar [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. Abra el archivo en su teléfono y permita la instalación desde fuentes desconocidas.
3. Se requiere Android 8.0 o más reciente.

</details>

<details>
<summary><b>Desarrollo</b></summary>

Kotlin 2.2 y Jetpack Compose (Material 3), sin bibliotecas de terceros. El evaluador es un analizador de descenso recursivo escrito a mano cubierto por pruebas unitarias.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

Requiere JDK 17+ y Android SDK (plataforma 35).

Las imágenes README se generan en ambos idiomas (los textos viven en `tools/readme/strings.json`); los SVG no se editan a mano:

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

Las fuentes Golos Text y JetBrains Mono se distribuyen bajo la licencia de fuente abierta SIL 1.1.

</details>
