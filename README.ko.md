# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

다양한 질문 유형, 구성 가능한 피드백 모드 및 내장된 UI 생성으로 인터랙티브 퀴즈를 만드는 가볍고 유연한 자바스크립트 라이브러리

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## 특징

- **여러 가지 질문 종류:** 선택 ( 단일 선택), 복수 선택, true/false (또는 `boolean`), 텍스트 입력 및 숫자 입력
- ** 세 가지 피드백 모드: **
  - **Standard** - 퀴즈 완료 시 모든 피드백을 표시하고, 각 질문에 대한 답변 검토
  - **즉시** - 각 질문 후 피드백을 보여주세요 **계속** 단계
  - **Retry** - 사용자가 올바른 답을 얻을 때까지 잘못된 답변을 다시 시도하도록 허용합니다
- **부설된 타이머:** 자동 퀴즈 종료와 함께 선택적 카운트다운 타이머
- **Navigation Controls:** 설정 가능한 back/previous 탐색 및 질문 점프; 전송되지 않은 초안은 돌아가는 동안 보존됩니다
- **A자동 UI 생성:** 간단한 데이터 속성에서 완전한 질문 인터페이스를 만듭니다
- **Fallback 컨트롤:** 자동으로 결실된 모든 컨트롤을 독립적으로 생성합니다 (Next, Previous, Skip) 그래서 모든 구성은 완료 경로를 가지고 있습니다
- **Flexible Integration:** 기존 HTML 구조와 작동하거나 모든 것을 자동으로 생성합니다
- **Modern Styling:** 사용자 정의 가능한 클래스와 함께 깨끗한 반응형 CSS
- **지능형 응답 검증:** 케이스에 민감하지 않은 텍스트와 양쪽 모두 잘 trimmed, 엄격한 수치 비교, 네이티브 `true`/`false` 답, 그리고 여러 개의 선택에 대한 배열 답변
- ** 종합 성과:** 점수율 계산, 완료 이유 추적 및 질의 끝에 답변 검토와 함께 상세한 점수
- **퀴즈 생명주기:** `reset()` 다시 퀴즈를 치러야 합니다. `destroy()` 컨테이너가 다시 시작될 수 있도록 원래 마크업을 복원합니다
- **CSP 호환성:** 인라인 이벤트 처리 장치가 없습니다 - 콘텐츠 보안 정책에 따라 작동합니다.
- ** 기본으로 액세스 할 수 있습니다:** 생성된 입력에 대한 레이블 및 그룹 의미학, 피드백과 결과를위한 라이브 지역 및 질문 변경에 초점을 맞추기

<a id="quick-start"></a>
## 빠른 시작

1. ** 파일:**를 포함합니다

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. ** 최소 퀴즈를 생성:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

라이브러리는 자동으로 페이지 로드를 초기화하고 필요한 모든 UI 요소를 생성합니다.

<a id="installation--build"></a>
## 설치 및 구축

<a id="using-cdn-quickest-start"></a>
### CDN (최고 빠른 시작) 를 사용

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Quiz</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/senangwebs-quiz@1.0.3/dist/swq.min.css">
</head>
<body>
    <div data-swq-quiz data-swq-feedback-mode="immediate" data-swq-timer="120">
        <div data-swq-question-id="q1">
            <p>What is the capital of France?</p>
            <div data-swq-type="text" data-swq-answer="Paris"></div>
        </div>

        <div data-swq-question-id="q2">
            <p>Which planet is known as the Red Planet?</p>
            <div data-swq-type="choice"
                 data-swq-answer="Mars"
                 data-swq-options='["Earth", "Mars", "Jupiter", "Venus"]'></div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
