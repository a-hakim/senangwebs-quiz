# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

Une bibliothèque JavaScript légère et flexible pour créer des quiz interactifs avec plusieurs types de questions, des modes de rétroaction configurables et une génération d'interface utilisateur intégrée.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## Caractéristiques

- **Plusieurs types de questions:** Choix (selection unique), sélection multiple, true/false (ou `boolean`), entrée de texte et entrée numérique
- ** Trois modes de rétroaction: **
  - **Standard** - Afficher tous les commentaires lors de la fin du quiz, avec un examen des réponses par question
  - **Immédiatement** - Afficher des commentaires après chaque question, puis continuer avec une explicite **Continuez** étape
  - **Retry** - Permettez aux utilisateurs de réessayer les réponses incorrectes jusqu'à ce qu'ils les obtiennent correctement
- ** Températeur intégré:** Timer de compte à rebours facultatif avec fin automatique du quiz; les soumissions après la date limite sont rejetées
- **Controls de navigation:** Configurable back/previous navigation et saut de question; les plans non envoyés sont conservés lors de la navigation vers le retour
- **AGénération automatique de l'interface utilisateur:** Crée des interfaces de requête complètes à partir d'attributs de données simples
- **Fallback Controls:** Génère automatiquement chaque contrôle manquant de manière indépendante (Next, Previous, Skip) afin que chaque configuration ait un chemin d'achèvement
- **Integration flexible: ** Fonctionne avec les structures HTML existantes ou génère tout automatiquement
- **Modern Styling:** CSS propre et réactif avec des classes personnalisables
- **Validation de réponse intelligente:** Textes insensibles au cas, correspondant aux deux côtés coupés, comparaison numérique stricte, natifs `true`/`false` les réponses, et les réponses d'un tableau pour plusieurs sélections
- **Résultats généraux:** Scoring détaillé avec calcul de pourcentage, suivi des raisons d'achèvement et examen final des réponses
- **Quiz cycle de vie:** `reset()` pour reprendre un quiz; `destroy()` restaure la balise originale afin que le conteneur puisse être réinitialisé
- **CSP Compatible:** Aucun gestionnaire d'événements en ligne - fonctionne dans le cadre de la politique de sécurité du contenu (note: les données des questions sont rendues sous forme de texte simple, ce qui évite également les violations des types de confiance)
- **Accessible par défaut:** Étiquettes et sémantique de groupe pour les entrées générées, régions en direct pour les commentaires et les résultats, et focalisation déplacée sur les changements de question

<a id="quick-start"></a>
## Un début rapide

1. **Incluez les fichiers:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **Créer un quiz minimal:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

La bibliothèque initialise automatiquement le chargement de la page et génère tous les éléments d'interface utilisateur nécessaires.

<a id="installation--build"></a>
## Installation et construction

<a id="using-cdn-quickest-start"></a>
### Utilisation de CDN (début le plus rapide)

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

Pin une version concrète dans les pages de production afin que les pages déployées ne reçoivent jamais un
une version différente sans publication de la demande.

**Les CDN alternatifs:**

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### Construction locale

```bash
npm install
npm run build
npm test
```

Les quatre fichiers sont envoyés à `dist/`:
- `swq.js` / `swq.css` -- non minifiée avec des cartes sources (développement)
- `swq.min.js` / `swq.min.css` -- minifiée (production)

<a id="quiz-configuration"></a>
## Configuration du quiz

Configurer le comportement du quiz en utilisant les attributs de données sur le conteneur principal:

| Attribut                | Les valeurs                           | Par défaut    | Définition                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | requis   | Marquer le conteneur de quiz            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | Quand montrer les commentaires               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | Activer la navigation des questions précédentes |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | Ne pas poser de questions.            |
| `data-swq-timer`         | numéro (seconde)                 | `0`        | Limite de temps de quiz (0 = pas de temporisateur)      |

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
## Types de questions

