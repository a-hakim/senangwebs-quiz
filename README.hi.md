# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

कई प्रकार के प्रश्नों, कॉन्फ़िगर करने योग्य प्रतिक्रिया मोड और अंतर्निहित UI पीढ़ी के साथ इंटरैक्टिव क्विज़ बनाने के लिए एक हल्का, लचीला जावास्क्रिप्ट लाइब्रेरी।

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## विशेषताएं

- **कई प्रकार के प्रश्न:** विकल्प (एक चयन), बहु चयन, true/false (या `boolean`), पाठ इनपुट, और संख्या इनपुट
- **तीन प्रतिक्रिया मोडः**
  - **Standard** - प्रश्नोत्तरी पूरा होने पर सभी प्रतिक्रियाओं को प्रति प्रश्न उत्तर समीक्षा के साथ दिखाएं
  - **तत्काल** - प्रत्येक प्रश्न के बाद प्रतिक्रिया दिखाएं, फिर स्पष्ट रूप से **जारी रखें** कदम
  - **Retry** - उपयोगकर्ताओं को गलत उत्तरों की पुनः कोशिश करने की अनुमति दें जब तक कि वे उन्हें सही नहीं करते
- **इनबिल्ट टाइमर:** स्वचालित क्विज़ समाप्ति के साथ वैकल्पिक उलटा गिनती टाइमर; समय सीमा के बाद प्रस्तुतियां अस्वीकार कर दी जाती हैं
- **Navigation Controls:** कॉन्फ़िगर करने योग्य back/previous नेविगेशन और प्रश्न छोड़ना; वापस नेविगेट करते समय अप्रकाशित मसौदा संरक्षित किया जाता है
- **A स्वचालित UI पीढ़ी:** सरल डेटा गुणों से पूर्ण प्रश्न इंटरफ़ेस बनाता है
- **Fallback Controls:** स्वचालित रूप से प्रत्येक गायब नियंत्रण को स्वतंत्र रूप से उत्पन्न करता है (अगला, पिछला, छोड़ें) ताकि प्रत्येक विन्यास में एक पूर्ण पथ हो
- **Flexible Integration:** मौजूदा HTML संरचनाओं के साथ काम करता है या स्वचालित रूप से सब कुछ उत्पन्न करता है
- **Modern Styling:** अनुकूलन योग्य कक्षाओं के साथ स्वच्छ, संवेदनशील CSS
- **स्मार्ट उत्तर सत्यापनः** केस-असंवेदनशील पाठ दोनों पक्षों के साथ कटौती, सख्त संख्यात्मक तुलना, देशी `true`/`false` उत्तर, और बहु चयन के लिए सरणी उत्तर
- **व्यापक परिणाम:** प्रतिशत गणना, समापन कारणों का पालन और प्रश्नोत्तरी के अंत में उत्तर समीक्षा के साथ विस्तृत स्कोरिंग
- **क्विज़ जीवन चक्र:** `reset()` एक प्रश्नोत्तरी फिर से करने के लिए; `destroy()` मूल मार्कअप को बहाल करता है ताकि कंटेनर को फिर से आरंभ किया जा सके
- **CSP संगतः** कोई इनलाइन घटना संभालकर्ता नहीं - सामग्री सुरक्षा नीति के तहत काम करता है (नोटः प्रश्न डेटा सादे पाठ के रूप में प्रस्तुत किया जाता है, जो विश्वसनीय प्रकार उल्लंघन से भी बचाता है)
- ** डिफ़ॉल्ट रूप से सुलभः** उत्पन्न इनपुट के लिए लेबल और समूह अर्थशास्त्र, प्रतिक्रिया और परिणामों के लिए लाइव क्षेत्र, और प्रश्न परिवर्तन पर ध्यान केंद्रित किया गया

<a id="quick-start"></a>
## शीघ्र प्रारंभ

1. ** फ़ाइलों को शामिल करें:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **एक न्यूनतम प्रश्नोत्तरी बनाएं:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

पुस्तकालय स्वचालित रूप से पृष्ठ लोड पर प्रारंभ करता है और सभी आवश्यक UI तत्व उत्पन्न करता है।

