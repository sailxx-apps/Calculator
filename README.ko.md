[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · **한국어** · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Okto Calc — Google 계산기 기능을 갖춘 Okto 스타일의 Android 계산기">

<a href="https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk"><img src="assets/readme/btn-android-en.svg" height="52" alt="Android용 다운로드"></a>&nbsp; &nbsp;<a href="https://github.com/sailxx/Okto-Calculator/releases/latest"><img src="assets/readme/btn-new-en.svg" height="52" alt="새로운 소식"></a>

**Okto Calc는 Google 계산기의 기능 세트를 갖춘 Android 계산기입니다.** 백분율, 괄호, 과학 모드 및 계산 기록; 어둡고 밝은 테마 스타일 [Okto](https://github.com/sailxx/Okto). 오프라인으로 작동하며 권한을 요청하지 않으며 광고가 포함되어 있지 않습니다.

</div>

<br>

<img src="assets/readme/features-en.svg" width="100%" alt="기능: 계산, 과학 모드, 역사, 편의성">

<details>
<summary><b>기능 세부정보</b></summary>

### 계산

백분율은 Google 계산기와 같이 왼쪽 피연산자에서 가져옵니다.: `50 + 10%` = 55, `50 × 10%` = 5. `( )` 키는 여는 괄호나 닫는 괄호를 단독으로 선택하고 누락된 괄호는 평가 시 닫히고 암시적 곱셈을 수행합니다. (`2π`, `3(1+3)`) 올바르게 처리됩니다. 거듭제곱, 제곱근 및 계승이 지원됩니다. 결과는 유효 숫자 12자리로 반올림됩니다. (`0.1 + 0.2` = 0.3 ); 매우 큰 숫자와 매우 작은 숫자를 사용합니다. `1.5E12` 표기법. 오류는 일반 텍스트로 보고됩니다: "0으로 나눌 수 없습니다", "잘못된 입력".

### 과학 모드

그만큼 **에프엑스(f(x))** 디스플레이의 버튼을 누르면 패널이 열립니다.: `sin`, `cos`, `tan`, `ln`, `log`, `π`, `e`, `xʸ`, `x²`, `x⁻¹`, `x!`, `√`, `|x|`. **인보이스** 함수를 역으로 전환합니다.: `sin⁻¹`, `cos⁻¹`, `tan⁻¹`, `eˣ`, `10ˣ`, `x³`. 각도는 도 또는 라디안 단위입니다(DEG / RAD 스위치). 다음과 같은 값 `sin(180°)` 정확한 0을 산출합니다. 가로 방향에서는 과학적 키가 항상 주요 키의 왼쪽에 위치합니다.

### 역사

최근 100개의 계산이 장치에 저장됩니다. 행을 탭하면 해당 결과가 현재 표현식에 삽입됩니다. 목록을 지울 수 있습니다.

### 편의

입력하는 동안 결과가 표현식 아래에 표시됩니다. 디스플레이를 길게 누르면 결과가 복사됩니다. 삭제 키를 길게 누르면 입력 내용이 지워집니다. 긴 숫자의 숫자가 그룹화됩니다. (`1 234 567`). 햅틱 피드백은 설정에서 끌 수 있습니다.

</details>

<br>

<img src="assets/readme/themes-en.svg" width="100%" alt="테마: Okto 어둡고 밝음">

<details>
<summary><b>모습</b></summary>

설정은 디스플레이의 "설정" 버튼으로 열립니다. 두 테마 모두 [Okto](https://sailxx-apps.github.io/Okto/) 레이아웃: 둥근 키, 큰 숫자가 포함된 프레임 없는 디스플레이, Golos Text 및 JetBrains Mono 글꼴. 악센트는 앱 아이콘의 주황색입니다. 즉, 등호 키와 연산자 기호입니다. 둥근 키를 누르면 둥근 사각형이 만들어집니다.

- **어두운** — 흑연 배경, 밝은 숫자.
- **빛** — 밝은 배경에 동일한 레이아웃; 연산자 주황색은 가독성을 위해 어둡게 표시됩니다.

</details>

<br>

<img src="assets/readme/numbers-en.svg" width="100%" alt="숫자로 보기: 1.5 MB , 권한 0개, 광고 0개, 테마 2개, 과학 키 15개">

<details>
<summary><b>설치</b></summary>

1. 다운로드 [`OktoCalc.apk`](https://github.com/sailxx/Okto-Calculator/releases/latest/download/OktoCalc.apk).
2. 휴대폰에서 파일을 열고 알 수 없는 소스로부터의 설치를 허용하세요.
3. Android 8.0 이상이 필요합니다.

</details>

<details>
<summary><b>개발</b></summary>

Kotlin 2.2 및 Jetpack Compose(Material 3), 타사 라이브러리 없음. 평가자는 단위 테스트가 적용되는 손으로 작성한 재귀 하강 파서입니다.

```bash
./gradlew testDebugUnitTest   # evaluator tests
./gradlew assembleRelease     # APK in app/build/outputs/apk/release/
```

JDK 17+ 및 Android SDK(플랫폼 35)가 필요합니다.

README 이미지는 두 언어로 생성됩니다(텍스트는 `tools/readme/strings.json`); SVG는 직접 편집되지 않습니다.:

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

Golos Text 및 JetBrains Mono 글꼴은 SIL 오픈 글꼴 라이센스 1.1에 따라 배포됩니다.

</details>
