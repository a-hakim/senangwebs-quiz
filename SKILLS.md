---
name: senangwebs-quiz
description: Interactive quizzes with 5 question types, 3 feedback modes, timers, navigation, and auto-generated UI from data attributes.
version: 1.0.3
package: senangwebs-quiz
---

# SenangWebs Quiz (SWQ)

## Quick Reference

- **Purpose**: Declarative quiz engine with multiple question types and feedback modes
- **Entry**: `src/js/swq.js` → `dist/swq.min.js` (main), `dist/swq.js`, `dist/swq.css`, `dist/swq.min.css`
- **Global**: `SWQ`
- **Types**: `types/swq.d.ts`
- **Dependencies**: none
- **Scripts**: `npm test`, `npm run build`, `npm run dev`, `npm run prepack`

## Workflow

Work from the repository root. Read `README.md`, `package.json`, and the source files you will touch before editing. Match existing patterns and the `swq-` CSS prefix.

## HTML Data Attributes

### Quiz container
| Attribute | Values |
|---|---|
| `data-swq-quiz` | flag (required) |
| `data-swq-feedback-mode` | `"standard"` (at end), `"immediate"` (after each), `"retry"` (until correct) |
| `data-swq-allow-back` | `true` / `false` |
| `data-swq-allow-skip` | `true` / `false` |
| `data-swq-timer` | seconds (optional countdown) |

### Question
| Attribute | Values |
|---|---|
| `data-swq-question-id` | unique identifier |
| `data-swq-type` | `"choice"`, `"select-multiple"`, `"true/false"` / `"boolean"`, `"text"`, `"number"` |
| `data-swq-answer` | correct answer |
| `data-swq-options` | JSON array of options (for choice/select-multiple) |

## JavaScript API

```js
const quizzes = SWQ.init('[data-swq-quiz]', options)
const quiz = quizzes[0]
quiz.reset()             // restart quiz
quiz.destroy()           // cleanup
```

### Callbacks
`onStart`, `onQuestionChange`, `onComplete`

## Focus Areas

- 5 question types: choice (single select), multiple select, true/false, text input, number input
- 3 feedback modes: standard (score at end), immediate (correct/incorrect after each), retry (must answer correctly to proceed)
- Auto-generated UI from data attributes (CSP compatible — no inline handlers)
- Optional countdown timer per quiz
- Back/skip navigation with configurable permissions
- Scoring calculation per feedback mode
- CSS classes: `swq-question`, `swq-option`, `swq-correct`, `swq-incorrect`

## Implementation Guidance

- Preserve backward compatibility for all attributes and CSS classes
- CSP safety: use `addEventListener`, never inline `onclick`
- Form safety: generated buttons must use `type="button"`
- Validate data attributes at init: warn on missing required fields
- Test all 5 question types with each feedback mode combination
- Timer behavior: the timer is per quiz. One deadline is set when the quiz starts, it keeps running across question changes, and expiry ends the quiz with `time_up`. Invalid or negative values disable the timer with a warning

## Validation

```bash
npm run build
npm run dev     # browser verification
npm test        # runs the build, then the node --test regression tests
```

Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.
