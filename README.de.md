# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

Eine leichte, flexible JavaScript-Bibliothek zum Erstellen interaktiver Quiz mit mehreren Fragentypen, konfigurierbaren Feedback-Modus und eingebauten UI-Generation.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## Eigenschaften

- **Mehrere Fragen:** Auswahl (einmalige Auswahl), mehrere Auswahl, true/false (oder `boolean`), Text- und Zahleninput
- **Drei Feedback-Mode:**
  - **Standard** - Zeigen Sie alle Rückmeldungen beim Abschluss des Quiz, mit einer Überprüfung der Antworten pro Frage
  - **Sofort** - Nach jeder Frage Feedback anzeigen und dann mit einer expliziten **Weiter** Schritt
  - **Retry** - Benutzer können falsche Antworten erneut versuchen, bis sie richtig sind
- **Inbuilt-Timer:** Fazionale Countdown-Timer mit automatischer Quiz Beendigung; Einreichungen nach Ablauf der Frist werden abgelehnt
- **Navigationssteuerungen:** Konfigurbar back/previous Navigation und Fragenspringen; nicht gesendete Entwürfe werden bei der Rückfahrt bewahrt
- **Automatische Benutzeroberfläche Generation:** Erstellt komplette Fragen-Schnittstellen aus einfachen Datenattributen
- **Fallback-Steuerungen: ** Generiert automatisch jede fehlende Steuerung unabhängig (Next, Previous, Skip), so dass jede Konfiguration einen Abschlussweg hat
- **Flexible Integration:** Funktioniert mit vorhandenen HTML-Strukturen oder generiert alles automatisch
- **Modern Styling:** Sauber, reaktionsschneller CSS mit anpassbaren Klassen
- **Intelligente Beantwortungsvalidierung:** Fallunempfindlicher Text mit beiden Seiten geschnitten, starker numerischer Vergleich, nativer `true`/`false` Antworten und Array-Antworten für mehrere Auswahl
- **Umfassende Ergebnisse:** Detaillierte Scoring mit Prozentrechnung, Abschlussverfolgung und End-of-Quiz-Antwort-Überprüfung
- **Quiz Lebenszyklus:** `reset()` um ein Quiz erneut zu machen; `destroy()` Wiederherstellt die ursprüngliche Markierung, so dass der Behälter wieder in Betrieb genommen werden kann
- **CSP Kompatibel:** Keine Inline-Event-Handlers - Arbeitet unter der Content Security Policy (Anmerkung: Fragendaten werden als einfacher Text dargestellt, wodurch auch Verstöße gegen vertrauenswürdige Typen vermieden werden)
- **ZVor Standardzugänglich: ** Etiketten und Gruppensemantik für generierte Eingaben, Live-Regionen für Feedback und Ergebnisse und Fokus auf Fragenänderungen

<a id="quick-start"></a>
## Ein schneller Start

1. **Beschließen Sie die Dateien:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **Erstellen Sie ein Mindestquiz:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

Die Bibliothek initialisiert automatisch beim Laden der Seite und generiert alle notwendigen Benutzeroberflächelemente.

<a id="installation--build"></a>
## Installation und Bauen

<a id="using-cdn-quickest-start"></a>
### Mit CDN (Schnellster Start)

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

Verknüpfen Sie eine konkrete Version in Produktionsseiten, so dass die bereitgestellten Seiten niemals eine
eine andere Version ohne Bewerbungserklärung.

**Alternative CDN: **

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### Einheimische Bauwerke

```bash
npm install
npm run build
npm test
```

Alle vier Dateien werden in `dist/` ausgeführt:
- `swq.js` / `swq.css` -- nicht mit Quellkarten verknüpft (Entwicklung)
- `swq.min.js` / `swq.min.css` -- Minifiziert (Herstellung)

<a id="quiz-configuration"></a>
## Quiz-Konfiguration

Konfigurieren Sie das Quizverhalten mit Datenattributen im Hauptcontainer:

| Eigenschaft                | Werte                           | Standard    | Beschreibung                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | erforderlich   | Markieren Sie den Quizbehälter            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | Wann Sie Feedback zeigen können               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | Aktivieren Sie die Navigation mit früheren Fragen |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | Fragen zu überspringen            |
| `data-swq-timer`         | Zahl (Sekunden)                 | `0`        | Quizzeitlimit (0 = kein Timer)      |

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
## Fragenarten

