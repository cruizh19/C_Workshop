# Super Calculator

## Project overview

A beginner-friendly calculator web app built with Angular 19. It exists for
**teaching purposes** — it introduces newcomers to Angular standalone
components, template bindings (event + interpolation), conditional CSS classes,
and unit testing with Karma/Jasmine.

The whole app is a single root component that renders a classic calculator
(digits, `+ − × ÷`, `=`, clear, sign toggle, percent) plus a light/dark theme
toggle.

## Tech stack

- **Angular 19.2** — standalone components (no `NgModule`)
- **TypeScript 5.7**
- **RxJS 7.8**, **zone.js 0.15**
- **Karma + Jasmine** for unit tests
- Angular CLI `@angular-devkit/build-angular` (application builder)

> Angular 19 does **not** officially support Node 22+. Use **Node 18 or 20**.

## How to run

```bash
npm install       # install dependencies (once)
npm start         # dev server → http://localhost:4200
npm run build     # production build → dist/
```

### Running the tests — important

`angular.json` defines a `test` target (Karma builder, `karma.conf.js`), so the
tests run with:

```bash
ng test                                        # watch mode
ng test --watch=false --browsers=ChromeHeadless  # single headless run
```

⚠️ **The repo does not currently ship the test tooling.** `package.json` has
**no `test` script** (so `npm test` fails with "Missing script"), and the
Karma/Jasmine dev dependencies (`karma`, `jasmine-core`, `karma-jasmine`,
`karma-chrome-launcher`, `karma-jasmine-html-reporter`, `karma-coverage`) are
**not** listed there. To run the suite you must install them first, e.g.:

```bash
npm install -D karma jasmine-core karma-jasmine karma-chrome-launcher \
  karma-jasmine-html-reporter karma-coverage
# then add "test": "ng test" to package.json, or run: npx ng test
```

## Project structure

```
src/
├── main.ts                     ← bootstraps AppComponent (standalone)
├── index.html                  ← host page (<app-root>)
├── styles.css                  ← global styles
└── app/
    ├── app.config.ts           ← application config (providers)
    ├── app.component.ts        ← component logic: state + button handlers
    ├── app.component.html      ← template: (click) bindings + {{ interpolation }}
    ├── app.component.css        ← scoped styles, incl. light-mode overrides
    └── app.component.spec.ts   ← Karma/Jasmine unit tests
karma.conf.js                   ← Karma config (target defined in angular.json)
requirements.md                 ← the workshop assignment
```

Key logic lives in `app.component.ts`:
- **State:** `display`, `firstOperand`, `operator`, `waitingForSecondOperand`,
  `isLightMode`.
- **Handlers:** `pressDigit`, `pressOperator`, `pressEquals`, `pressClear`,
  `pressToggleSign`, `pressPercent`, `toggleTheme`.
- **Helper:** private `calculate()` runs the pending operation and cleans up
  floating-point noise via `toPrecision(10)`.

## Exercises

This is a workshop project. On the **`main`** branch, three methods are left
**intentionally empty** as student exercises (look for `TODO` comments):

1. `pressToggleSign()` — flip the sign of the displayed number (`5 → -5`).
2. `pressPercent()` — divide the displayed number by 100 (`50 → 0.5`).
3. `toggleTheme()` — switch between dark (default) and light mode, plus the
   light-mode CSS overrides in `app.component.css`.

`requirements.md` also has a Part 2 (fill in the pending unit tests in
`app.component.spec.ts`) and a Part 3 (create this file).

**Branch status:** the `EjercicioParte1/2/3` branches contain the completed
work — Part 1 implements the three methods, Part 2 fills in all 12 pending
tests (24 total, all passing). If you are on `main`, these are still exercises.

### Known light-mode quirks (by design, matching `requirements.md`)

- `:host.light` never activates: the `light` class is bound only to
  `.calculator` in the template, not to the host element, so the page
  background behind the calculator stays dark.
- The display number needs its own `.calculator.light .display__value` rule to
  stay readable, because `.display__value` sets its own `color` that otherwise
  wins by specificity over `.calculator.light .display`.

## Coding conventions

- **Standalone components** (Angular 17+) — no `NgModule`; imports declared on
  the component.
- Single quotes, 2-space indentation.
- Dense **JSDoc** on public methods and beginner-friendly inline comments —
  this is teaching code, so clarity beats brevity.
- Section separators use box-drawing characters (e.g. `// ─── State ───`).
- **Test pattern:** call `component.pressX(...)`, then
  `fixture.detectChanges()`, then assert on
  `fixture.nativeElement.querySelector('.display__value').textContent.trim()`.
  State-focused tests assert on `component.firstOperand` / `component.operator`.