<a id="1-multiple-choice-single-answer"></a>
### 1. Plusieurs choix (une seule réponse)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. Sélectionnez plusieurs réponses

La réponse peut être séparée par la virgule ou un tableau JSON:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

Utilisez `true/false` ou l'alias `boolean`:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. L'introduction du texte (insensible au cas)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. Numéro d'entrée

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## Les modes de rétroaction expliqués

<a id="standard-mode-default"></a>
### Mode standard (par défaut)

- Aucune rétroaction n'a été montrée au cours du quiz
- Tous les résultats affichés à l'achèvement, y compris un examen des réponses par question (votre réponse, réponse correcte, sauté)
- Questions marquées par correct/incorrect à la fin

<a id="drafts-and-submitted-answers"></a>
### Les projets et les réponses présentées

Les réponses typées ou sélectionnées sont conservées sous forme de projets lorsque vous naviguez en arrière, et sont
séparé des réponses soumises jusqu'à la présentation de la question. Un saut
Aucune réponse.

<a id="security-boundary"></a>
### Limite de sécurité

C'est un moteur de quiz du côté client: les réponses correctes et l'état des scores sont
visible dans le navigateur. C'est bon pour l'apprentissage occasionnel et l'auto-évaluation.
Si les résultats déterminent les certificats, les paiements, l'accès ou l'examen autorisé
les résultats, répondre aux questions, appliquer les délais et évaluer sur un serveur; jamais
faire confiance à un score rapporté par le client.

<a id="immediate-mode"></a>
### Mode immédiat

- Les commentaires indiqués après chaque réponse
- Le bouton principal devient **Continue**; la question suivante apparaît seulement après avoir cliqué dessus
- Les entrées désactivées après réponse

<a id="retry-mode"></a>
### Mode de réessayer

- Réponse immédiate
- Les réponses erronées peuvent être réessayées
- Il faut avoir une réponse correcte pour procéder

<a id="custom-ui-elements"></a>
## Éléments d'interface utilisateur personnalisés

SWQ génère chaque contrôle manquant indépendamment, donc tout sous-ensemble de personnalisation
les contrôles maintiennent une trajectoire de finalisation:

- Si `Next` manque, il est toujours généré.
- Si `Previous` manque et que `data-swq-allow-back` est réglé, il est généré.
- Si `Skip` manque et que `data-swq-allow-skip` est réglé, il est généré.
- Un bouton personnalisé de vérifier la réponse vérifie la réponse actuelle sans avancer.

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

Les commandes générées utilisent `type="button"`, de sorte qu'un quiz peut être intégré dans un
le formulaire sans cliquer sur la navigation pour soumettre le formulaire. Utilisez le même type pour
les contrôles personnalisés.

<a id="javascript-api"></a>
## L' API du JavaScript

<a id="programmatic-initialization"></a>
### Initialisation programmatique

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
### Questions de programmation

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

Questions invalides (manque de id/text/type/answer, type inconnu, identifiants dupliqués)
sont ignorés avec un avertissement de console; un quiz sans questions valides montre une
message d'erreur au lieu de l'échec.

<a id="instance-methods"></a>
### Méthodes d'instance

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
### Retour d'appels à l'événement

| Retour à l'appel           | Paramètres          | Définition                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | Appelé quand le quiz commence      |
| `onQuestionChange` | `question`, `index` | Appelé lorsque la question change |
| `onComplete`       | `results`           | Appelé à la fin du quiz        |

Résultats structure de l'objet:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## Styling et personnalisation

<a id="key-css-classes"></a>
### Classes clés CSS