<a id="1-multiple-choice-single-answer"></a>
### 1. Mehrfache Auswahl (einfach Antwort)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. Mehrfache Auswahl (Mehrfach Antworten)

Die Antwort kann durch eine Komma-Separation oder ein JSON-Array sein:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

Verwenden Sie `true/false` oder den alias `boolean`:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. Textinput (Kasseempfindlich)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. Anzahl der Eingabe

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## Erläuterte Feedback-Mode

<a id="standard-mode-default"></a>
### Standardmodus (Standard)

- Keine Rückmeldung während des Quizes
- Alle Ergebnisse, die bei Abschluss angezeigt werden, einschließlich einer Überprüfung der Antworten pro Frage (Ihre Antwort, korrekte Antwort, übersprungen)
- Fragen, die am Ende mit correct/incorrect gekennzeichnet sind

<a id="drafts-and-submitted-answers"></a>
### Entwürfe und eingereichte Antworten

Die eingegebenen oder ausgewählten Antworten werden bei der Rückfahrt als Entwürfe aufbewahrt und sind
bis zur Einreichung der Frage von den eingereichten Antworten getrennt. Ein übersprungener
Fragen, keine Antwort.

<a id="security-boundary"></a>
### Sicherheitsgrenzen

Dies ist eine Quiz-Engine für den Kunden: Richtige Antworten und Punktzahl sind
im Browser sichtbar. Das ist gut für das gelegentliche Lernen und die Selbstbewertung.
Wenn die Ergebnisse Zertifikate, Zahlungen, Zugangs- oder Autoritätsprüfung bestimmen
Ergebnisse, Fragen stellen, Fristen durchsetzen und eine Bewertung auf einem Server
Vertrauen Sie einem vom Kunden gemeldeten Ergebnis.

<a id="immediate-mode"></a>
### Sofortiger Modus

- Rückmeldung nach jeder Antwort
- Die primäre Schaltfläche wird **Continue**; die nächste Frage erscheint erst nach Klick auf sie
- Inputs nach der Beantwortung deaktiviert

<a id="retry-mode"></a>
### Wiederversuchsmodus

- Feedback sofort angezeigt
- Falsche Antworten können erneut versucht werden
- Ich muss die richtige Antwort bekommen .

<a id="custom-ui-elements"></a>
## Benutzeroberfläche Elemente

SWQ erzeugt jede fehlende Steuerung unabhängig, so dass jede Untermenge von Custom
die Kontrollen halten einen Abschlussweg:

- Wenn `Next` fehlt, wird er immer generiert.
- Wenn `Previous` fehlt und `data-swq-allow-back` eingestellt ist, wird er generiert.
- Wenn `Skip` fehlt und `data-swq-allow-skip` eingestellt ist, wird er generiert.
- Ein benutzerdefinierter Check Answer-Button überprüft die aktuelle Antwort ohne Weiterentwicklung.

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

Die generierten Steuerelemente verwenden `type="button"`, so dass ein Quiz in eine
das Formular ohne Navigationsklicks, das das Formularen einreicht. Verwenden Sie den gleichen Typ für
die benutzerdefinierten Kontrollen.

<a id="javascript-api"></a>
## JavaScript-API

<a id="programmatic-initialization"></a>
### Programmatische Initialisierung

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
### Programmfragen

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

Ungültige Fragen (entfernt id/text/type/answer, unbekannter Typ, duplizierte IDs)
Sie werden mit einer Konsolwarnung übersprungen; ein Quiz ohne gültige Fragen zeigt eine
Fehlermeldung anstelle von Ausfall.

<a id="instance-methods"></a>
### Instanzverfahren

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
### Rückruf von Ereignissen

| Rückruf           | Parameter          | Beschreibung                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | Anruf, wenn das Quiz beginnt.      |
| `onQuestionChange` | `question`, `index` | Anruft, wenn sich die Frage ändert |
| `onComplete`       | `results`           | Anruf, wenn das Quiz endet.        |

Ergebnisse Objektstruktur:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## Styling und Anpassung

<a id="key-css-classes"></a>
### Kernklassen für CSS

