# Vue.js Learning Roadmap

## Progress and Study Rules

- Follow the phases in order; skip or shorten a topic only after demonstrating mastery.
- Check a topic only after completing the relevant notes, practice, and assessment.
- Use at least 80% as the assessment target.
- Create phase and lesson folders as needed.
- Use Vue 3 Composition API, TypeScript, and `<script setup>` as the primary Vue workflow; learn Options API for maintenance.
- Use the suggested hands-on work to reinforce each phase.
- Current lesson: **Phase 01 — Lesson 01: Scope, Hoisting & Closure**.

## Phase Index

| Phase | Directory | Focus | Status |
| --- | --- | --- | --- |
| 01 | `01-javascript/` | JavaScript Fundamentals & Advanced | In progress |
| 02 | `02-browser-and-web/` | Browser & Web Fundamentals | Not started |
| 03 | `03-typescript/` | TypeScript Fundamentals & Advanced | Not started |
| 04 | `04-vue-fundamentals/` | Vue Fundamentals | Not started |
| 05 | `05-component-fundamentals/` | Component Fundamentals | Not started |
| 06 | `06-advanced-vue/` | Advanced Vue & Vue Internals | Not started |
| 07 | `07-vue-ecosystem/` | Vue Ecosystem | Not started |
| 08 | `08-testing-and-code-quality/` | Testing & Code Quality | Not started |
| 09 | `09-performance-optimization/` | Performance Optimization | Not started |
| 10 | `10-nuxt/` | Nuxt 4 | Not started |
| 11 | `11-frontend-architecture/` | Frontend Architecture | Not started |
| 12 | `12-production-and-leadership/` | Production & Technical Leadership | Not started |

## Phase 01 — JavaScript Fundamentals & Advanced

**Goal:** Understand the JavaScript runtime and language mechanisms that Vue relies on.

- [ ] 01. Scope, Hoisting & Closure
  - [x] Global, function, block, and module scope
  - [x] Lexical scope, scope chain, and variable shadowing
  - [x] `var`, `let`, and `const`
  - [ ] Hoisting and Temporal Dead Zone (TDZ)
  - [ ] Closures and applications in Vue composables
- [ ] 02. Execution Context & Call Stack
  - [ ] Global and function execution contexts
  - [ ] Creation and execution phases; lexical environments
  - [ ] Call stack, recursion, and stack overflow
  - [ ] `this` and function invocation; arrow functions
- [ ] 03. Data Types & Reference Types
  - [ ] Primitive values and objects
  - [ ] Value assignment, object identity, and passing arguments
  - [ ] Type coercion, truthiness, equality, nullish values
- [ ] 04. Shallow Copy & Deep Copy
  - [ ] Spread, Object.assign, and shallow copying
  - [ ] Structured cloning and JSON-based cloning limitations
  - [ ] Object mutation and immutability
- [ ] 05. Object, Array, Map & Set
  - [ ] Object properties, prototypes, and inheritance
  - [ ] Array methods and mutation vs. non-mutation
  - [ ] Map, Set, WeakMap, and WeakSet
- [ ] 06. Destructuring, Spread & Rest
  - [ ] Object and array destructuring, defaults, and renaming
  - [ ] Spread syntax and rest parameters
- [ ] 07. ES Modules
  - [ ] Named and default exports
  - [ ] Static and dynamic imports
  - [ ] Module scope and live bindings
  - [ ] ES Modules vs. CommonJS
- [ ] 08. Higher-order Functions
  - [ ] First-class functions and callbacks
  - [ ] map, filter, reduce, and function composition
  - [ ] Pure functions and side effects
- [ ] 09. Promise & Async/Await
  - [ ] Promise states, chaining, and error propagation
  - [ ] async/await and try/catch
  - [ ] Promise.all, allSettled, race, and any
  - [ ] Sequential vs. concurrent operations
- [ ] 10. Event Loop, Microtask & Macrotask
  - [ ] Synchronous execution and the event loop
  - [ ] Tasks (macrotasks) and microtasks
  - [ ] Timers, promise callbacks, and output prediction
- [ ] 11. Proxy & Reflect
  - [ ] Proxy traps, Reflect operations, and receivers
  - [ ] Intercepting reads, writes, and deletions
  - [ ] Foundations of Vue reactivity
- [ ] 12. Garbage Collection & Memory Management
  - [ ] Reachability, object lifetimes, and garbage collection
  - [ ] Common memory leaks and weak references