</body>
</html>
```

제작 페이지에 콘크리트 버전을 꽂아넣기 때문에 배포된 페이지는
다른 버전은 신청서를 제출하지 않고 있습니다.

** 대체 CDN:**

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### 지역 건물

```bash
npm install
npm run build
npm test
```

`dist/`에 네 개의 파일을 모두 출력합니다:
- `swq.js` / `swq.css` -- 소스 지도와 미니화되지 않은 (개발)
- `swq.min.js` / `swq.min.css` -- 미니화 (생산)

<a id="quiz-configuration"></a>
## 퀴즈 구성

주요 컨테이너에 있는 데이터 속성을 사용하여 퀴즈 행동을 구성합니다.

| 속성                | 가치                           | 기본 설정    | 설명                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | 필요성   | 퀴즈 컨테이너를 표시            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | 피드백을 언제 보여야 하는가               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | 이전 질문 탐색을 활성화 |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | 질문 을 넘기도록 허용 하십시오            |
| `data-swq-timer`         | 수 (초)                 | `0`        | 퀴즈 시간 제한 (0 = 타이머가 없습니다)      |

```html
<div data-swq-quiz
     data-swq-feedback-mode="retry"
     data-swq-allow-back="true"
     data-swq-allow-skip="true"
     data-swq-timer="300">
    <!-- Questions here -->
</div>
```

<a id="question-types"></a>
## 질문 종류

<a id="1-multiple-choice-single-answer"></a>
### 1. 여러 가지 선택 (하나의 대답)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. 다중 선택 (다중 답변)

답은 komma-separated 또는 JSON 배열이 될 수 있습니다:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

`true/false` 또는 `boolean` 의 별명을 사용:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. 본문 입력 (사건에 민감하지 않은 것)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. 번호 입력

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## 피드백 모드 설명

<a id="standard-mode-default"></a>
### 표준 모드 (장전)

- 퀴즈 기간 동안 피드백이 보이지 않았습니다.
- 질문별 답변 검토를 포함하여 완료 시 표시된 모든 결과는 (당신의 답, 올바른 답, 생략)
- 마지막에 correct/incorrect로 표시된 질문

<a id="drafts-and-submitted-answers"></a>
### 초안 과 제출 된 답변

입력하거나 선택된 답변은 다시 이동할 때 드래프트로 저장되며,
질문 제출될 때까지 제출된 답변에서 분리됩니다. 튀어나온
질문 기록은 답이 없습니다.

<a id="security-boundary"></a>
### 안전 경계

이것은 클라이언트 측 퀴즈 엔진입니다.
브라우저에서 볼 수 있습니다. 즉, 우연한 학습과 자기 평가를 하는 데는 좋습니다.
그 결과로 인증서, 결제, 접근 또는 자격 시험이 결정되는 경우
결과, 질문을 전달, 임기를 집행하고 서버에서 평가를 받습니다.
클라이언트가 보고한 점수를 신뢰합니다.

<a id="immediate-mode"></a>
### 즉각적인 모드

- 각 답변 제출 후 표시된 피드백
- 기본 버튼은 **ZContinue**이 됩니다. 다음 질문은 클릭한 후에 나타납니다.
- 응답 후 입력값이 비활성화

<a id="retry-mode"></a>
### 재시험 모드

- 즉각적인 피드백
- 잘못된 답변을 다시 시도할 수 있습니다.
- 계속하기 위해 올바른 답을 얻어야 합니다

<a id="custom-ui-elements"></a>
## 사용자 정의 UI 요소

SWQ는 각각의 실종 컨트롤을 독립적으로 생성하므로 사용자 정의의 모든 하위 집합
컨트롤은 완료 경로를 유지합니다:

- `Next`가 없어지면 항상 생성됩니다.
- `Previous`가 없어지고 `data-swq-allow-back`이 설정되면 생성됩니다.
- `Skip`가 없어지고 `data-swq-allow-skip`이 설정되면 생성됩니다.
- 사용자 지정 체크 응답 버튼은 진행 없이 현재 답변을 확인합니다.

```html
<div data-swq-quiz>
    <!-- Custom timer display -->
    <div data-swq-timer class="my-timer">5:00</div>

    <!-- Questions here -->

    <!-- Custom controls -->
    <button type="button" data-swq-previous>Back</button>
    <button type="button" data-swq-check-answer>Submit</button>
    <button type="button" data-swq-skip-question>Skip</button>
    <button type="button" data-swq-next>Next</button>

    <!-- Custom results container (hidden by default via .swq-hidden) -->
    <div data-swq-results class="my-results"></div>
