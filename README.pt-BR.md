# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

Uma biblioteca de JavaScript leve e flexível para criar questionários interativos com vários tipos de perguntas, modos de feedback configuráveis e geração de UI embutida.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## Características

- **Tipos de perguntas múltiplas:** Escolha (seleção única), seleção múltipla, true/false (ou `boolean`), entrada de texto e entrada de números
- **Três modos de feedback:**
  - **Standard** - Mostre todos os comentários na conclusão do questionário, com uma revisão da resposta por pergunta
  - **Imediatamente** - Mostre o feedback após cada pergunta, e depois continue com um **Continuar** passo
  - **Retry** - Permitir que os usuários tentem novamente respostas incorretas até que as tenham corretas
- **Construído em Timer:**Tímero de contagem regressiva opcional com terminação automática do questionário; submissões após o prazo são rejeitadas
- **Controls de navegação:** Configurabilidade back/previous navegação e saltos de perguntas; os rascunhos não enviados são preservados ao navegar de volta
- **AGeneração automática de interfaces de usuários:** Cria interfaces completas de perguntas a partir de atributos de dados simples
- **Fallback Controls:** Automaticamente gera cada controle faltante de forma independente (Next, Previous, Skip) para que cada configuração tenha um caminho de conclusão
- **Flexível Integração:** Funciona com estruturas HTML existentes ou gera tudo automaticamente
- **Modern Styling:** CSS limpo e responsivo com classes personalizáveis
- **Validação de respostas inteligentes:** Texto insensivel ao caso, correspondência com ambos os lados cortados, comparação numérica rigorosa, nativo `true`/`false` respostas, e respostas de matriz para múltiplos selecionar
- **Resultados abrangentes:**Cotação pormenorizada com cálculo de percentagem, rastreamento de razões de conclusão e revisão das respostas no final da pergunta
- **Quiz Ciclo de vida:** `reset()` para retomar um questionário; `destroy()` restaura a marcação original para que o recipiente possa ser reiniciado
- **CSP Compatível:** Nenhum gerenciador de eventos inline - funciona sob a Política de Segurança de Conteúdo (nota: os dados da pergunta são apresentados como texto simples, o que também evita violações de tipos de confiança)
- **Acessível por padrão:** Etiquetas e semântica de grupo para entradas geradas, regiões ao vivo para feedback e resultados, e foco movido em mudanças de pergunta

<a id="quick-start"></a>
## Começo rápido

1. **Incluir os arquivos:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **Cria um questionário mínimo:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

A biblioteca inicializa automaticamente a carga da página e gera todos os elementos de interface necessários.

<a id="installation--build"></a>
## Instalação e construção

<a id="using-cdn-quickest-start"></a>
### Usando CDN (Começo Mais Rápido)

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

Aplique uma versão concreta nas páginas de produção para que as páginas implantadas nunca recebam um
Uma versão diferente sem um comunicado de pedido.

**N CDN alternativos: **

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### Construção local

```bash
npm install
npm run build
npm test
```

Exporta todos os quatro arquivos para `dist/`:
- `swq.js` / `swq.css` -- não minimizado com mapas de origem (desenvolvimento)
- `swq.min.js` / `swq.min.css` -- minificada (produção)

<a id="quiz-configuration"></a>
## Configuração do questionário

Configurar o comportamento do questionário usando atributos de dados no recipiente principal:

| Atributo                | Valores                           | Default    | Descrição                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | necessária   | Marque o recipiente de questionário            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | Quando mostrar feedback               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | Habilitar a navegação de perguntas anteriores |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | Permitir que as perguntas sejam ignoradas            |
| `data-swq-timer`         | número (segundos)                 | `0`        | Limite de tempo do questionário (0 = sem temporizador)      |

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
## Tipos de perguntas

<a id="1-multiple-choice-single-answer"></a>
### 1. Opção múltipla (resposta única)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. Multiples Select (Múltiples Respostas)

A resposta pode ser separada por vírgula ou uma matriz JSON:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

Use o alias `true/false` ou `boolean`:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. Introdução de texto (Insensibilidade ao caso)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. Número de entrada

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## Modos de feedback explicados

<a id="standard-mode-default"></a>
### Modo padrão (default)

- Nenhum feedback mostrado durante o teste
- Todos os resultados exibidos na conclusão, incluindo uma revisão de respostas por pergunta (a sua resposta, a resposta correta, omitida)
- Perguntas marcadas como correct/incorrect no final

<a id="drafts-and-submitted-answers"></a>
### Projetos e respostas apresentadas

As respostas digitadas ou selecionadas são mantidas como rascunhos quando você navegar para trás, e são
Separar-se das respostas apresentadas até à apresentação da pergunta. Um saltou
As perguntas não têm resposta.

<a id="security-boundary"></a>
### Limite de segurança

Este é um motor de questionário do lado do cliente: respostas corretas e estado de pontuação são
visível no navegador. Isso é bom para aprendizagem casual e autoavaliação.
Se os resultados determinarem certificados, pagamentos, acesso ou exame de autoridade
resultados, fazer perguntas, aplicar prazos e classificar em um servidor; nunca
Confia numa pontuação reportada pelo cliente.

<a id="immediate-mode"></a>
### Modo imediato

- Feedback mostrado após cada resposta apresentada
- O botão principal torna-se **Continue**; a próxima pergunta aparece apenas depois de clicar nela
- Entrada desativada após a resposta

<a id="retry-mode"></a>
### Modo de Reprovação

- Feedback mostrado imediatamente
- As respostas incorretas podem ser tentadas novamente
- Tem de obter a resposta correta para continuar.

