# Vue.js Learning Roadmap

A structured learning repository for mastering JavaScript, TypeScript, Vue 3, and the modern frontend ecosystem, from fundamentals to advanced engineering practices.

## Learning Objectives

- Build a solid understanding of JavaScript, browser behavior, and TypeScript.
- Master Vue 3, including its Composition API, reactivity system, and rendering internals.
- Build, test, and optimize maintainable frontend applications.
- Develop practical skills in Nuxt 4, frontend architecture, and technical leadership.

## Roadmap

See [ROADMAP.md](./ROADMAP.md) for the full curriculum and progress checklist.

| Phase | Focus |
| --- | --- |
| 01 | JavaScript Fundamentals & Advanced |
| 02 | Browser & Web Fundamentals |
| 03 | TypeScript Fundamentals & Advanced |
| 04 | Vue Fundamentals |
| 05 | Component Fundamentals |
| 06 | Advanced Vue & Vue Internals |
| 07 | Vue Ecosystem |
| 08 | Testing & Code Quality |
| 09 | Performance Optimization |
| 10 | Nuxt 4 |
| 11 | Frontend Architecture |
| 12 | Production & Technical Leadership |

## Planned Repository Structure

Folders are created incrementally as lessons are started. The structure below is a plan, not a list of existing files.

```text
vue-learning-roadmap/
├── README.md
├── ROADMAP.md
├── .gitignore
├── 01-javascript/
├── 02-browser-and-web/
├── 03-typescript/
├── 04-vue-fundamentals/
├── 05-component-fundamentals/
├── 06-advanced-vue/
├── 07-vue-ecosystem/
├── 08-testing-and-code-quality/
├── 09-performance-optimization/
├── 10-nuxt/
├── 11-frontend-architecture/
├── 12-production-and-leadership/
└── projects/
```

### Lesson Structure

```text
01-javascript/
├── README.md
└── 01-scope-hoisting-closure/
    ├── README.md
    ├── hands-on/
    │   ├── 01-scope.js
    │   ├── 02-hoisting.js
    │   └── 03-closure.js
    ├── exercises/       # Optional
    └── assessment/      # Optional
```

- Each phase has a numbered directory.
- Each lesson has a numbered, kebab-case directory.
- Lesson notes are written in English in a lesson-level README.
- Standalone examples live in `hands-on/`.
- Use a shared `playground/` for a phase or related lessons when a framework or build tool is required.
- Independent applications live in `projects/`.
- Do not create projects or install dependencies until they are needed.

## Getting Started

Prerequisites for the first phase: Git, Node.js, and a code editor. No dependencies are required for the initial standalone JavaScript examples.

Initialize a new local repository if one does not already exist:

```bash
git init -b main
git add README.md ROADMAP.md .gitignore
git commit -m "chore: initialize learning repository"
```

Create the first lesson directory:

```bash
mkdir -p 01-javascript/01-scope-hoisting-closure/hands-on
```

Once the first example has been created, run it from the repository root:

```bash
node 01-javascript/01-scope-hoisting-closure/hands-on/01-scope.js
```

For later playgrounds or projects, follow their local README for installation and execution. Commit package manifests and lockfiles; do not commit installed dependencies, generated output, or secrets.

## Learning Workflow

1. **Theory:** Learn the definition, purpose, and core concepts.
2. **Deep Dive:** Understand the underlying implementation and limitations.
3. **Hands-on:** Write and run examples independently.
4. **Common Mistakes:** Explore failure cases, debugging, and best practices.
5. **Assessment:** Answer knowledge questions, predict code output, or solve exercises.
6. **Application:** Apply the topic to practical frontend problems.
7. **Documentation:** Record key takeaways in English, update the roadmap, and commit the changes.

### Definition of Done

A lesson is complete when the learner can:

- Explain the concept in their own words.
- Write and explain working code without copying a solution.
- Identify and fix common related mistakes.
- Explain when to use and when to avoid the technique.
- Score at least 80% on the applicable assessment.
- Save the notes and hands-on code and update the roadmap checklist.

Review weak areas before moving on. Progress is based on understanding rather than a fixed schedule.

## Lesson Notes Template

Use the following headings where relevant; omit sections that do not apply.

```markdown
# Lesson Title

## Overview

## Core Concepts

## How It Works

## Syntax & Examples

## Common Mistakes

## Best Practices

## Real-world Use Cases

## Application in Vue.js

## Hands-on

## Knowledge Assessment

## Key Takeaways

## References
```

## Git Workflow

Keep completed learning work on `main`. Use temporary branches for larger features, experiments, or refactoring when useful, then merge and remove them when finished.

Examples of Conventional Commits:

```text
docs(javascript): add scope and hoisting notes
feat(javascript): add closure examples
test(vue): add component interaction tests
refactor(vue): extract reusable composable
docs(roadmap): update learning progress
```

## Learning References

- [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [MDN Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Vue Guide](https://vuejs.org/guide/introduction.html)
- [Vue Core Source Code](https://github.com/vuejs/core)
- [Vue Router](https://router.vuejs.org/)
- [Pinia](https://pinia.vuejs.org/)
- [Vite](https://vite.dev/)
- [Vitest](https://vitest.dev/)
- [Vue Test Utils](https://test-utils.vuejs.org/)
- [Playwright](https://playwright.dev/)
- [Nuxt](https://nuxt.com/)
- [web.dev](https://web.dev/)