</div>
```

생성된 컨트롤은 `type="button"`를 사용하므로
양식을 제출할 때 탐색 클릭 없이 양식을 제출합니다. 같은 타입을 사용해서
사용자 지정 제어

<a id="javascript-api"></a>
## 자바스크립트 API

<a id="programmatic-initialization"></a>
### 프로그램 초기화

```javascript
// Basic initialization (auto-finds [data-swq-quiz] elements)
// Returns array of newly created instances (elements already initialized are skipped)
var quizzes = SWQ.init('[data-swq-quiz]');

// With custom options; callbacks must be nested under settings
var quiz = SWQ.init('#my-quiz', {
    settings: {
        feedbackMode: 'immediate',
        allowBack: true,
        timer: 180,
        onStart: function() {
            console.log('Quiz started!');
        },
        onQuestionChange: function(question, index) {
            console.log('Question ' + (index + 1) + ': ' + question.text);
        },
        onComplete: function(results) {
            console.log('Score: ' + results.score + '/' + results.total + ' (' + results.percentage + '%)');
        }
    }
})[0];
```

<a id="programmatic-questions"></a>
### 프로그램 의 질문

```javascript
var quiz = SWQ.init('#container', {
    questions: [
        {
            id: 'q1',        // required, must be unique
            text: 'What is 2+2?', // required, rendered as plain text (no HTML)
            type: 'choice',  // choice | select-multiple | true/false | boolean | text | number
            answer: '4',
            options: ['2', '3', '4', '5']
        },
        {
            id: 'q2',
            text: 'Enter your name:',
            type: 'text',
            answer: 'Expected Answer'
        },
        {
            id: 'q3',
            text: 'Select all capitals:',
            type: 'select-multiple',
            answer: ['Paris', 'Tokyo'],   // arrays are preserved (commas inside options are safe)
            options: ['Paris', 'Tokyo', 'London']
        },
        {
            id: 'q4',
            text: 'The sky is blue.',
            type: 'boolean',
            answer: true                  // native booleans are accepted
        },
        {
            id: 'q5',
            text: 'How many?',
            type: 'number',
            answer: 0                     // zero is a valid answer
        }
    ]
})[0];
```

유효하지 않은 질문 (id/text/type/answer, 알려지지 않은 타입, 복제 아이디)
콘솔 경고와 함께 건너뛰고 있습니다. 유효한 질문이 없는 퀴즈는
오류 메시지가 실패하는 대신

<a id="instance-methods"></a>
### 실례 방법

```javascript
// Access a quiz instance
var quiz = document.querySelector('#my-quiz').swq;

// Reset and retake the quiz
quiz.reset();

// Clean up: remove listeners, clear timer, and restore the original markup.
// The container can then be reinitialized with SWQ.init().
quiz.destroy();
```

<a id="event-callbacks"></a>
### 이벤트 호출

| 복귀 전화           | 매개 변수          | 설명                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | 퀴즈가 시작될 때 호출      |
| `onQuestionChange` | `question`, `index` | 질문 변경 때 호출 |
| `onComplete`       | `results`           | 퀴즈가 끝나면 호출        |

결과 객체 구조:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## 스타일링 및 사용자 정의

<a id="key-css-classes"></a>
### 핵심 CSS 클래스

| 클래스                    | 설명                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | 선택적 인 포지션 스타일링 컨테이너 |
| `.swq-question`          | 개별 질문 컨테이너      |
| `.swq-question-text`     | 질문 텍스트 스타일링              |
| `.swq-options-container` | 답변 옵션 컨테이너       |
| `.swq-option`            | 개별 옵션 (radio/checkbox) |
| `.swq-input`             | Text/number 입력 필드           |
| `.swq-feedback`          | 피드백 메시지 영역              |
| `.swq-correct`           | 올바른 답변에 적용         |
| `.swq-incorrect`         | 잘못된 답변에 적용       |
| `.swq-active`            | 현재 보이는 질문         |
| `.swq-hidden`            | 요소를 숨기는 (`display: none`) |
| `.swq-controls-default`  | 기본 버튼 컨테이너           |
| `.swq-results-default`   | 기본 결과 표시            |
| `.swq-result-summary`    | 결과 요약 카드               |

<a id="custom-styling-example"></a>
### 사용자 정의 스타일링 예제

```css
.swq-question {
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    padding: 24px;
    margin-bottom: 20px;
}