| Klasse                    | Beschreibung                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | Optionale Behälter für die Schnittstelle |
| `.swq-question`          | Ein einzelner Fragebehälter      |
| `.swq-question-text`     | Fragentext-Styling              |
| `.swq-options-container` | Ein Behälter für Antwortoptionen       |
| `.swq-option`            | Individuelle Option (radio/checkbox) |
| `.swq-input`             | Text/number Eingabefelder           |
| `.swq-feedback`          | Feedback-Nachrichtenbereich              |
| `.swq-correct`           | Anwendbar auf korrekte Antworten         |
| `.swq-incorrect`         | Anwendbar auf falsche Antworten       |
| `.swq-active`            | Aktuell sichtbare Frage         |
| `.swq-hidden`            | Verbirgt ein Element (`display: none`) |
| `.swq-controls-default`  | Standard-Knopfbehälter           |
| `.swq-results-default`   | Anzeige von Standardergebnissen            |
| `.swq-result-summary`    | Zusammenfassungskarte der Ergebnisse               |

<a id="custom-styling-example"></a>
### Beispiel für benutzerdefinierte Styling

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
## Antwort Validierungslogik

| Typ            | Validierung                                              |
| --------------- | ------------------------------------------------------- |
| **Wahl**      | Genaue String-Match auf ausgewähltem Wert                    |
| **true/false**  | Fallunempfindliche Übereinstimmung (`"True"`, `"true"`, `true`, `1` sind gleichwertig) |
| **boolean**     | Allein für `true/false`; native Booleaner akzeptiert        |
| **Auswahl-Mehrzahl** | Ordnungsunabhängiger Vergleich; Antworten können ein JSON-Array, ein natives Array oder kommaspezifisch sein; beide Seiten sind abgeschnitten |
| **Text**        | Fallunempfindliche Übereinstimmung; weiße Fläche aufgeschnitten **beides** die eingereichten und erwarteten Antworten |
| **number**      | Strenge numerische Vergleiche (`"10"` = `"10.0"` = `10`- falsche Werte wie `"10abc"` niemals übereinstimmen); `0` ist eine gültige Antwort |

Unbeantwortete Fragen können nie richtig gekennzeichnet werden.

<a id="examples"></a>
## Beispiele

Überprüfen Sie das `examples/`-Verzeichnis für vollständige Implementierungen:

| Datei | Modus | Features gezeigt |
| ---- | ---- | ------------------ |
| `minimal.html` | Wiederversuch + Timer | Nur minimale Einrichtung, automatisch generierte Benutzeroberfläche |
| `custom-ui.html` | Versuchen Sie es erneut. | Alle Fragen, Tailwind CSS, benutzerdefinierte Tasten |
| `timed-quiz.html` | Standard + Timer | Abzähldruck, Übersprung erlaubt, Malaysia trivia |
| `js-api.html` | Sofort | Voll JavaScript-API, Event Callbacks, Live-Event-Log, `boolean` Typ, JSON-Array Antworten |
| `education-quiz.html` | Standard + Timer | Prüfungssimulation (nicht) back/skip), SPM Sejarah Fragen |
| `food-culture.html` | Wieder Versuchen + Zurück + Überspringen | `reset()` &amp; amp; `destroy()` demos, `boolean` Typ, nach Maßgabe gestaltet |

<a id="browser-support"></a>
## Browserunterstützung

| Browser | Unterstützung |
| ------- | ------- |
| Chrome / Edge | Die letzten zwei Hauptversionen |
| Firefox | Die letzten zwei Hauptversionen |
| Safari | Die letzten zwei Hauptversionen (macOS und iOS) |

Das Paket wird nicht auf ES5 übertragen; wenn Sie alte Browser unterstützen müssen,
Fügen Sie Ihre eigene Transpilierungsanlage hinzu. Die Erstellung von Werkzeugen erfordert Node.js 18 oder
neuer (`engines` Feld in `package.json`).

Für TypeScript-Konsumenten werden Typdeklarationen unter `types/swq.d.ts` versandt:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

Die Bibliothek ist nur für den Browser: Import des npm-Eintrags in Node/SSR ohne DOM
wird nicht automatisch initialisiert (die DOM-Referenz ist gesichert), aber `SWQ.init` erfordert
Eine echte `document`. Die Nutzung des Browsers als unterstützten Vertrag zu behandeln.

<a id="license"></a>
## Lizenz

MIT-Lizenz - siehe Datei LIZENZ für Details.

<a id="contributing"></a>
## Mitwirkung

Beiträge sind willkommen! Bitte fühlen Sie sich frei, einen Rücktrittsantrag einzureichen.
