# React App Boilerplate

A Boilerplate for building react components using typescript and storybook

Technologies:

- React
- Typescript
- SCSS
- postCSS
- Oxlint + Oxfmt
- husky 🐶 + lint-staged
- Vite + Vitest ⚡

Features:

- Unit Tests (using `vitest`)
- **Full control** over each configuration
- CSS Preprocessors support
- CSS Modules support

## Usage

Requires Node.js 22.12+ (22.x), 24.x, or 26+. Install dependencies with `npm ci` after cloning.

### Using `degit`

to get the boilerplate type the following:

```bash
npx degit https://github.com/MatanelGordon/react-app-boilerplate.git <directory name>
```

### Using git

to get the boilerplate type the following:

```bash
git clone --depth 0 https://github.com/MatanelGordon/react-app-boilerplate.git <directory name>
```

### Dev Server

To run a dev server, use the following command:

```bash
npm run dev
```

> NOTE: You can also use yarn / pnpm

### Building the project

To Build the project, run the following command:

```bash
npm run build
```

### Linting and formatting

- `npm run lint` checks TypeScript and React code with Oxlint.
- `npm run format` formats source files using Oxfmt.
- `npm run format:check` checks source formatting.
- The pre-commit hook also runs Stylelint on staged CSS and SCSS files.

Oxlint uses a general identifier naming pattern because its native rules do not provide the original selector-specific TypeScript naming convention. Oxfmt handles indentation.

### Running tests

There are several different ways to run tests:

- `npm run test` - will run all tests
- `npm run test:dev` - will run all tests when a file changes
- `npm run test:ui` - will open a webview with all the tests and run them on change

## Monorepo Integration

### Using Turborepo

install the boilerplate inside `apps/`


### Using Nx Package-based

install the boilerplate inside `apps/`
