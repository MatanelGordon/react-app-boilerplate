<div align="center">

# React App Boilerplate

A lightweight React + TypeScript starter with Vite, fast developer tooling, and testing built in.

[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Oxlint](https://img.shields.io/badge/Oxlint-333333?style=flat-square&logo=oxc&logoColor=white)](https://oxc.rs/docs/guide/usage/linter)
[![Oxfmt](https://img.shields.io/badge/Oxfmt-333333?style=flat-square&logo=oxc&logoColor=white)](https://oxc.rs/docs/guide/usage/formatter)
[![Vitest](https://img.shields.io/badge/Vitest-729B1B?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)

[Quick start](#quick-start) · [Tech stack](#tech-stack) · [Commands](#commands) · [Configuration](#configuration)

</div>

## Quick start

**Requirements:** Node.js 22.22.1+ (22.x), 24.x, or 26+, and npm.

Create a fresh project with [degit](https://github.com/Rich-Harris/degit):

```bash
npx degit MatanelGordon/react-app-boilerplate#main my-app
cd my-app
git init
npm ci
npm run dev
```

<details>
<summary>Alternatively, clone the repository</summary>

```bash
git clone --depth 1 https://github.com/MatanelGordon/react-app-boilerplate.git my-app
cd my-app
npm ci
npm run dev
```

</details>

Open the local URL printed by Vite to start developing.

## Tech stack

| Area         | Tools                                  | Features                                                            |
| ------------ | -------------------------------------- | ------------------------------------------------------------------- |
| Application  | React, TypeScript                      | Typed components and JSX                                            |
| Build        | Vite                                   | Fast development server, hot module replacement, production bundles |
| Code quality | Oxlint, Oxfmt                          | Fast linting, React Hooks checks, consistent formatting             |
| Testing      | Vitest, React Testing Library, jsdom   | Component and unit tests, watch mode, interactive test UI           |
| Styling      | Sass, PostCSS, Autoprefixer, Stylelint | SCSS, CSS Modules, vendor prefixes, stylesheet linting              |
| Git workflow | Husky, lint-staged                     | Automated checks on commit and push                                 |

## Commands

Run these from the project root.

| Command                | Description                                      |
| ---------------------- | ------------------------------------------------ |
| `npm run dev`          | Start the development server                     |
| `npm run build`        | Type-check and build for production into `dist/` |
| `npm run preview`      | Preview the production build locally             |
| `npm run check`        | Run the TypeScript type checker                  |
| `npm run lint`         | Check code with Oxlint                           |
| `npm run format`       | Format source files with Oxfmt                   |
| `npm run format:check` | Verify source formatting                         |
| `npm test`             | Run the test suite once                          |
| `npm run test:dev`     | Run tests in watch mode                          |
| `npm run test:ui`      | Open the interactive Vitest UI                   |

### Git hooks

- **Pre-commit:** lint and format staged TypeScript files, format JSON and JavaScript, and lint and format CSS and SCSS.
- **Pre-push:** run TypeScript checks and the test suite.

The hooks are installed automatically by `npm ci` or `npm install`.

## Project structure

```text
.
├── public/             Static assets
├── src/
│   ├── assets/         Application assets
│   ├── styles/         Global SCSS
│   ├── App.tsx         Example React component
│   ├── App.test.tsx    Example component test
│   └── main.tsx        Application entry point
├── .husky/             Git hooks
└── vite.config.mts     Vite and Vitest configuration
```

## Configuration

Each tool has its own configuration file, so you can adapt the starter to your project.

| File                                         | Purpose                             |
| -------------------------------------------- | ----------------------------------- |
| [`vite.config.mts`](vite.config.mts)         | Vite, React plugin, and Vitest      |
| [`tsconfig.json`](tsconfig.json)             | TypeScript compiler settings        |
| [`.oxlintrc.json`](.oxlintrc.json)           | Oxlint rules and naming conventions |
| [`.oxfmtrc.json`](.oxfmtrc.json)             | Formatting preferences              |
| [`stylelint.config.js`](stylelint.config.js) | Stylesheet lint rules               |
| [`postcss.config.js`](postcss.config.js)     | PostCSS and Autoprefixer            |
| [`.lintstagedrc.json`](.lintstagedrc.json)   | Staged-file checks                  |

Oxlint includes React Hooks checks, TypeScript rules, magic-number exceptions, and a general identifier naming pattern. Oxfmt handles indentation and formatting.

## Monorepo integration

Use this starter as an application under `apps/` in a [Turborepo](https://turbo.build/repo) or package-based [Nx](https://nx.dev/) workspace. Install dependencies using your workspace package manager and configure the Git hooks at the repository root.