<a id="custom-ui-elements"></a>
## Elementos de UI personalizados

SWQ gera cada controle faltante de forma independente, portanto, qualquer subconjunto de custom
Os controles mantêm um caminho de conclusão:

- Se o `Next` estiver ausente, é sempre gerado.
- Se o `Previous` estiver ausente e o `data-swq-allow-back` for definido, é gerado.
- Se o `Skip` estiver ausente e o `data-swq-allow-skip` for definido, é gerado.
- Um botão de verificação e resposta personalizado verifica a resposta atual sem avançar.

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

Os controles gerados usam `type="button"`, de modo que um questionário pode ser incorporado dentro de um
Formulário sem clics de navegação no envio do formulário. Usar o mesmo tipo para
controles personalizados.

<a id="javascript-api"></a>
## API do JavaScript

<a id="programmatic-initialization"></a>
### Inicialização programática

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
### Perguntas Programáticas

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

Perguntas inválidas (id/text/type/answer faltante, tipo desconhecido, identidades duplicadas)
Não é possível verificar se o conteúdo da consola é
mensagem de erro em vez de falha.

<a id="instance-methods"></a>
### Métodos de instância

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
### Recall de eventos

| Recuperação           | Parâmetros          | Descrição                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | Chamado quando o questionário começa      |
| `onQuestionChange` | `question`, `index` | Chamado quando a pergunta muda |
| `onComplete`       | `results`           | Chamado quando o questionário termina        |

Resultados estrutura do objeto:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## Estilo e personalização

<a id="key-css-classes"></a>
### Classificações CSS-chave

| Classe                    | Descrição                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | Container opcional para estilo de escopo |
| `.swq-question`          | Container de perguntas individual      |
| `.swq-question-text`     | Estilo do texto de pergunta              |
| `.swq-options-container` | Container para opções de resposta       |
| `.swq-option`            | Opção individual (radio/checkbox) |
| `.swq-input`             | Text/number campos de entrada           |
| `.swq-feedback`          | Área de mensagem de feedback              |
| `.swq-correct`           | Aplicado às respostas corretas         |
| `.swq-incorrect`         | Aplicado a respostas incorretas       |
| `.swq-active`            | Questão atualmente visível         |
| `.swq-hidden`            | Esconde um elemento (`display: none`) |
| `.swq-controls-default`  | Container de botões padrão           |
| `.swq-results-default`   | Exibição de resultados padrão            |
| `.swq-result-summary`    | Cartão de resumo dos resultados               |

<a id="custom-styling-example"></a>
### Exemplo de estilo personalizado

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
## Resposta lógica de validação

| Tipo            | Validação                                              |
| --------------- | ------------------------------------------------------- |
| **escolha**      | Combinação exacta de cadeia no valor selecionado                    |
| **true/false**  | A correspondência não sensível ao caso (`"True"`, `"true"`, `true`, `1` são equivalentes) |
| **boolean**     | Alias para `true/false`; booleanos nativos aceitos        |
| **seleção múltipla** | Comparação independente de ordem; as respostas podem ser uma matriz JSON, uma matriz nativa ou separada por vírgula; ambos os lados são cortados |
| **texto**        | Combinação insensível ao caso; espaço branco recortado **ambos** As respostas apresentadas e esperadas |
| **number**      | Comparação numérica rigorosa (`"10"` = `"10.0"` = `10`Valores deformados, tais como: `"10abc"` nunca coincidem); `0` É uma resposta válida. |

As perguntas não respondidas nunca podem ser marcadas corretamente.

<a id="examples"></a>
## Exemplos

Verifique o diretório `examples/` para obter implementações completas:

| Arquivo | Modo | Características apresentadas |
| ---- | ---- | ------------------ |
| `minimal.html` | Retry + Timer | Instalação mínima, interfaz de interface gerada automaticamente |
| `custom-ui.html` | Tente de novo | Todos os tipos de perguntas, Tailwind CSS, botões personalizados |
| `timed-quiz.html` | Padrão + Timer | Pressão de contagem, salto permitido, Malaisia trivia |
| `js-api.html` | Imediatamente | API JavaScript completo, chamada de eventos, registro de eventos ao vivo, `boolean` tipo, respostas de matriz JSON |
| `education-quiz.html` | Padrão + Timer | Simulação do exame (não) back/skip), questões do SPM Sejarah |
| `food-culture.html` | Retry + Back + Skip | `reset()` &amp; apos; `destroy()` Demo, `boolean` Tipo, estilo personalizado |

<a id="browser-support"></a>
## Suporte de navegador

| Browser | Apoio |
| ------- | ------- |
| Chrome / Edge | Últimas 2 versões principais |
| Firefox | Últimas 2 versões principais |
| Safari | Últimas 2 versões principais (macOS e iOS) |

O pacote não é transposto para ES5; se precisar de suportar navegadores antigos,
Adicionar o seu próprio canal de transpilação. Construir ferramentas requer Node.js 18 ou
mais recente (campo `engines` em `package.json`).

Para os consumidores do TypeScript, as declarações de tipo são enviadas ao `types/swq.d.ts`:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

A biblioteca é apenas para navegador: importar a entrada npm em Node/SSR sem um DOM
não será auto-inicializado (a referência DOM é guardada), mas `SWQ.init` requer
Um verdadeiro `document`. Tratar o uso do navegador como o contrato suportado.

<a id="license"></a>
## Licença

Licença MIT - ver arquivo LICENSE para detalhes.

<a id="contributing"></a>
## Contribuição

As contribuições são bem-vindas! Por favor, sinta-se à vontade para apresentar um pedido de retirada.
