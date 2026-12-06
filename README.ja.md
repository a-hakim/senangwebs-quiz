# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

複数の質問タイプ,構成可能なフィードバックモード,内蔵 UI生成を含むインタラクティブなクイズを作成するための軽量で柔軟なJavaScriptライブラリ.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## 特徴

- **複数の質問タイプ:** 選択 (単一の選択),複数選択, true/false (または `boolean`),テキスト入力,番号入力
- **3つのフィードバックモード:**
  - **Standard** - クイズ完了時にすべてのフィードバックを表示し,質問ごとに回答レビュー
  - **すぐに** - 各質問後に反省を表示し, **継続する** ステップ
  - **Retry** - ユーザが正しい答えを得るまで,誤った答えを再び試すようにする
- **内蔵タイマー:** 自動クイズ終了付き オプションカウントダウンタイマー
- **ナビゲーション コントロール:** 設定可能な back/previous ナビゲーションと質問スキップ;送還されていない草案は,帰航時に保存されます
- **A自動UI生成:** 単純なデータ属性から完全な質問インターフェースを作成する
- **Fallback コントロール:** 自動で各欠けている コントロールを独立して生成します (次,前,スキップ) だからすべての構成には完成経路があります
- **Flexible Integration:** 既存のHTML構造で動作するか,すべてを自動的に生成する
- **Modern Styling:** クリーン,レスポンス性CSSとカスタマイズ可能なクラス
- **スマート回答認証:** ケース不敏感なテキストが両側で切断された,厳格な数値比較,ネイティブ `true`/`false` 答えと数選択のアレンジ回答
- **総合結果:** 百分比計算,完了理由追跡,クイズ終了の回答レビューによる詳細なスコア付け
- **クイズライフサイクル:** `reset()` テストを繰り返す `destroy()` 元のマークアップを復元し,コンテナを再起動できます
- **CSP 対応:** インラインイベント管理者なし - コンテンツセキュリティポリシーの下で動作する (注:質問データは素文として表示され,信頼型違反も回避されます)
- ** デフォルトでアクセス可能:** 生成された入力のためのラベルとグループセマンティック,フィードバックと結果のためのライブ地域,質問変更に焦点を移す

<a id="quick-start"></a>
## 迅速なスタート

1. **ファイルを含む:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. ** 最小のクイズを作成:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

図書室は自動的にページロードを初期化し,必要なUI要素をすべて生成します.

<a id="installation--build"></a>
## 設置 & 構築

<a id="using-cdn-quickest-start"></a>
### CDN (最速スタート) を利用する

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

プロダクションページにコンクリートバージョンを挿入して,部署されたページは
応募のリリースなしで別のバージョン.

**代替CDN:**

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### 地元建設

```bash
npm install
npm run build
npm test
```

`dist/`に4つのファイルを出力します
- `swq.js` / `swq.css` -- ソースマップで未縮 (開発)
- `swq.min.js` / `swq.min.css` -- ミニ化 (生産)

<a id="quiz-configuration"></a>
## クイズ設定

主コンテナのデータ属性を使用してクイズ行動を設定します

| 属性                | 価値                           | デフォルト    | 記述                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | 必須   | クイズコンテナをマークする            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | 返信を表示する時               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | 前回の質問ナビゲーションを有効にする |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | 疑問を投げかけるのを許す            |
| `data-swq-timer`         | 数 (秒)                 | `0`        | クイズ時間制限 (0 =タイマーなし)      |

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
## 質問 の 種類

<a id="1-multiple-choice-single-answer"></a>
### 1. 複数選択 (単一の回答)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. 複数選択 (複数回答)

答えは逗号分別または JSON アレイでできます.

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

`true/false`または `boolean`のニックネームを使用する.

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. テキスト 入力 (事件不敏感)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. 番号入力

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## 返信方式について説明

<a id="standard-mode-default"></a>
### 標準モード (デフォルト)

- クイズ中にフィードバックはありません
- 完了時に表示されたすべての結果,質問ごとに回答レビューを含む (あなたの答え,正しい答え,スキップ)
- 最後にcorrect/incorrectと記された質問

<a id="drafts-and-submitted-answers"></a>
### 草案 と 提出 さ れ た 回答

返回する際に,入力されたまたは選択した答えがドラフトとして保存され,
質問が提出されるまで,提出された回答から分離する. 逃げた
質問記録は答えがない.

<a id="security-boundary"></a>
### 安全制限

これはクライアント側でのクイズエンジンです 正しい答えとスコア状態は
ブラウザで表示される 偶然の学習や 自己評価に適しています
証明書,支払い,アクセス,または権威試験が決定される場合
サーバで評価,質問,締め切りの執行など
顧客が報告したスコアを信頼する

<a id="immediate-mode"></a>
### 即時モード

- 返信は,各回答の提出後に表示される
- 主要ボタンは **Continue**になります. 次の質問はクリック後のみ表示されます.
- 応答後入力が無効

<a id="retry-mode"></a>
### 復試モード

- すぐに表示されたフィードバック
- 誤った答えを再び試すことができます
- 答えが正しいから

<a id="custom-ui-elements"></a>
## カスタム UI 要素