- [ ] 13. Debounce & Throttle
  - [ ] Debounce vs. throttle
  - [ ] Timer management, cancellation, and practical use cases

**Hands-on:** Implement a basic reactive object with Proxy and Reflect, and create reusable debounce and throttle utilities.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 02 — Browser & Web Fundamentals

**Goal:** Understand the environment in which frontend applications execute.

### DOM & Events
- [ ] DOM tree, selectors, and DOM manipulation
- [ ] Event listeners and event objects
- [ ] Event bubbling, capturing, propagation, and delegation
- [ ] Default browser actions and form events
- [ ] HTML semantics, forms, and basic CSS layout (Flexbox and Grid)

### Browser Rendering
- [ ] HTML and CSS parsing, DOM and CSSOM
- [ ] Render tree, layout, paint, and compositing
- [ ] Reflow vs. repaint and layout thrashing
- [ ] requestAnimationFrame and the browser event loop
- [ ] Browser DevTools fundamentals

### Network & Storage
- [ ] HTTP methods, status codes, headers, and request lifecycle
- [ ] Fetch API, aborting requests, and JSON
- [ ] Same-origin policy and CORS
- [ ] Cookies, localStorage, sessionStorage, and IndexedDB
- [ ] Browser caching fundamentals

**Hands-on:** Build a vanilla JavaScript page with event delegation, API fetching, and local storage; inspect rendering and network activity.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 03 — TypeScript Fundamentals & Advanced

**Goal:** Understand static typing and design type-safe frontend code.

### TypeScript Language Fundamentals
- [ ] Type system, compilation, and type erasure
- [ ] Primitive types, arrays, tuples, enums, and literal types
- [ ] any, unknown, never, and void
- [ ] Interface vs. type alias
- [ ] Object types, optional properties, and readonly
- [ ] Function types, parameters, return types, and overloads
- [ ] Union and intersection types
- [ ] Type inference, annotations, and assertions
- [ ] Type narrowing, type guards, and discriminated unions
- [ ] Nullability and strict null checks

### Generics & Type Design
- [ ] Generic types and functions
- [ ] Generic constraints, defaults, and inference
- [ ] keyof, typeof, and indexed access types
- [ ] Utility types: Partial, Required, Readonly, Pick, Omit, Record, and ReturnType
- [ ] Mapped types and conditional types
- [ ] infer and template literal types
- [ ] Structural typing, assignability, and variance

### Modules, Configuration & Best Practices
- [ ] Declaration files and module augmentation
- [ ] tsconfig, strict mode, and module resolution
- [ ] Type-safe API contracts and runtime validation boundaries
- [ ] Type design, avoiding unsafe assertions, and minimizing any

**Hands-on:** Build a type-safe API client and data model using generics, discriminated unions, and utility types.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 04 — Vue Fundamentals

**Goal:** Build a solid foundation in Vue 3.

### Introduction & Setup
- [ ] What is Vue.js? Declarative rendering and progressive adoption
- [ ] Vue application instance and createApp
- [ ] Single File Components (SFC)
- [ ] Options API vs. Composition API
- [ ] Vite and Vue project structure
- [ ] script setup and TypeScript basics in Vue

### Template Syntax & Directives
- [ ] Text interpolation and expressions
- [ ] v-bind
- [ ] v-on
- [ ] v-if, v-else-if, v-else, and v-show
- [ ] v-for and key
- [ ] v-model and form bindings
- [ ] v-html, v-text, v-once, and v-pre
- [ ] Class and style bindings
- [ ] Event and form modifiers

### Reactivity Fundamentals
- [ ] ref()
- [ ] reactive()
- [ ] computed()
- [ ] watch()
- [ ] watchEffect()
- [ ] Template ref unwrapping and reactive state limitations
- [ ] nextTick()

**Hands-on:** Build a task management app with form input, search, filtering, and sorting.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 05 — Component Fundamentals

**Goal:** Build reusable components with clear contracts and lifecycle management.

### Component Communication
- [ ] Component registration
- [ ] Props, defaults, validation, and typed defineProps
- [ ] Emits, custom events, and typed defineEmits
- [ ] Component v-model and defineModel
- [ ] One-way data flow
- [ ] Fallthrough attributes
- [ ] Provide and inject, including typed InjectionKey

### Component Composition
- [ ] Default and named slots
- [ ] Scoped slots
- [ ] Template refs and defineExpose
- [ ] Dynamic components
- [ ] Async components
- [ ] KeepAlive
- [ ] Teleport
- [ ] Transition and TransitionGroup