.swq-option:hover {
    background-color: #f7fafc;
    border-color: #4299e1;
}

.swq-correct {
    border-color: #48bb78;
    background-color: #f0fff4;
}

.swq-incorrect {
    border-color: #f56565;
    background-color: #fff5f5;
}
```

<a id="answer-validation-logic"></a>
## 답변 검증 논리

| 종류            | 유효성                                              |
| --------------- | ------------------------------------------------------- |
| **선택**      | 선택된 값에 정확한 문자열 일치                    |
| **true/false**  | 사건에 대한 민감한 일치 (`"True"`, `"true"`, `true`, `1` 동등하다) |
| **boolean**     | 별명: `true/false`; 본래의 booleans가 받아들여졌습니다.        |
| **선택형 복수** | 순서 독립적인 비교; 답은 JSON 배열, 네이티브 배열 또는 komma-분립이 될 수 있습니다. 양쪽 모두 단축됩니다 |
| **텍스트**        | 케이스에 민감하지 않은 일치; 흰색 공간 **둘 다** 제출된 답변과 예상된 답변 |
| **number**      | 엄격한 수학적 비교 (`"10"` = `"10.0"` = `10`; 예를 들어 `"10abc"` 결코 일치하지 않습니다.) `0` 유효한 답입니다. |

답이 없는 질문들은 결코 올바르게 표시될 수 없습니다.

<a id="examples"></a>
## 예제

완전한 구현을 위해 `examples/` 디렉토리를 확인하십시오.

| 파일 | 모드 | 특징 들 이 보여진다 |
| ---- | ---- | ------------------ |
| `minimal.html` | 다시 시도 + 타이머 | 최소한의 설정, 자동 생성 UI |
| `custom-ui.html` | 다시 시도해 보세요 | 모든 질문 유형, Tailwind CSS, 사용자 지정 버튼 |
| `timed-quiz.html` | 표준 + 타이머 | 카운트다운 압력, 점프 허용, 말레이시아 트리비아 |
| `js-api.html` | 즉시 | 전체 자바스크립트 API, 이벤트 콜백, 라이브 이벤트 로그, `boolean` 타입, JSON 배열 응답 |
| `education-quiz.html` | 표준 + 타이머 | 시험 시뮬레이션 (아니) back/skip), SPM 역사 질문 |
| `food-culture.html` | 다시 시도 + 뒤로 + 건너뛰기 | `reset()` &amp; `destroy()` 데모, `boolean` 종류, 맞춤형 스타일 |

<a id="browser-support"></a>
## 브라우저 지원

| 브라우저 | 지원 |
| ------- | ------- |
| 크롬 / 엣지 | 마지막 2개의 주요 버전 |
| 파이어폭스 | 마지막 2개의 주요 버전 |
| 사파리 | 마지막 2 개의 주요 버전 (macOS 및 iOS) |

이 패키지는 ES5에 전송되지 않습니다. legacy 브라우저를 지원해야 한다면,
자신의 복합유통 파이프라인을 추가하십시오. 툴링을 구축하려면 Node.js 18 또는
새로운 (`engines` 필드 `package.json`).

타입스크립트 소비자를 위해, 타입 선언은 `types/swq.d.ts`로 배송됩니다:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

라이브러리는 브라우저에서만 사용할 수 있습니다: DOM 없이 Node/SSR에서 npm 항목을 수입합니다
자동 초기화되지 않습니다 (DOM 참조는 보호됩니다), 그러나 `SWQ.init`
진짜 `document` 브라우저 사용은 지원된 계약으로 간주합니다.

<a id="license"></a>
## 라이센스

MIT 라이선스 - 자세한 내용은 LICENSE 파일을 참조하십시오.

<a id="contributing"></a>
## 공헌

기증은 환영합니다! 당첨 신청서를 제출할 수 있습니다.
