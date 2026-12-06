# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

Una biblioteca de JavaScript ligera y flexible para crear cuestionarios interactivos con múltiples tipos de preguntas, modos de retroalimentación configurables y generación de UI incorporada.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## Características

- **Tipos de preguntas múltiples:** Selección (selección única), selección múltiple, true/false (o `boolean`), la entrada de texto y la entrada de números
- ** Tres modos de retroalimentación: **
  - **Standard** - Muestre todos los comentarios al completar el cuestionario, con una revisión de la respuesta por pregunta
  - **Inmediatamente** - Muestre comentarios después de cada pregunta, y luego continúe con una respuesta explícita **Continúa** paso
  - **Retry** - Permite a los usuarios volver a intentar respuestas incorrectas hasta que las obtienen correctamente
- **Tiempo integrado:** Tiempo de cuenta regresiva opcional con terminación automática del cuestionario; las presentaciones después del plazo se rechazan
- **Navigation Controls:** Configurable back/previous navegación y salto de preguntas; los borradores no enviados se conservan al navegar hacia atrás
- **AGeneración automática de interfaz de usuario:** Crea interfaces completas de preguntas a partir de atributos de datos simples
- **Fallback Controls:** Automáticamente genera cada control faltante de forma independiente (Next, Previous, Skip) para que cada configuración tenga una ruta de finalización
- **Flexible integración:** Funciona con estructuras HTML existentes o genera todo automáticamente
- **Estilo moderno:** CSS limpio y sensible con clases personalizables
- **Validación de respuestas inteligentes:** Textos insensibles a los casos con ambos lados recortados, comparación numérica estricta, nativo `true`/`false` respuestas y respuestas de matriz para múltiples selecciones
- **Resultados generales:**Cotaje detallado con cálculo porcentual, seguimiento de la razón de finalización y revisión de las respuestas al final del cuestionario
- **Cuestionario Ciclo de vida:** `reset()` para retomar un cuestionario; `destroy()` restablece el marcador original para que el contenedor pueda ser reiniciado
- **CSP Compatible:** No hay administradores de eventos en línea - trabaja bajo la Política de seguridad de contenido (nota: los datos de las preguntas se presentan como texto plano, lo que también evita las violaciones de tipos de confianza)
- **Accesible por defecto:** Etiquetas y semántica de grupo para las entradas generadas, regiones en vivo para la retroalimentación y los resultados, y enfoque movido a cambios de preguntas

<a id="quick-start"></a>
## Un comienzo rápido

1. **Incluye los archivos:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **Crear un cuestionario mínimo:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

La biblioteca inicializa automáticamente la carga de la página y genera todos los elementos de interfaz de usuario necesarios.

<a id="installation--build"></a>
## Instalación y construcción

<a id="using-cdn-quickest-start"></a>
### Usando CDN (inicio más rápido)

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

Enfilar una versión concreta en las páginas de producción para que las páginas desplegadas nunca reciban una
una versión diferente sin un comunicado de solicitud.

** CDN alternativas: **

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### Construcción local

```bash
npm install
npm run build
npm test
```

Saque los cuatro archivos a `dist/`:
- `swq.js` / `swq.css` -- no minimizado con mapas de origen (desarrollo)
- `swq.min.js` / `swq.min.css` -- minificada (producción)

<a id="quiz-configuration"></a>
## Configuración del cuestionario

Configurar el comportamiento del cuestionario utilizando los atributos de datos en el contenedor principal:

| El atributo                | Los valores                           | Por defecto    | Descripción                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | requerido   | Marca el contenedor del cuestionario            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | Cuándo mostrar los comentarios               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | Habilitar la navegación de preguntas anteriores |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | Permita que no se le hagan preguntas            |
| `data-swq-timer`         | número (segundos)                 | `0`        | Límites de tiempo del cuestionario (0 = sin cronómetro)      |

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
## Tipos de preguntas

