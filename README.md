# Vue + Quasar Component Playground

A sandbox of reusable **Vue 3 + Quasar** UI components and prototypes, built while designing the interactive quiz and content features of the [Hafifon training platform](https://github.com/nlnl03/hafifon). Each component explores a specific interaction pattern before it was integrated into a real project.

## What's Inside

### Quiz engine prototypes
- **`mainQuiz.vue`** – a one-question-at-a-time quiz that renders several question types: multiple choice, checkboxes, drag-and-drop, and drag-and-drop into a table
- **`quizDragDrop.vue`** – drag words from a word bank into answer slots using the native HTML5 Drag and Drop API (with Quasar's `v-mutation` directive)
- **`quizUpdatedDrag.vue`** – the same interaction rebuilt with `vuedraggable` (SortableJS)
- **`drawLineQuiz.vue`** – a "connect the matching pairs" question drawn on an HTML `<canvas>`
- **`beforeQuiz.vue`** – pre-quiz instructions screen

### UI components
- **`EventTimeline.vue`** – vertical event timeline (`q-timeline`)
- **`CarouselMessages.vue`** – auto-rotating messages carousel (`q-carousel`)
- **`table.vue` / `sortTable.vue`** – sortable data tables with toggle columns (`q-table`)
- **`expandItemsExample.vue`** – expandable list items

### Forms
- **`ExamsForm.vue`** – an exam-builder form (`q-form`, `q-input`, `q-select`); sample exam data lives in `db.json`

## Tech Stack

- Vue 3, Vue Router 4
- Quasar 2 (with RTL support via `postcss-rtlcss`)
- vuedraggable 4
- Konva / vue-konva, vue-signature-pad, vue-marquee-text-component (installed for experiments)
- Vue CLI, Babel, ESLint

## Getting Started

Requires **Node.js 16+**.

```bash
npm install
npm run serve        # development server with hot reload
npm run build        # production build
npm run lint         # lint and fix files
```

## Author

**Noam Lavi** · [GitHub](https://github.com/nlnl03)
