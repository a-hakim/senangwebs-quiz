# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

一个轻量级,灵活的JavaScript库,可创建多种问题类型,可配置反模式和内置UI生成的互动测试.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## 特性

- **多种问题:** 选择 (单选),多选, true/false (或 `boolean`),文本输入和数字输入
- **三种反方式:**
  - **标准** - 在测试完成时,显示所有反,并进行每题答案审查
  - **立即** - 在每一个问题之后,显示反,然后继续使用明确的 **继续** 步骤
  - **Retry** - 允许用户重新尝试错误的答案,直到他们得到了正确的答案
- **内置计时器:** 随着自动测试终止的可选倒计时器;截止日期后提交被拒绝
- **Navigation Controls:** 可配置的 back/previous导航和问题跳转;在返回导航时保存未发送的草图
- **A自动UI生成:** 从简单的数据属性创建完整的问题界面
- **Fallback 控制:**自动生成每个缺失的控制单独 (下一个,上一个,跳转),因此每个配置都有完成路径
- **Flexible 集成:** 与现有的HTML结构一起工作或自动生成一切
- **现代风格:** 清洁,响应性的CSS,可定制类
- **智能答案验证:** 两侧剪切,严格数值比较,母语 `true`/`false` 答案和数组答案
- **综合结果:** 详细评分,百分比计算,完成原因追踪以及问卷答案结尾审查
- **问卷生命周期:** `reset()` 进行复试; `destroy()` 恢复原始标记,以便重新启动容器
- **CSP 兼容:** 没有在线事件处理器 - 在内容安全政策下工作 (注意:问题数据是作为纯文本呈现的,这也避免了信任类型违规)
- ** 默认可访问:**生成输入的标签和组语义,反和结果的现场区域,以及关注问题变化

<a id="quick-start"></a>
## 快速开始

1. **包含文件:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **创建一个最小的测试:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

图书馆自动启动页面负载并生成所有必要的UI元素.

<a id="installation--build"></a>
## 安装和构建

<a id="using-cdn-quickest-start"></a>
### 使用CDN (最快开始)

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

在生产页面上将具体版本插入,以便部署的页面永远不会收到
没有申请发布的其他版本.

**替代CDN:**

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### 地方建筑

```bash
npm install
npm run build
npm test
```

输出所有4个文件到`dist/`:
- `swq.js` / `swq.css` -- 没有使用源地图缩小 (开发)
- `swq.min.js` / `swq.min.css` --缩小 (生产)

<a id="quiz-configuration"></a>
## 查询配置

使用主要容器上的数据属性来配置查询行为:

| 属性                | 价值                           | 默认    | 描述                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | 要求   | 标记问卷容器            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | 什么时候显示反               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | 启用先前问题导航 |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | 让问题跳过            |
| `data-swq-timer`         | 数字 (秒)                 | `0`        | 问卷时间限制 (0 =没有计时器)      |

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
## 问题类型

<a id="1-multiple-choice-single-answer"></a>
### 1. 多种选择 (单个答案)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. 多个选择 (多个答案)

答案可以以逗号分开或JSON阵列:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

使用`true/false`或`boolean`别名:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. 文本入口 (不敏感案件)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. 数字输入

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## 解释反方式

<a id="standard-mode-default"></a>
### 标准模式 (默认)

- 在测试中没有反
- 在完成时显示的所有结果,包括每问题答案审查 (您的答案,正确答案,跳过)
- 最后标记为correct/incorrect的问题

<a id="drafts-and-submitted-answers"></a>
### 草案和提交的答案

当你回路时,输入或选择的答案将作为草稿保存,
在提出问题之前,分开提交的答案. 一个跳过
没有答案.

<a id="security-boundary"></a>
### 安全边界

这是一个客户端测试引擎:正确的答案和得分状态是
在浏览器中可见. 这对于休学习和自我评估来说很好.
如果结果确定证书,支付,访问或权威考试
在服务器上执行最后期限和评分;
相信客户报告的成绩.

<a id="immediate-mode"></a>
### 立即模式

- 每次提交答案后的反
- 主要按变成**Continue**;下一个问题只会在点击后出现
- 答复后被禁入

<a id="retry-mode"></a>
### 复试模式

- 立即显示反
- 错误的答案可以再次尝试
- 必须得到正确的答案才能继续

<a id="custom-ui-elements"></a>
## 定制用户界面元素

SWQ独立生成每个缺失控制,因此任何子集的定制
控制保持完成路径:

- 如果缺少`Next`,则总是生成.
- 如果`Previous`缺失,并且设置`data-swq-allow-back`,则生成.
- 如果`Skip`缺失,并且设置`data-swq-allow-skip`,则生成.
- 一个自定义的查询答案按检查了当前答案,而不需要进一步.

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

生成的控制器使用`type="button"`,因此可以嵌入一个
没有导航点击的表格提交表格. 使用相同的类型
定制控制.

<a id="javascript-api"></a>
## 查看下文

<a id="programmatic-initialization"></a>
### 编程初始化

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
### 方案问题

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

无效问题 (缺失id/text/type/answer,未知类型,重复身份证)
没有有效的问题的测试显示一个
错误信息,而不是失败.

<a id="instance-methods"></a>
### 实例方法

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
### 事件回调

| 回调           | 参数          | 描述                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | 在测试开始时打电话      |
| `onQuestionChange` | `question`, `index` | 当问题发生变化时调用 |
| `onComplete`       | `results`           | 在测试结束时打电话        |

结果对象结构:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## 风格和定制

<a id="key-css-classes"></a>
### 关键的CSS类

| 类型                    | 描述                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | 可选的容器,可用于定制尺寸 |
| `.swq-question`          | 个别问题容器      |
| `.swq-question-text`     | 问题文本风格              |
| `.swq-options-container` | 答案选项容器       |
| `.swq-option`            | 个人选择 (radio/checkbox) |
| `.swq-input`             | Text/number 输入场           |
| `.swq-feedback`          | 反信息区域              |
| `.swq-correct`           | 适用于正确的答案         |
| `.swq-incorrect`         | 适用于错误的答案       |
| `.swq-active`            | 目前可见的问题         |
| `.swq-hidden`            | 隐藏一个元素 (`display: none`) |
| `.swq-controls-default`  | 默认按容器           |
| `.swq-results-default`   | 默认结果显示            |
| `.swq-result-summary`    | 结果总结卡               |

<a id="custom-styling-example"></a>
### 定制风格示例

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
## 答案验证逻辑

| 类型            | 验证                                              |
| --------------- | ------------------------------------------------------- |
| **选择**      | 精确的符串匹配在选定的值                    |
| **true/false**  | 情况不敏感的匹配`"True"`, `"true"`, `true`, `1` 均等) |
| **boolean**     | 别名为 `true/false`接受的本土布鲁尔语        |
| **选择多个** | 顺序独立的比较;答案可能是JSON阵列,本土阵列或逗号分离;双方都被剪切 |
| **文本**        | 不敏感的匹配;白色空间被切成 **两者** 提交和预期的答案 |
| **number**      | 严格的数字比较 (`"10"` = `"10.0"` = `10`错误的值,如: `"10abc"` 没有匹配); `0` 是一个有效的答案 |

没有答案的问题永远不能被标记为正确.

<a id="examples"></a>
## 举例

检查`examples/`目录,以查看完整的实现:

| 文件 | 模式 | 展示的特征 |
| ---- | ---- | ------------------ |
| `minimal.html` | 再试+计时器 | 简单的最小设置,自动生成的UI |
| `custom-ui.html` | 再试 | 所有问题类型,尾风CSS,自定义按 |
| `timed-quiz.html` | 标准+计时器 | 倒计压,允许跳转,马来西亚小事 |
| `js-api.html` | 立即 | 完整的JavaScriptAPI,事件回调,现场活动日志, `boolean` 类型,JSON阵列答案 |
| `education-quiz.html` | 标准+计时器 | 检查模拟 (没有) back/skip),SPM历史问题 |
| `food-culture.html` | 再尝试+回复+跳转 | `reset()` 其他地方 `destroy()` 演示, `boolean` 类型,定制式 |

<a id="browser-support"></a>
## 浏览器支持

| 浏览器 | 支持 |
| ------- | ------- |
| 浏览器 / 边缘 | 最后两个主要版本 |
| 软件 | 最后两个主要版本 |
| 萨法里 | 最后两个主要版本 (macOS和iOS) |

如果您需要支持旧浏览器,
添加自己的转录管道. 构建工具需要Node.js 18或
新型 (`engines` 在 `package.json` 中的字段).

对于TypeScript消费者来说,类型声明应发送到`types/swq.d.ts`:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

图书馆仅供浏览器使用:在Node/SSR中导入npm输入,没有DOM
不会自动启动 (DOM 引用是保护的),但`SWQ.init`需要
一个真正的`document`. 将浏览器使用视为支持的合同.

<a id="license"></a>
## 许可证

许可证 - 详见许可证文件.

<a id="contributing"></a>
## 贡献

捐款是受欢迎的! 请请随时提交撤销请求.
