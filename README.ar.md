# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

مكتبة JavaScript خفيفة الوزن والمرونة لإنشاء استبيانات تفاعلية مع أنواع الأسئلة المتعددة ، وأوضاع التعليقات قابلة للتكوين ، وتوليد واجهة المستخدم المدمجة.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

(![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png))

<a id="features"></a>
## الخصائص

- **أنواع الأسئلة المتعددة:** اختيار (اختيار واحد) ، اختيار متعدد، true/false (أو `boolean`() إدخال النص، وإدخال الأرقام
- **ثلاثة طرق للردود: **
  - **Standard** - عرض جميع التعليقات عند إكمال السؤال، مع مراجعة الإجابة لكل سؤال
  - **فجأة** - إظهار ردود الفعل بعد كل سؤال، ثم استمر في **استمر** خطوة
  - **Retry** - اسمح للمستخدمين بإعادة محاولة الإجابات غير الصحيحة حتى يحصلوا عليها بشكل صحيح
- **توقيت متكامل:** التوقيت الاختياري للتراجع مع إنهاء السؤال تلقائيًا ؛ يتم رفض تقديمات بعد الموعد النهائي
- **:سيطرة الملاحة:** قابل للتثبيت back/previous الملاحة والمسألة القفز ؛ يتم الحفاظ على المسودات غير المرسلة عند الملاحة إلى الوراء
- **Aتولد واجهة المستخدم الآلي:** يخلق واجهات الأسئلة الكاملة من سمات البيانات البسيطة
- **Fallback Controls:** يولد تلقائيًا كل جهاز تحكم مفقود بشكل مستقل (القادم ، السابق ، القفز) بحيث يكون لكل تشكيل مسار إكمال
- **Flexible Integration:** يعمل مع هيكلات HTML الحالية أو يولد كل شيء تلقائيا
- **طراز حديث:** CSS نظيف ومستجيب مع فئات قابلة للتخصيص
- **تصحيح الإجابة الذكية:** النص غير الحساس للقضية يتناسب مع كلا الجانبين محطم، مقارنة رقمي صارمة، الأصلية `true`/`false` الإجابات ، والمسطح الإجابة لمتعددة اختيار
- **نتائج شاملة:** تسجيلات مفصلة مع حساب النسبة المئوية، تتبع سبب الانتهاء، ومراجعة الإجابة في نهاية السؤال
- **السؤال دورة الحياة:** `reset()` لإعادة الاختبار؛ `destroy()` يعيد علامة الملف الأصلية بحيث يمكن إعادة تشغيل الحاوية
- **CSP متوافق:** لا معالجين للحوادث المحمولة - يعملون تحت سياسة أمن المحتوى (لاحظة: يتم تقديم بيانات السؤال كنص بسيط ، مما يتجنب أيضًا انتهاكات أنواع الثقة)
- ** قابل الوصول من قبل الافتراضي:** علامات وشرائح المجموعة للمدخلات التي يتم إنشاؤها ، والمناطق الحية للردود والنتائج ، والتركيز على تغييرات الأسئلة

<a id="quick-start"></a>
## بداية سريعة

1. **إدراج الملفات:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **إنشاء اختبار أدنى:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

تقوم المكتبة بالتبني تلقائيًا عند تحميل الصفحة وتولد جميع عناصر واجهة المستخدم اللازمة.

<a id="installation--build"></a>
## التثبيت والبناء

<a id="using-cdn-quickest-start"></a>
### استخدام CDN (البدء السريع)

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

وضع نسخة ملموسة في صفحات الإنتاج بحيث لا تتلقى الصفحات المنشورة
نسخة مختلفة دون إصدار طلب.

**مختلفة CDN:**

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### البناء المحلي

```bash
npm install
npm run build
npm test
```

يخرج جميع الملفات الأربعة إلى `dist/`:
- `swq.js` / `swq.css` -- غير مصغرة مع خرائط المصدر (التطوير)
- `swq.min.js` / `swq.min.css` -- مصغرة (إنتاج)

<a id="quiz-configuration"></a>
## تكوين السؤال

إعداد سلوك السؤال باستخدام صفات البيانات على الحاوية الرئيسية:

| سمة                | القيم                           | الافتراضي    | وصف                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | مطلوب   | علامات على حاوية الاختبار            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | متى يجب عرض التعليقات               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | تمكين التنقل في الأسئلة السابقة |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | أسمحوا بتفريغ الأسئلة            |
| `data-swq-timer`         | رقم (الثواني)                 | `0`        | الحد الزمني للمسابقة (0 = لا يوجد توقيت)      |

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
## أنواع الأسئلة

<a id="1-multiple-choice-single-answer"></a>
### 1. خيارات متعددة (جواب واحد)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. خيارات متعددة (ردود متعددة)

الجواب يمكن أن يكون منفصلًا عن الكمّة أو صف JSON:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

<a id="3-truefalse"></a>
### 3. (True/False)

استخدم `true/false` أو الاسم الزائف `boolean`:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. إدخال النص (غير حساس للقضية)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. إدخال الأرقام

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## أساليب التعليقات الموضحة

<a id="standard-mode-default"></a>
### الوضع القياسي (الديفالتي)

- لا يوجد ردود فعل أثناء الاختبار
- جميع النتائج المعروضة عند الانتهاء، بما في ذلك مراجعة الإجابة لكل سؤال (إجابتك، الإجابة الصحيحة، تم تخطي)
- الأسئلة التي تمت علامتها بـ correct/incorrect في النهاية

<a id="drafts-and-submitted-answers"></a>
### المخططات والإجابات المقدمة

يتم حفظ الإجابات المكتوبة أو المختارة على أنها مسودات عند التنقل إلى الوراء ، و هي
منفصلة عن الإجابات المقدمة حتى يتم تقديم السؤال. لقد قفزت
السؤال لا يجيب

<a id="security-boundary"></a>
### الحدود الأمنية

هذا هو محرك استبيانات جانب العميل: الإجابات الصحيحة وحالة تسجيل
مرئية في المتصفح هذا جيد للتعلم العادي وتقييم الذات.
إذا كانت النتائج تحدد الشهادات، والمدفوعات، والوصول، أو الاختبار المعتمد
النتائج، وتقديم الأسئلة، وتنفيذ المواعيد النهائية، والدرجة على الخادم؛
ثقة في النتيجة التي أبلغ عنها العميل

<a id="immediate-mode"></a>
### الوضع الفوري

- ردود الفعل التي تظهر بعد تقديم كل إجابة
- يُصبح الزر الأساسي **Continue** ؛ يظهر السؤال التالي فقط بعد النقر عليه
- إعاقة المدخلات بعد الإجابة

<a id="retry-mode"></a>
### وضع التجربة

- ردود الفعل التي تظهر فوراً
- الإجابات الخاطئة يمكن أن تجرب مرة أخرى
- يجب أن تحصل على الإجابة الصحيحة للمضي قدما

<a id="custom-ui-elements"></a>
## عناصر واجهة المستخدم المخصصة

SWQ تولد كل التحكم المفقود بشكل مستقل ، لذلك أي مجموعة فرعية من المخصصات
التحكمات تبقي مسار الانتهاء:

- إذا كانت `Next` مفقودة، فإنه يتم توليدها دائما.
- إذا كانت `Previous` مفقودة ووضع `data-swq-allow-back`، يتم إنشاؤها.
- إذا كانت `Skip` مفقودة ووضع `data-swq-allow-skip`، يتم إنشاؤها.
- أزرار التحقق من الإجابة المخصصة تتحقق من الجواب الحالي دون تقدم.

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

التحكمات التي تم إنشاؤها تستخدم `type="button"`، لذلك يمكن دمج اختبار داخل
النموذج دون انقرات الملاحة بإرسال النموذغ. استخدم نفس النوع
التحكمات المخصصة.

<a id="javascript-api"></a>
## API جاوا سكريبت

<a id="programmatic-initialization"></a>
### التشغيل البرمجي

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
### الأسئلة البرامجية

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

أسئلة غير صالحة (غيب id/text/type/answer، نوع مجهول، هويات مزدوجة)
يتم تخطي مع تحذير الاشتراكية؛ اختبار بدون أسئلة صالحة يظهر
رسالة خطأ بدلاً من الفشل

<a id="instance-methods"></a>
### طرق الحالة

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
### ردات المكالمة

| إعادة الاتصال           | المعايير          | وصف                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | اتصل عندما يبدأ الإختبار      |
| `onQuestionChange` | `question`, `index` | اتصل عندما يتغير السؤال |
| `onComplete`       | `results`           | اتصل عندما ينتهي السؤال        |

النتائج بنية الأشياء:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## التصميم والتخصيص

<a id="key-css-classes"></a>
### فصول CSS الرئيسية

| الفئة                    | وصف                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | حاوية اختياريّة لتصميم المجال |
| `.swq-question`          | حاوية أسئلة فردية      |
| `.swq-question-text`     | طراز النص الأسئلة              |
| `.swq-options-container` | حاوية لخيارات الإجابة       |
| `.swq-option`            | الخيار الفردي (radio/checkbox) |
| `.swq-input`             | Text/number حقل المدخلات           |
| `.swq-feedback`          | منطقة رسائل التعليق              |
| `.swq-correct`           | تطبق على الإجابات الصحيحة         |
| `.swq-incorrect`         | تطبق على الإجابات غير الصحيحة       |
| `.swq-active`            | سؤال مرئي حالياً         |
| `.swq-hidden`            | يخفي عنصر (`display: none`) |
| `.swq-controls-default`  | حاوية الزر الافتراضي           |
| `.swq-results-default`   | إظهار النتائج الافتراضية            |
| `.swq-result-summary`    | بطاقة ملخصة النتائج               |

<a id="custom-styling-example"></a>
### نموذج التصميم المخصص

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
## الإجابة منطق التحقق

| النوع            | التصديق                                              |
| --------------- | ------------------------------------------------------- |
| **الخيار**      | التطابق الدقيق في السلسلة على القيمة المحددة                    |
| **true/false**  | المقابلة غير الحساسة للقضية (`"True"`, `"true"`, `true`, `1` هي معادلة) |
| **boolean**     | الاسم الأدنى `true/false`؛ اللغة البولية الأصلية مقبولة        |
| **الاختيار المتعدد** | مقارنة مستقلة عن الترتيب ؛ يمكن أن تكون الإجابات صف JSON ، صف محلي ، أو منفصلة عن العنصر التقاطعي ؛ يتم قطع الجانبين |
| **النص**        | المقابلة غير الحساسة للقضية؛ المساحة البيضاء المحوّلة **كلاهما** الإجابات المقدمة والمتوقعة |
| **number**      | المقارنة الرقمية الصارمة (`"10"` = `"10.0"` = `10`القيم المخطئة مثل: `"10abc"` لا تتطابق أبداً) `0` هو إجابة صحيحة |

الأسئلة التي لم تجيب عليها لا يمكن أبداً أن تكون صحيحة

<a id="examples"></a>
## أمثلة

تحقق من دليل `examples/` للحصول على تنفيذات كاملة:

| الملف | الوضع | الميزات التي تم عرضها |
| ---- | ---- | ------------------ |
| `minimal.html` | إعادة المحاولة + التوقيت | الحد الأدنى من الإعداد، واجهة التشغيل المولد تلقائيًا |
| `custom-ui.html` | حاول مرة أخرى | جميع أنواع الأسئلة، CSS Tailwind، أزرار مخصصة |
| `timed-quiz.html` | القياسية + التوقيت | ضغط العد الاحتياطي، يُسمح بالقفز |
| `js-api.html` | فجأة | API JavaScript كاملة، دعوات للحدث، سجل الحدث المباشر، `boolean` النوع، الجوابات من صف JSON |
| `education-quiz.html` | القياسية + التوقيت | محاكاة الامتحان (لا) back/skip), أسئلة SPM Sejarah |
| `food-culture.html` | إعادة المحاولة + العودة + القفز | `reset()` و `destroy()` التجربة `boolean` النموذج، الطراز المخصص |