SWQは,欠けているすべての制御を独立して生成します.
コントロールは完成経路を保持します

- `Next`が欠けている場合,常に生成されます.
- `Previous`が欠けていると,`data-swq-allow-back`を設定すると,生成されます.
- `Skip`が欠けていると,`data-swq-allow-skip`を設定すると,生成されます.
- カスタマイズされたチェック応答ボタンは,前進せずに現在の答えをチェックします.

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

`type="button"` を使用して,クイズを
フォームを提出するナビゲーションクリックなしで表す. 同じタイプで
カスタム制御

## JavaScript API

<a id="programmatic-initialization"></a>
### プログラム初期化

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
### プログラムに関する質問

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

不正な質問 (id/text/type/answerが欠落した,未知タイプ,重複ID)
コンソール警告でスキップされます.有効な質問がないクイズでは
失敗ではなくエラーメッセージ

<a id="instance-methods"></a>
### インスタンスの方法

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
### イベントリコール

| 返信           | パラメータ          | 記述                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | クイズが始まる時 呼び出されます      |
| `onQuestionChange` | `question`, `index` | 質問が変わると電話 |
| `onComplete`       | `results`           | クイズが終わると電話        |

結果はオブジェクト構造:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## スタイリング & カスタマイズ

<a id="key-css-classes"></a>
### キーCSSクラス

| クラス                    | 記述                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | 対象のスタイリングのためのオプション容器 |
| `.swq-question`          | 個々の質問コンテナ      |
| `.swq-question-text`     | 質問テキストのスタイリング              |
| `.swq-options-container` | 回答オプションのコンテナ       |
| `.swq-option`            | 個別オプション (radio/checkbox) |
| `.swq-input`             | Text/number 入力フィールド           |
| `.swq-feedback`          | フィードバックメッセージ領域              |
| `.swq-correct`           | 正しい答えに適用される         |
| `.swq-incorrect`         | 誤った答えに適用される       |
| `.swq-active`            | 目に見える質問         |
| `.swq-hidden`            | 要素を隠す (`display: none`) |
| `.swq-controls-default`  | デフォルトボタンのコンテナ           |
| `.swq-results-default`   | デフォルト結果表示            |
| `.swq-result-summary`    | 結果の概要カード               |

<a id="custom-styling-example"></a>
### カスタムスタイリング例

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
## 回答 検証論理

| タイプ            | 認証                                              |
| --------------- | ------------------------------------------------------- |
| **選択**      | 選択した値で文字列の正確な一致性                    |
| **true/false**  | ケース不敏感なマッチ (`"True"`, `"true"`, `true`, `1` 同等である) |
| **boolean**     | アリアス `true/false`;ネイティブブール語が受け入れられている        |
| **選択式複数** | 順序独立の比較;答えはJSON配列,ネイティブ配列,または逗号分離である. 両側も切り離されています |
| **テキスト**        | ケース不敏感なマッチ; 白いスペースを切り替え **両方とも** 提出された回答と予想された回答 |
| **number**      | 厳格な数値比較 (`"10"` = `"10.0"` = `10`誤った値である `"10abc"` 決して一致しない) `0` 答えが正しい |

答えられない質問は 決して正しく表示されない.

<a id="examples"></a>
## 例

`examples/`ディレクトリを完全に実装するかどうかを確認します.

| ファイル | モード | 特徴 が 展示 さ れ た |
| ---- | ---- | ------------------ |
| `minimal.html` | 再試 + 時計 | 自動生成 UI の最小設定 |
| `custom-ui.html` | 再試し | すべての質問タイプ,タイルウィンド CSS,カスタムボタン |
| `timed-quiz.html` | 標準 + 時計 | 倒計圧,スキップ許可 マレーシアの小事 |
| `js-api.html` | すぐに | JavaScript API,イベントコールバック,ライブイベントログ, `boolean` タイプ,JSON アレイの回答 |
| `education-quiz.html` | 標準 + 時計 | 試験シミュレーション (ノー) back/skip),SPM歴史質問 |
| `food-culture.html` | 再試 + 戻 + スキップ | `reset()` &amp; amp; `destroy()` デモ `boolean` タイプ,カスタムスタイル |

<a id="browser-support"></a>
## ブラウザサポート

| ブラウザ | 支援 |
| ------- | ------- |
| クローム / エッジ | 最後の2つの主要なバージョン |
| ファイアフォックス | 最後の2つの主要なバージョン |
| サファリー | 最後の2つの主要なバージョン (macOSとiOS) |

バンデルは ES5 に転送されていません.
自身のトランスピレーションパイプラインを追加します ツール構築には Node.js 18 または
新しい (`engines` フィールドは `package.json`).

TypeScript 消費者の場合,タイプ宣言は `types/swq.d.ts` に送信されます.

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

図書館はブラウザのみです. DOMなしで Node/SSR の npm エントリをインポートします
自動起動しない (DOM参照は守られている),しかし,`SWQ.init`は要求する
本当の`document`です ブラウザの使用をサポート契約として扱う.

<a id="license"></a>
## ライセンス

MITライセンス - 詳細については LICENSEファイルを参照してください.

<a id="contributing"></a>
## 貢献する

寄付は歓迎です 引き出願書を提出してください.