<a id="1-multiple-choice-single-answer"></a>
### 1. Varias opciones (sólo una respuesta)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. Seleccionar varias veces (respuestas múltiples)

La respuesta puede ser separada por comas o una matriz JSON:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

Utilice el alias `true/false` o `boolean`:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. Introducción de texto (no sensible al caso)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. Ingreso de número

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## Modos de retroalimentación explicados

<a id="standard-mode-default"></a>
### Modo estándar (por defecto)

- Ninguna retroalimentación mostrada durante el cuestionario
- Todos los resultados mostrados al finalizar, incluida una revisión de la respuesta por pregunta (su respuesta, respuesta correcta, omitido)
- Las preguntas marcadas como correct/incorrect al final

<a id="drafts-and-submitted-answers"></a>
### Los proyectos y las respuestas presentadas

Las respuestas seleccionadas se guardan como bocetos cuando navegas hacia atrás, y son
separarse de las respuestas presentadas hasta que se presente la pregunta. Un saltado
No hay respuesta.

<a id="security-boundary"></a>
### Fronteras de seguridad

Este es un motor de cuestionarios del lado del cliente: respuestas correctas y estado de puntuación son
visibles en el navegador. Eso es bueno para el aprendizaje casual y la autoevaluación.
Si los resultados determinan certificados, pagos, acceso o examen autorizado
resultados, entregar preguntas, hacer cumplir los plazos y calificar en un servidor; nunca
Confía en un resultado reportado por el cliente.

<a id="immediate-mode"></a>
### Modo inmediato

- Datos de retroalimentación mostrados después de cada respuesta presentada
- El botón principal se convierte en **Continue**; la siguiente pregunta aparece sólo después de hacer clic en ella
- Ingresos desactivados después de responder

<a id="retry-mode"></a>
### Modo de prueba de nuevo

- Las respuestas se muestran inmediatamente
- Las respuestas incorrectas se pueden volver a intentar
- Debe obtener la respuesta correcta para proceder

<a id="custom-ui-elements"></a>
## Elementos de interfaz de usuario personalizados

SWQ genera cada control faltante de forma independiente, por lo que cualquier subconjunto de personalizado
los controles mantienen una trayectoria de finalización:

- Si falta `Next`, siempre se genera.
- Si falta `Previous` y se establece `data-swq-allow-back`, se generará.
- Si falta `Skip` y se establece `data-swq-allow-skip`, se generará.
- Un botón de verificación de respuesta personalizado verifica la respuesta actual sin avanzar.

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

Los controles generados utilizan `type="button"`, por lo que un cuestionario puede ser incorporado dentro de una
formulario sin hacer clic en la navegación para enviar el formulario. Utilice el mismo tipo para
controles personalizados.

<a id="javascript-api"></a>
## API de JavaScript

<a id="programmatic-initialization"></a>
### Inicialización programática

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
### Preguntas programáticas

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

Preguntas inválidas (falta de id/text/type/answer, tipo desconocido, identificación duplicada)
se omiten con una advertencia de consola; un cuestionario sin preguntas válidas muestra un
mensaje de error en lugar de fallar.

<a id="instance-methods"></a>
### Métodos de la instancia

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
### Las llamadas de regreso del evento

| Reacción           | Parámetros          | Descripción                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | Llamado cuando comienza el cuestionario      |
| `onQuestionChange` | `question`, `index` | Se llama cuando cambia la pregunta |
| `onComplete`       | `results`           | Llamado cuando finalice el cuestionario        |

Resultados estructura de objeto:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## Estilo y personalización

<a id="key-css-classes"></a>
### Clasificaciones clave de CSS