<a id="installation--build"></a>
## स्थापना और निर्माण

<a id="using-cdn-quickest-start"></a>
### सीडीएन का उपयोग करना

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

उत्पादन पृष्ठों में एक कंक्रीट संस्करण पिन ताकि तैनात पृष्ठों कभी भी एक
बिना आवेदन की रिलीज़ के अलग संस्करण।

** वैकल्पिक सीडीएनः**

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### स्थानीय निर्माण

```bash
npm install
npm run build
npm test
```

`dist/` में सभी चार फ़ाइलों को आउटपुट करता हैः
- `swq.js` / `swq.css` -- स्रोत मानचित्रों के साथ अपूर्ण (विकास)
- `swq.min.js` / `swq.min.css` -- लघुकृत (उत्पादन)

<a id="quiz-configuration"></a>
## क्विज़ कॉन्फ़िगरेशन

मुख्य कंटेनर पर डेटा गुणों का उपयोग करके क्विज़ व्यवहार को कॉन्फ़िगर करेंः

| विशेषता                | मूल्य                           | डिफ़ॉल्ट    | विवरण                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | आवश्यक   | प्रश्नोत्तरी कंटेनर को चिह्नित करें            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | प्रतिक्रिया कब दिखाना है               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | पिछले प्रश्न नेविगेशन सक्षम करें |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | प्रश्नों को छोड़ने की अनुमति दें            |
| `data-swq-timer`         | संख्या (सेकंड)                 | `0`        | क्विज़ समय सीमा (0 = कोई टाइमर नहीं)      |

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
## प्रश्न प्रकार

<a id="1-multiple-choice-single-answer"></a>
### 1. कई विकल्प (एक ही उत्तर)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. बहुविकल्प (बहुविकल्प)

उत्तर अल्पविराम-पृथक या JSON सरणी हो सकता हैः

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

`true/false` या `boolean` उपनाम का उपयोग करेंः

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. टेक्स्ट इनपुट (केस-इनसेन्सिटिव)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. संख्या इनपुट

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## प्रतिक्रिया मोड समझाया गया

<a id="standard-mode-default"></a>
### मानक मोड (पूर्वनिर्धारित)

- क्विज़ के दौरान कोई प्रतिक्रिया नहीं दिखाई गई
- प्रति प्रश्न उत्तर समीक्षा सहित पूरा होने पर प्रदर्शित सभी परिणाम (आपका उत्तर, सही उत्तर, छोड़ दिया गया)
- अंत में correct/incorrect के रूप में चिह्नित प्रश्न

<a id="drafts-and-submitted-answers"></a>
### प्रारूप और प्रस्तुत उत्तर

टाइप या चयनित उत्तरों के रूप में मसौदा जब आप नेविगेट वापस रखा जाता है, और हैं
प्रश्न प्रस्तुत होने तक प्रस्तुत उत्तरों से अलग रहें। एक छोड़ दिया
कोई जवाब नहीं है।

<a id="security-boundary"></a>
### सुरक्षा सीमा

यह एक क्लाइंट-साइड क्विज़ इंजन हैः सही उत्तर और स्कोरिंग स्थिति
ब्राउज़र में दिखाई देता है। यह आकस्मिक सीखने और आत्म-मूल्यांकन के लिए अच्छा है।
यदि परिणाम प्रमाण पत्र, भुगतान, प्रवेश या प्राधिकृत परीक्षा का निर्धारण करते हैं
परिणाम, प्रश्न प्रस्तुत करें, समय सीमा लागू करें, और सर्वर पर ग्रेड; कभी नहीं
ग्राहक द्वारा रिपोर्ट किए गए स्कोर पर भरोसा करें।

<a id="immediate-mode"></a>
### तत्काल मोड

- प्रत्येक उत्तर प्रस्तुत करने के बाद दिखाई देने वाली प्रतिक्रिया
- प्राथमिक बटन **Continue** बन जाता है; अगला प्रश्न क्लिक करने के बाद ही दिखाई देता है
- उत्तर देने के बाद इनपुट अक्षम