| Classe                    | Définition                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | Contenant optionnel pour le styling à portée de main |
| `.swq-question`          | Contenant de questions individuels      |
| `.swq-question-text`     | Styling du texte de question              |
| `.swq-options-container` | Contenant pour les options de réponse       |
| `.swq-option`            | Option individuelle (radio/checkbox) |
| `.swq-input`             | Text/number champs d'entrée           |
| `.swq-feedback`          | Area des messages de rétroaction              |
| `.swq-correct`           | Appliqué aux réponses correctes         |
| `.swq-incorrect`         | Appliqué aux réponses incorrectes       |
| `.swq-active`            | Question actuellement visible         |
| `.swq-hidden`            | Il cache un élément (`display: none`) |
| `.swq-controls-default`  | Container de boutons par défaut           |
| `.swq-results-default`   | Affichage des résultats par défaut            |
| `.swq-result-summary`    | Carte de résumé des résultats               |

<a id="custom-styling-example"></a>
### Exemple de style personnalisé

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
## Réponse logique de validation

| Type            | Validation                                              |
| --------------- | ------------------------------------------------------- |
| **le choix**      | Correspondance exacte des chaînes sur la valeur sélectionnée                    |
| **true/false**  | Parallèlement à l'insensibilité des cas (`"True"`, `"true"`, `true`, `1` sont équivalents) |
| **boolean**     | Alias pour `true/false`; booléens natifs acceptés        |
| **plusieurs sélectionnés** | Comparaison indépendante de l'ordre; les réponses peuvent être un tableau JSON, un tableau natif ou séparé par des virgules; les deux côtés sont coupés |
| **le texte**        | Parallèlement à l'insensibilité du cas; espace blanc recouvert **les deux** les réponses soumises et attendues |
| **number**      | Comparaison numérique stricte (`"10"` = `"10.0"` = `10`; valeurs déformées telles que `"10abc"` ne correspondent jamais); `0` est une réponse valable |

Les questions sans réponse ne peuvent jamais être marquées correctement.

<a id="examples"></a>
## Exemples

Vérifiez le répertoire `examples/` pour des mises en œuvre complètes:

| Fichier | Mode | Des caractéristiques présentées |
| ---- | ---- | ------------------ |
| `minimal.html` | Réessayer + Timer | Installation minimale, interface utilisateur générée automatiquement |
| `custom-ui.html` | Retournez | Tous les types de questions, CSS Tailwind, boutons personnalisés |
| `timed-quiz.html` | Standard + Timer | Pressure de compte à rebours, saut permis, Malaisie trivia |
| `js-api.html` | Immédiatement | L'API JavaScript complète, les rappels d'événements, le journal des événements en direct, `boolean` type, réponses à l'ensemble JSON |
| `education-quiz.html` | Standard + Timer | Simulation de l'examen (non) back/skip), questions du SPM Sejarah |
| `food-culture.html` | Réessayer + Revenir en arrière + Sauter | `reset()` - Il y en a un autre . `destroy()` démo, `boolean` type, style sur mesure |

<a id="browser-support"></a>
## Soutien au navigateur

| Navigateur | Soutien |
| ------- | ------- |
| Chrome / Edge | Les deux dernières versions majeures |
| Firefox | Les deux dernières versions majeures |
| Le safari | Les 2 dernières versions majeures (macOS et iOS) |

Le paquet n'est pas transposé vers ES5; si vous avez besoin de prendre en charge des navigateurs anciens,
ajouter votre propre pipeline de transpilation. L'outillage de construction nécessite Node.js 18 ou
plus récente (campe `engines` dans `package.json`).

Pour les consommateurs de TypeScript, les déclarations de type sont expédiées à `types/swq.d.ts`:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

La bibliothèque est uniquement pour navigateur: importation de l'entrée npm dans Node/SSR sans DOM
ne sera pas initialement automatique (la référence DOM est protégée), mais `SWQ.init` nécessite
Un vrai `document`. Traiter l'utilisation du navigateur comme le contrat pris en charge.

<a id="license"></a>
## La licence

Licence MIT - voir le dossier LICENSE pour plus de détails.

<a id="contributing"></a>
## Contribution

Les contributions sont les bienvenues ! S'il vous plaît, n'hésitez pas à soumettre une demande de retrait.
