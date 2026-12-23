# 문제로 (Moonjero)

**강의 PDF나 필기 이미지를 올리면 내 자료로 만든 문제를 풀고 복습할 수 있는 Android 앱입니다.**

예를 들어 강의 자료 한 편으로 쉬운 OX 문제를 푼 뒤, 같은 범위에서 어려운 서술형 문제를 만들 수 있습니다. 이미 추출한 본문을 다시 사용하므로 두 번째 학습에서는 파일 선택과 업로드를 건너뜁니다.

**Kotlin, Jetpack Compose, Coroutines, StateFlow, Hilt**

Android 8.0 이상, Target SDK 36, 앱 버전 1.0.5

[문제 생성 코드](app/src/main/java/studio/daily/moonjero/feature/generate/QuizGenerator.kt) | [학습 기록](app/src/main/java/studio/daily/moonjero/core/datastore) | [단위 테스트](app/src/test/java/studio/daily/moonjero/feature/generate/QuizGeneratorTest.kt) | [빌드 방법](#빌드와-테스트)

## 주요 화면

| 문제 유형 선택 | 객관식 풀이 | 정답과 해설 확인 |
| :---: | :---: | :---: |
| ![PDF를 올리고 객관식을 선택한 화면](docs/screenshots/options.png) | ![자료구조 문제에서 큐를 선택한 화면](docs/screenshots/question.png) | ![정답과 선입선출 원리를 설명하는 화면](docs/screenshots/answer.png) |

Pixel 9 Pro 에뮬레이터에서 예시 파일 정보와 문항을 사용해 캡처했습니다.

## 학습 흐름

![학습 자료 업로드부터 문제 생성과 풀이까지 이어지는 흐름과 저장된 기록으로 복습하는 두 경로](docs/diagrams/learning-flow.svg)

| 사용자가 할 수 있는 일 | Android 구현 |
| --- | --- |
| 학습 자료 업로드 | PDF 페이지 수를 확인하고 이미지 또는 PDF를 서버에 전송 |
| 문제 맞춤 설정 | 객관식, OX, 단답식, 서술형 중 하나를 선택하고 난이도와 최대 문항 수 지정 |
| 풀이와 복습 | 유형에 맞는 답안 입력, 진행 상태 표시, 정답과 해설 확인 |
| 계정 관리 | Google, 카카오, 이메일 로그인, 약관 동의, 회원 탈퇴 |
| 크레딧 관리 | 보상형 광고 시청, 크레딧 구매, 정기 구독 및 구독 변경 |

이 저장소는 Android 클라이언트를 담고 있습니다. 텍스트 추출과 AI 문제 생성은 외부 서버가 수행합니다. 앱은 [파일 전송](app/src/main/java/studio/daily/moonjero/core/network/text/service/TextExtractionApi.kt), [문제 유형별 API 호출](app/src/main/java/studio/daily/moonjero/core/network/quiz/QuizApi.kt), 응답 처리와 학습 기록 관리를 담당합니다.

## 주요 설계 결정

### 1. 복습 목적에 따라 두 종류의 기록을 저장합니다

같은 문제를 다시 풀 때는 원래 문항과 해설이 필요하고, 같은 자료에서 다른 문제를 만들 때는 본문이 필요합니다. 각각의 데이터를 별도로 저장해 필요한 단계부터 학습을 재개하도록 설계했습니다.

| 기록 | 보관하는 데이터 | 다시 학습할 때 생략하는 작업 |
| --- | --- | --- |
| [ExtractionRecord](app/src/main/java/studio/daily/moonjero/core/datastore/model/ExtractionRecord.kt) | 추출 본문, 원본 파일 정보, 추출 시각 | 파일 업로드와 텍스트 추출 |
| [QuizRecord](app/src/main/java/studio/daily/moonjero/core/datastore/model/QuizRecord.kt) | 문제 응답 JSON, 유형, 난이도, 실제 문항 수 | 파일 업로드부터 문제 생성까지 |

[QuizRecordDataStore](app/src/main/java/studio/daily/moonjero/core/datastore/QuizRecordDataStore.kt)는 문제 기록을 기기에 저장하고 Plus와 Pro 회원의 기록은 Firestore에도 저장합니다. 생성 결과를 먼저 화면에 전달하므로 원격 저장을 기다리지 않고 풀이를 시작할 수 있습니다.

### 2. 새 파일과 기존 기록에서 같은 생성 로직을 사용합니다

[새 파일 화면](app/src/main/java/studio/daily/moonjero/feature/generate/viewmodel/QuizGenerateViewModel.kt)과 [기록 화면](app/src/main/java/studio/daily/moonjero/feature/record/viewmodel/RecordQuizGenerateViewModel.kt)에 유형별 API 호출과 저장 코드가 중복되어 있었습니다. 두 화면에서 본문을 얻는 방식만 다르다는 점을 기준으로 역할을 나눴습니다.

- **ViewModel**은 생성 시점의 옵션과 파일 정보를 확정하고, 요청 중에는 추가 생성을 막습니다.
- **[QuizGenerator](app/src/main/java/studio/daily/moonjero/feature/generate/QuizGenerator.kt)**는 난이도를 서버 요청 문구로 변환하고 유형에 맞는 API를 호출합니다. 응답에 포함된 문항을 직접 세어 기록에 반영합니다.
- **[GenerateQuiz](app/src/main/java/studio/daily/moonjero/feature/generate/GenerateQuiz.kt)**는 생성 결과 전달과 기록 저장을 조율합니다. 저장이 실패해도 생성된 문제는 풀 수 있습니다.

예를 들어 최대 5문제를 요청했지만 1문제만 반환되면 학습 기록에는 1문제로 표시됩니다. 이 경우를 단위 테스트로 검증합니다.

### 3. 구매 상품에 따라 결제 후 처리를 구분합니다

[BillingRepository](app/src/main/java/studio/daily/moonjero/core/billing/repository/BillingRepository.kt)에서 크레딧 상품은 재구매할 수 있도록 소비 처리하고, 구독 상품은 구매 승인과 기존 구독 변경을 처리합니다. [HomeViewModel](app/src/main/java/studio/daily/moonjero/feature/home/viewmodel/HomeViewModel.kt)은 업로드 전에 멤버십별 PDF 페이지 한도를 확인합니다.

## 기술 스택과 사용처

| 영역 | 기술 | 사용한 곳 | 대표 코드 |
| --- | --- | --- | --- |
| UI | Kotlin, Jetpack Compose, Material 3 | 문제 생성 옵션과 유형별 풀이 화면 구현 | [코드 보기](app/src/main/java/studio/daily/moonjero/feature/generate/view/QuizGenerateScreen.kt) |
| 화면 이동 | Navigation Compose | 로그인, 홈, 생성, 풀이, 기록 화면의 경로와 백스택 관리 | [코드 보기](app/src/main/java/studio/daily/moonjero/ui/navigation/AppNavHost.kt) |
| 상태 및 비동기 처리 | ViewModel, Coroutines, StateFlow | 파일의 텍스트 추출 요청과 로딩, 성공, 오류 상태 관리 | [코드 보기](app/src/main/java/studio/daily/moonjero/feature/generate/viewmodel/TextExtractionViewModel.kt) |
| 의존성 주입 | Hilt, KSP | API와 Repository를 ViewModel에 주입하고 빌드 시 주입 코드 생성 | [코드 보기](app/src/main/java/studio/daily/moonjero/core/network/di/NetworkModule.kt) |
| 네트워크 | Retrofit, OkHttp | PDF와 이미지 업로드, 문제 생성 API 요청 및 HTTP 클라이언트 구성 | [코드 보기](app/src/main/java/studio/daily/moonjero/core/network/di/NetworkModule.kt) |
| 직렬화 및 로컬 저장 | Gson, Kotlin Serialization, Preferences DataStore | 문제 응답을 Gson으로 JSON 변환하고, 추출 기록과 생성 기록을 Kotlin Serialization을 사용해 기기에 저장 | [코드 보기](app/src/main/java/studio/daily/moonjero/core/datastore) |
| 인증 | Firebase Authentication, Credential Manager, Kakao SDK | 이메일 링크 인증, Google 계정 선택, 카카오 로그인 | [코드 보기](app/src/main/java/studio/daily/moonjero/feature/auth) |
| 원격 데이터 | Cloud Firestore | 사용자 데이터 관리와 Plus 및 Pro 회원의 학습 기록 동기화 | [코드 보기](app/src/main/java/studio/daily/moonjero/core/datastore/repository) |
| 애니메이션 | Lottie Compose | 서버에서 문제를 생성하는 동안 진행 화면 표시 | [코드 보기](app/src/main/java/studio/daily/moonjero/feature/generate/view/component/generating/QuizGeneratingOverlay.kt) |
| 광고 | Google AdMob | 보상형 광고 로드와 시청 완료 콜백 처리 | [코드 보기](app/src/main/java/studio/daily/moonjero/core/admob/AdManager.kt) |
| 결제 | Google Play Billing | 크레딧 상품 구매와 소비 처리, 정기 구독 승인 및 변경 | [코드 보기](app/src/main/java/studio/daily/moonjero/core/billing/repository/BillingRepository.kt) |
| 앱 업데이트 | Google Play In-App Updates | Play 스토어 배포 버전 확인과 앱 내 업데이트 안내 | [코드 보기](app/src/main/java/studio/daily/moonjero/core/update/UpdateManager.kt) |
| 빌드 | Gradle Kotlin DSL | Android SDK, 빌드 유형, 라이브러리 의존성, 릴리스 서명 설정 | [빌드 설정](app/build.gradle.kts) |
| 단위 테스트 | JUnit 4 | 가짜 Repository로 문제 유형별 생성과 실패 후 재시도 검증 | [테스트 코드](app/src/test/java/studio/daily/moonjero/feature/generate/QuizGeneratorTest.kt) |

## 코드 구조

단일 `:app` 모듈에서 화면별 기능은 `feature`, 여러 화면에서 사용하는 데이터 처리와 SDK 연동은 `core`에 배치했습니다.

| 영역 | 사용 기술과 역할 |
| --- | --- |
| [feature](app/src/main/java/studio/daily/moonjero/feature) | Compose 화면, ViewModel, StateFlow 기반 UI 상태 관리 |
| [ui](app/src/main/java/studio/daily/moonjero/ui) | Navigation Compose, 공통 테마 |
| [core/network](app/src/main/java/studio/daily/moonjero/core/network) | Retrofit, OkHttp, API 응답 모델과 Repository |
| [core/datastore](app/src/main/java/studio/daily/moonjero/core/datastore) | DataStore, Kotlin Serialization, Firestore 기록 동기화 |
| [core](app/src/main/java/studio/daily/moonjero/core) | Hilt 의존성 주입, Firebase Auth, AdMob, Google Play Billing |

## 빌드와 테스트

JDK 21과 Android SDK Platform 36에서 검증했습니다. Android Studio에서 프로젝트를 열고 SDK 위치를 설정한 뒤 저장소 루트에서 실행합니다.

```sh
./gradlew :app:testDebugUnitTest :app:assembleDebug
```

[QuizGeneratorTest](app/src/test/java/studio/daily/moonjero/feature/generate/QuizGeneratorTest.kt)는 가짜 Repository를 사용합니다. 실제 서버나 로그인 없이 네 유형의 응답 처리, 난이도 기본값, 미지원 유형 거부, 요청 실패 후 재시도를 검증합니다.

### 외부 서비스 설정

- 로그인 연동에는 루트 `local.properties`의 `KAKAO_NATIVE_APP_KEY`, `FIREBASE_CLIENT_ID`와 해당 앱에 맞는 Firebase 설정이 필요합니다.
- 실제 문제 생성에는 백엔드 접속이 필요합니다. 결제와 광고는 각 서비스의 테스트 계정 및 상품 설정으로 확인합니다.
- 릴리스 서명에는 `MOONJERO_STORE_FILE`, `MOONJERO_STORE_PASSWORD`, `MOONJERO_KEY_ALIAS`, `MOONJERO_KEY_PASSWORD`를 환경 변수 또는 `local.properties`로 제공합니다. 환경 변수가 우선하며 키스토어 경로를 생략하면 릴리스는 서명되지 않습니다. 디버그 빌드에는 릴리스 키가 필요하지 않습니다.