<a id="retry-mode"></a>
### पुनः प्रयास मोड

- तत्काल प्रतिक्रिया
- गलत उत्तरों को पुनः प्रयास किया जा सकता है
- आगे बढ़ने के लिए सही उत्तर मिलना चाहिए

<a id="custom-ui-elements"></a>
## कस्टम UI तत्व

SWQ स्वतंत्र रूप से प्रत्येक गायब नियंत्रण उत्पन्न करता है, इसलिए कस्टम के किसी भी उपसमूह
नियंत्रण पूर्णता पथ बनाए रखता हैः

- यदि `Next` गायब है, तो यह हमेशा उत्पन्न होता है।
- यदि `Previous` गायब है और `data-swq-allow-back` सेट किया गया है, तो यह उत्पन्न किया जाता है।
- यदि `Skip` गायब है और `data-swq-allow-skip` सेट किया गया है, तो यह उत्पन्न किया जाता है।
- कस्टम चेक उत्तर बटन वर्तमान उत्तर को आगे बढ़ने के बिना जांचता है।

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

उत्पन्न नियंत्रण `type="button"` का उपयोग करते हैं, तो एक क्विज़ एक के अंदर एम्बेड किया जा सकता है
प्रपत्र जमा करने के लिए नेविगेशन क्लिक किए बिना फॉर्म। उसी प्रकार का उपयोग करें
कस्टम नियंत्रण।

<a id="javascript-api"></a>
## JavaScript एपीआई

<a id="programmatic-initialization"></a>
### प्रोग्रामेटिक आरंभ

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
### कार्यक्रम संबंधी प्रश्न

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

अमान्य प्रश्न (id/text/type/answer गायब, अज्ञात प्रकार, दोहरी पहचान पत्र)
एक कंसोल चेतावनी के साथ छोड़ दिया जाता है; कोई वैध प्रश्नों के बिना एक प्रश्नोत्तरी दिखाता है
विफलता के बजाय त्रुटि संदेश।

<a id="instance-methods"></a>
### इंस्टेंस विधि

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
### घटना कॉलबैक

| कॉलबैक           | पैरामीटर          | विवरण                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | क्विज़ शुरू होने पर बुलाया      |
| `onQuestionChange` | `question`, `index` | प्रश्न बदलते समय बुलाया जाता है |
| `onComplete`       | `results`           | जब क्विज़ समाप्त होता है तो बुलाया जाता है        |

परिणाम वस्तु संरचनाः

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## स्टाइलिंग और अनुकूलन

<a id="key-css-classes"></a>
### मुख्य सीएसएस वर्ग

| वर्ग                    | विवरण                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | स्कोप स्टाइलिंग के लिए वैकल्पिक कंटेनर |
| `.swq-question`          | व्यक्तिगत प्रश्न कंटेनर      |
| `.swq-question-text`     | प्रश्न पाठ शैली              |
| `.swq-options-container` | उत्तर विकल्पों के लिए कंटेनर       |
| `.swq-option`            | व्यक्तिगत विकल्प (radio/checkbox) |
| `.swq-input`             | Text/number इनपुट फ़ील्ड           |
| `.swq-feedback`          | प्रतिक्रिया संदेश क्षेत्र              |
| `.swq-correct`           | सही उत्तरों पर लागू         |
| `.swq-incorrect`         | गलत उत्तरों पर लागू       |
| `.swq-active`            | वर्तमान में दिखाई देने वाला प्रश्न         |
| `.swq-hidden`            | एक तत्व छिपाता है (`display: none`) |
| `.swq-controls-default`  | डिफ़ॉल्ट बटन कंटेनर           |
| `.swq-results-default`   | डिफ़ॉल्ट परिणाम प्रदर्शित करें            |
| `.swq-result-summary`    | परिणाम सारांश कार्ड               |

<a id="custom-styling-example"></a>
### कस्टम स्टाइलिंग उदाहरण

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
## उत्तर प्रमाणीकरण तर्क

