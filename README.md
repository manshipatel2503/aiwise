# AiWise

<a alt="Nx logo" href="https://nx.dev" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/nrwl/nx/master/images/nx-logo.png" width="45"></a>

An Nx monorepo with a React frontend and Express backend.

## Project Overview

- **`frontend`** - React application (Vite)
- **`backend`** - Express API server
- **`frontend-e2e`** - Playwright E2E tests

## Quick Start

```bash
# Install dependencies
npm install

# Serve the frontend (also starts the backend automatically)
npx nx dev frontend

# Serve the backend separately
npx nx serve backend

# Serve both together
npx nx run-many -t dev,serve -p frontend,backend

# Build all projects
npx nx run-many -t build

# Run tests
npx nx run-many -t test

# Lint all projects
npx nx run-many -t lint

# Run e2e tests
npx nx e2e frontend-e2e

# Visualize the project graph
npx nx graph
```

## Project Structure

```
├── apps/
│   ├── frontend/       - React app (Vite)
│   ├── frontend-e2e/   - Playwright E2E tests
│   └── backend/           - Express API server
├── nx.json                - Nx configuration
├── tsconfig.json          - TypeScript configuration
└── eslint.config.mjs      - ESLint configuration
```

## Useful Commands

```bash
# Project exploration
npx nx graph                                    # Interactive dependency graph
npx nx list                                     # List installed plugins
npx nx show project frontend --web           # View project details

# Development
npx nx dev frontend                          # Serve React app
npx nx serve backend                            # Serve backend API
npx nx build frontend                        # Build React app

# Running multiple tasks
npx nx run-many -t build                        # Build all projects
npx nx run-many -t test --parallel=3            # Test in parallel
npx nx run-many -t lint test build              # Run multiple targets

# Affected commands (great for CI)
npx nx affected -t build                        # Build only affected projects
npx nx affected -t test                         # Test only affected projects
```

## Adding New Features

### Generate a new React library:

```bash
npx nx g @nx/react:lib my-lib
```

### Generate a new React component:

```bash
npx nx g @nx/react:component my-component --project=my-lib
```

### Generate a new API library:

```bash
npx nx g @nx/node:lib my-api-lib
```

## Nx Cloud

Nx Cloud ensures a [fast and scalable CI](https://nx.dev/ci/intro/why-nx-cloud). It includes features such as:

- [Remote caching](https://nx.dev/ci/features/remote-cache)
- [Task distribution across multiple machines](https://nx.dev/ci/features/distribute-task-execution)
- [Automated e2e test splitting](https://nx.dev/ci/features/split-e2e-tasks)
- [Task flakiness detection and rerunning](https://nx.dev/ci/features/flaky-tasks)

## Learn More

- [Nx Documentation](https://nx.dev)
- [React Monorepo Tutorial](https://nx.dev/getting-started/tutorials/react-monorepo-tutorial)