### Lifecycle
- [ ] onBeforeMount and onMounted
- [ ] onBeforeUpdate and onUpdated
- [ ] onBeforeUnmount and onUnmounted
- [ ] onActivated and onDeactivated
- [ ] Lifecycle cleanup and side-effect management

**Hands-on:** Build reusable Input, Select, Radio, Modal, Table, and Dynamic Form components.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 06 — Advanced Vue & Vue Internals

**Goal:** Understand Vue implementation mechanisms and advanced Composition API design.

### Advanced Composition API
- [ ] Composable design and typed composables
- [ ] Stateful vs. stateless composables
- [ ] toRef and toRefs
- [ ] toValue and unref
- [ ] readonly and shallowReadonly
- [ ] shallowRef and shallowReactive
- [ ] markRaw and toRaw
- [ ] customRef
- [ ] effectScope and onScopeDispose
- [ ] Advanced watch options and cleanup

### Reactivity Internals
- [ ] Dependency tracking
- [ ] track and trigger concepts
- [ ] Reactive effects
- [ ] Computed caching
- [ ] Scheduler and batched updates
- [ ] Watch flush timing
- [ ] Reactivity limitations

### Rendering Mechanism
- [ ] Virtual DOM and VNodes
- [ ] Template compiler
- [ ] Render functions and h()
- [ ] Mounting and patching
- [ ] Diffing and key behavior
- [ ] Patch flags and block tree
- [ ] Static hoisting and compiler optimizations

### Advanced Features
- [ ] Custom directives
- [ ] Vue plugins
- [ ] Suspense and its limitations
- [ ] Error handling and onErrorCaptured
- [ ] Advanced TypeScript with Composition API and generic components

**Hands-on:** Implement simplified versions of ref, reactive, computed, and effect; compare behavior with Vue.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 07 — Vue Ecosystem

**Goal:** Build complete applications with routing, shared state, and API integration.

### Vue Router
- [ ] Route configuration
- [ ] Dynamic routes and nested routes
- [ ] Route params and query
- [ ] Navigation guards
- [ ] Route meta
- [ ] Lazy loading routes
- [ ] Navigation failures

### Pinia
- [ ] State, getters, and actions
- [ ] Setup stores vs. options stores
- [ ] storeToRefs
- [ ] Store composition
- [ ] Store plugins
- [ ] State persistence
- [ ] Local state vs. global state

### API & Server State
- [ ] Fetch API vs. Axios
- [ ] API service layer
- [ ] Request and response interceptors
- [ ] Loading and error handling
- [ ] Request cancellation and race conditions
- [ ] Caching and request deduplication
- [ ] Pagination and infinite scrolling
- [ ] TanStack Query for Vue

**Hands-on:** Build an employee management application with CRUD, authentication, pagination, and authorization.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 08 — Testing & Code Quality

**Goal:** Build testable frontend applications and prevent regressions.

### Testing Fundamentals
- [ ] Unit, integration, and end-to-end testing
- [ ] Testing pyramid and test strategy
- [ ] Arrange, Act, Assert
- [ ] Black-box vs. white-box testing
- [ ] Mocks, stubs, and spies

### Vitest
- [ ] Test configuration
- [ ] Assertions and matchers
- [ ] Test hooks
- [ ] vi.fn and vi.spyOn
- [ ] Module mocking
- [ ] Fake timers
- [ ] Async testing
- [ ] Code coverage

### Vue Test Utils
- [ ] mount and shallowMount
- [ ] Testing props and emits
- [ ] Testing slots
- [ ] Testing user interactions
- [ ] Testing composables
- [ ] Testing Pinia and Router
- [ ] Testing async components
- [ ] Testing lifecycle and cleanup

### E2E & Code Quality
- [ ] Playwright fundamentals
- [ ] Testing user flows and regression cases
- [ ] ESLint and Prettier
- [ ] Vue type checking
- [ ] Git hooks

**Hands-on:** Write unit, integration, and E2E tests for a dynamic form builder.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 09 — Performance Optimization

**Goal:** Measure, diagnose, and improve frontend performance.

### Rendering Performance
- [ ] Vue DevTools and Chrome Performance
- [ ] Unnecessary component updates
- [ ] Props stability and computed stability
- [ ] v-once and v-memo
- [ ] Large-list virtualization
- [ ] Large reactive data structures

### Loading Performance
- [ ] Code splitting
- [ ] Tree shaking
- [ ] Lazy loading and dynamic imports
- [ ] Bundle analysis
- [ ] Image and asset optimization
- [ ] Core Web Vitals