<a id="browser-support"></a>
## دعم المتصفح

| المتصفح | الدعم |
| ------- | ------- |
| كروم / حافة | الإصدارات الرئيسية الأخيرة |
| فايرفوكس | الإصدارات الرئيسية الأخيرة |
| سفاري | آخر إصدارين رئيسيان (macOS و iOS) |

لا يتم نقل الحزمة إلى ES5؛ إذا كنت بحاجة لدعم متصفحات سابقة،
إضافة خط الأنابيب الخاص بك. إنشاء الأدوات يتطلب Node.js 18 أو
أحدث (حقل `engines` في `package.json`).

بالنسبة لمستهلكي TypeScript، يتم إرسال إعلانات النوع على `types/swq.d.ts`:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

المكتبة متصفح فقط: استيراد إدخال npm في Node/SSR دون DOM
لن يتم تشغيلها تلقائيًا (تم الحفاظ على مرجع DOM) ، ولكن `SWQ.init` يتطلب
حقيقية `document`. تعامل استخدام المتصفح كعقد مدعوم.

<a id="license"></a>
## الترخيص

ترخيص MIT - انظر ملف الترخيص للتفاصيل.

<a id="contributing"></a>
## المساهمة

المساهمات مرحب بها رجاءً لا تتردد في تقديم طلب السحب