| Clasificación                    | Descripción                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | Contenedor opcional para diseño de la gama |
| `.swq-question`          | Contenedor de preguntas individuales      |
| `.swq-question-text`     | Estilo del texto de la pregunta              |
| `.swq-options-container` | Contenedor para opciones de respuesta       |
| `.swq-option`            | Opción individual (radio/checkbox) |
| `.swq-input`             | Text/number campos de entrada           |
| `.swq-feedback`          | Área de mensajes de retroalimentación              |
| `.swq-correct`           | Aplicado a las respuestas correctas         |
| `.swq-incorrect`         | Aplicado a respuestas incorrectas       |
| `.swq-active`            | Pregunta actualmente visible         |
| `.swq-hidden`            | Esconde un elemento (`display: none`) |
| `.swq-controls-default`  | Contenedor de botones por defecto           |
| `.swq-results-default`   | Display de resultados por defecto            |
| `.swq-result-summary`    | Tarjeta de resumen de resultados               |

<a id="custom-styling-example"></a>
### Ejemplo de estilo personalizado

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
## La lógica de la validación

| Tipo            | Validación                                              |
| --------------- | ------------------------------------------------------- |
| **la elección**      | Encuentro exacto de la cadena en el valor seleccionado                    |
| **true/false**  | La coincidencia con los casos (`"True"`, `"true"`, `true`, `1` son equivalentes) |
| **boolean**     | Alias para `true/false`; se aceptan booleanos nativos        |
| **selecto-múltiple** | Comparación independiente de orden; las respuestas pueden ser una matriz JSON, una matriz nativa o separada por vírgenes; ambos lados se recortan |
| **texto**        | Combinación insensible al caso; espacio blanco recortado **los dos** las respuestas presentadas y esperadas |
| **number**      | Comparación numérica estricta (`"10"` = `"10.0"` = `10`Valores malformados, tales como `"10abc"` nunca coincide); `0` es una respuesta válida |

Las preguntas sin respuesta nunca pueden ser marcadas correctamente.

<a id="examples"></a>
## Ejemplos

Compruebe el directorio `examples/` para obtener implementaciones completas:

| Archivo | Modo de trabajo | Las características presentadas |
| ---- | ---- | ------------------ |
| `minimal.html` | Intentar de nuevo | Configuración mínima, interfaz de usuario generada automáticamente |
| `custom-ui.html` | Intentar de nuevo | Todos los tipos de preguntas, CSS Tailwind, botones personalizados |
| `timed-quiz.html` | Estándar + tiempo | Presión de cuenta regresiva, salto permitido, Malasia trivia |
| `js-api.html` | Inmediatamente | API JavaScript completo, llamadas de regreso a eventos, registro de eventos en vivo, `boolean` tipo, respuestas de la matriz JSON |
| `education-quiz.html` | Estándar + tiempo | Simulación del examen (no) back/skip), preguntas del SPM Historia |
| `food-culture.html` | Intentar de nuevo + retroceder + saltar | `reset()` Y también: `destroy()` de demostración, `boolean` tipo, con estilo personalizado |

<a id="browser-support"></a>
## Soporte para el navegador

| El navegador | Apoyo |
| ------- | ------- |
| Chrome / Edge | Últimas 2 versiones principales |
| Firefox | Últimas 2 versiones principales |
| Safari | Las últimas 2 versiones principales (macOS y iOS) |

El paquete no se transfiere a ES5; si necesita soportar navegadores antiguos,
añadir su propia tubería de transpilación. Construir herramientas requiere Node.js 18 o
más reciente (campo `engines` en `package.json`).

Para los consumidores de TypeScript, las declaraciones de tipo se envían a `types/swq.d.ts`:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

La biblioteca es solo para el navegador: importar la entrada npm en Node/SSR sin un DOM
no se inicia automáticamente (la referencia DOM está guardada), pero `SWQ.init` requiere
Un verdadero `document`. Tratar el uso del navegador como el contrato soportado.

<a id="license"></a>
## Licencia

Licencia MIT - ver archivo de licencia para más detalles.

<a id="contributing"></a>
## Contribución

¡Las contribuciones son bienvenidas! Por favor, siéntase libre de presentar una solicitud de retirada.