### Memory & Network
- [ ] Memory leak detection
- [ ] Event listener cleanup
- [ ] Timer and subscription cleanup
- [ ] Request optimization
- [ ] Performance profiling and baseline measurement
- [ ] Performance regression testing

**Hands-on:** Profile a table with 10,000 records, optimize it, and compare before-and-after metrics.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 10 — Nuxt 4

**Goal:** Understand Nuxt application architecture and rendering strategies.

### Nuxt Fundamentals
- [ ] Nuxt 4 project structure
- [ ] File-based routing
- [ ] Layouts
- [ ] Auto imports and Nuxt components
- [ ] Route middleware
- [ ] Nuxt plugins
- [ ] Runtime config

### Rendering Strategies
- [ ] Client-side rendering (CSR)
- [ ] Server-side rendering (SSR)
- [ ] Static site generation (SSG)
- [ ] Hybrid rendering
- [ ] Hydration and hydration mismatches
- [ ] Universal code and environment boundaries

### Data Fetching & State
- [ ] useFetch
- [ ] useAsyncData
- [ ] $fetch
- [ ] useState
- [ ] SSR-friendly state management
- [ ] Payload and data serialization
- [ ] Data caching

### Server & Production
- [ ] Nitro engine
- [ ] Server routes and API handlers
- [ ] Server middleware
- [ ] Route rules
- [ ] Nuxt modules and layers
- [ ] SEO and useHead
- [ ] Nuxt testing
- [ ] Deployment

**Hands-on:** Build a Nuxt 4 application with SSR, authentication, API routes, and hydration-safe state.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 11 — Frontend Architecture

**Goal:** Design scalable, maintainable frontend systems.

### Application Architecture
- [ ] Separation of concerns
- [ ] SOLID principles in frontend development
- [ ] Feature-based architecture
- [ ] Layered architecture
- [ ] Dependency management
- [ ] Domain logic vs. UI logic
- [ ] Scalable folder structure
- [ ] Workspace and monorepo trade-offs

### Design Patterns
- [ ] Container and presentational components
- [ ] Headless components
- [ ] Compound components
- [ ] Controlled and uncontrolled components
- [ ] Adapter pattern
- [ ] Strategy pattern
- [ ] Factory pattern
- [ ] Dependency injection

### Reusable Systems
- [ ] Design systems
- [ ] Component libraries
- [ ] Dynamic form architecture
- [ ] Schema-driven UI
- [ ] Form validation architecture
- [ ] Internationalization (i18n)
- [ ] Accessibility (a11y)
- [ ] Role-based access control and server-side authorization boundaries

### Maintainability
- [ ] Refactoring strategies
- [ ] Managing technical debt
- [ ] Backward compatibility
- [ ] Legacy code migration
- [ ] Architecture Decision Records (ADRs)

**Hands-on:** Design an original schema-driven meeting record form builder with reusable fields, responsive layouts, and automated tests.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Phase 12 — Production & Technical Leadership

**Goal:** Take technical ownership of frontend modules and production applications.

### Frontend Security
- [ ] Cross-site scripting (XSS)
- [ ] Cross-site request forgery (CSRF)
- [ ] Content Security Policy (CSP)
- [ ] Authentication vs. authorization
- [ ] Token and cookie security
- [ ] Dependency security

### Production Engineering
- [ ] Environment configuration
- [ ] Build and deployment
- [ ] Docker fundamentals
- [ ] CI/CD pipeline
- [ ] Error tracking and monitoring
- [ ] Logging and observability
- [ ] Rollback strategy

### Technical Leadership
- [ ] Requirement analysis
- [ ] Technical design
- [ ] Impact analysis
- [ ] Technical estimation
- [ ] Code review
- [ ] Risk assessment
- [ ] Technical documentation
- [ ] Mentoring and coding standards

**Hands-on:** Write a technical design, estimate the implementation, define a test strategy, review the implementation, and document the deployment and rollback plan.

- [ ] Complete phase hands-on
- [ ] Pass phase assessment
- [ ] Review and document key takeaways

## Project Milestones

Create independent projects only when needed. Reuse existing code or a shared playground when appropriate.

- [ ] Task management — Vue fundamentals
- [ ] Component library — reusable components
- [ ] Employee management — routing, state, and API integration
- [ ] Dynamic form builder — composables, testing, performance, and architecture
- [ ] Nuxt application — SSR, server routes, and deployment
- [ ] Production readiness — security, CI/CD, monitoring, and technical documentation