| प्रकार            | सत्यापन                                              |
| --------------- | ------------------------------------------------------- |
| **विकल्प**      | चयनित मान पर सटीक स्ट्रिंग मैच                    |
| **true/false**  | केस-असंवेदनशील मैच (`"True"`, `"true"`, `true`, `1` समकक्ष हैं) |
| **boolean**     | के लिए उपनाम `true/false`; स्वदेशी बुलियन स्वीकार किए गए        |
| **चयन बहु** | क्रम-स्वतंत्र तुलना; उत्तर एक JSON सरणी, एक मूल सरणी या अल्पविराम से अलग हो सकते हैं; दोनों पक्षों को ट्रिम किया जाता है |
| **पाठ**        | केस-असंवेदनशील मिलान; सफेद स्थान पर कटौती की गई **दोनों** प्रस्तुत और अपेक्षित उत्तर |
| **number**      | सख्त संख्यात्मक तुलना (`"10"` = `"10.0"` = `10`; विकृत मान जैसे `"10abc"` कभी मेल नहीं खाता); `0` एक वैध उत्तर है |

उत्तर रहित प्रश्नों को कभी भी सही नहीं कहा जा सकता है।

<a id="examples"></a>
## उदाहरण

पूर्ण कार्यान्वयन के लिए `examples/` निर्देशिका की जांच करेंः

| फ़ाइल | मोड | विशेषताएं प्रदर्शित |
| ---- | ---- | ------------------ |
| `minimal.html` | पुनः प्रयास + टाइमर | न्यूनतम सेटअप, स्वचालित रूप से उत्पन्न UI |
| `custom-ui.html` | पुनः प्रयास करें | सभी प्रश्न प्रकार, Tailwind CSS, कस्टम बटन |
| `timed-quiz.html` | मानक + टाइमर | उलटी गिनती का दबाव, स्किप की अनुमति है, मलेशिया trivia |
| `js-api.html` | तत्काल | पूर्ण जावास्क्रिप्ट एपीआई, घटना कॉलबैक, लाइव घटना लॉग, `boolean` प्रकार, JSON सरणी उत्तर |
| `education-quiz.html` | मानक + टाइमर | परीक्षा सिमुलेशन (नहीं) back/skip), एसपीएम इतिहास प्रश्न |
| `food-culture.html` | पुनः प्रयास + वापस + स्किप | `reset()` &amp; amp; `destroy()` डेमो, `boolean` प्रकार, कस्टम शैली |

<a id="browser-support"></a>
## ब्राउज़र समर्थन

| ब्राउज़र | सहायता |
| ------- | ------- |
| क्रोम / एज | अंतिम 2 प्रमुख संस्करण |
| फ़ायरफ़ॉक्स | अंतिम 2 प्रमुख संस्करण |
| सफारी | अंतिम 2 प्रमुख संस्करण (macOS और iOS) |

बंडल को ES5 में ट्रांसपिल नहीं किया जाता है; यदि आपको पुराने ब्राउज़रों का समर्थन करने की आवश्यकता है, तो
अपने स्वयं के ट्रांसपिलेशन पाइपलाइन जोड़ें। निर्माण उपकरण के लिए Node.js 18 या
नया (`engines` क्षेत्र `package.json` में) ।

टाइपस्क्रिप्ट उपभोक्ताओं के लिए, टाइप घोषणाएं `types/swq.d.ts` पर भेजी जाती हैंः

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

पुस्तकालय ब्राउज़र-केवल हैः DOM के बिना Node/SSR में npm प्रविष्टि आयात करना
स्वचालित रूप से आरंभ नहीं होगा (DOM संदर्भ संरक्षित है), लेकिन `SWQ.init` आवश्यक
एक असली `document`. ब्राउज़र उपयोग को समर्थित अनुबंध के रूप में माना जाए।

<a id="license"></a>
## लाइसेंस

एमआईटी लाइसेंस - विवरण के लिए लाइसेंस फ़ाइल देखें।

<a id="contributing"></a>
## योगदान

योगदान का स्वागत है! कृपया एक ड्रॉप अनुरोध प्रस्तुत करने के लिए स्वतंत्र महसूस करें।
