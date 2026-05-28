---
name: bun-mono-repo
description: Use when scaffolding a new Bun TypeScript monorepo. Triggered when the user says "create a new project", "scaffold a monorepo", "new bun project", or asks to set up a new Bun workspace. Covers Turborepo orchestration, Elysia APIs, Angular UI, shared libs, Docker, and GitHub Actions.
---

# Bun Monorepo Scaffolder

## Overview

Scaffold a production-ready Bun monorepo: Turborepo task orchestration, Elysia microservice APIs, Angular 21 UI apps, shared workspace libraries, Docker multi-stage builds, and GitHub Actions CI/CD. Optional IAC (Terraform or AWS CDK).

## Step 1: Interview the User

Ask these questions **before generating anything**:

1. **Project name** — used as root folder name and `@<name>/` package scope (e.g. `myapp` → `@myapp/shared`)
2. **Do you need infrastructure as code?** If yes: **Terraform** or **AWS CDK**?
3. **One-line description** of the project (for README and root `package.json`)

## Step 2: Create the Folder Tree

```
<project>/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── .vscode/
├── apps/
│   ├── apis/
│   │   └── <project>-api/
│   │       ├── src/
│   │       │   ├── api/
│   │       │   ├── features/
│   │       │   └── ioc/
│   │       ├── tests/
│   │       ├── Dockerfile
│   │       ├── package.json
│   │       └── tsconfig.json
│   └── ui/
│       └── <project>-ui/
│           ├── README.md
│           └── package.json
├── libs/
│   ├── auth/
│   │   └── src/
│   ├── config/
│   │   └── src/
│   ├── database/
│   │   └── src/
│   └── shared/
│       └── src/
├── infrastructure/               # only if user requested IAC
│   └── <terraform|cdk>/
├── docs/
├── scripts/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── eslint.config.mjs
├── package.json
├── tsconfig.json
└── turbo.json
```

Add a `.gitkeep` to every empty directory so git tracks it.

## Step 3: Write Root Config Files

### `package.json`

```json
{
  "name": "<project>",
  "version": "0.1.0",
  "private": true,
  "description": "<description>",
  "packageManager": "bun@1.2.0",
  "engines": { "bun": ">=1.2.0" },
  "workspaces": [
    "apps/apis/*",
    "apps/ui/*",
    "libs/*"
  ],
  "scripts": {
    "dev":        "turbo run dev --concurrency=20",
    "build":      "turbo run build --concurrency=20",
    "test":       "turbo run test --concurrency=20",
    "lint":       "eslint .",
    "lint:fix":   "eslint . --fix",
    "type-check": "turbo run type-check --concurrency=20"
  },
  "devDependencies": {
    "@typescript-eslint/eslint-plugin": "^8.0.0",
    "@typescript-eslint/parser": "^8.0.0",
    "eslint": "^9.0.0",
    "turbo": "latest",
    "typescript": "~5.8.3"
  }
}
```

### `turbo.json`

```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": [".env.*local"],
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", "build/**"]
    },
    "dev": {
      "persistent": true,
      "cache": false
    },
    "test": { "dependsOn": ["^build"] },
    "type-check": { "dependsOn": ["^build"] },
    "lint": {},
    "clean": { "cache": false }
  }
}
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "skipLibCheck": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "esModuleInterop": true
  }
}
```

### `eslint.config.mjs`

```js
import tseslint from "@typescript-eslint/eslint-plugin";
import parser from "@typescript-eslint/parser";

export default [
  {
    ignores: ["**/dist/**", "**/build/**", "**/node_modules/**"],
  },
  {
    files: ["**/*.ts", "**/*.mts"],
    languageOptions: {
      parser,
      parserOptions: { project: true },
    },
    plugins: { "@typescript-eslint": tseslint },
    rules: {
      ...tseslint.configs["recommended"].rules,
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/explicit-function-return-type": "warn",
      "no-console": ["error", { allow: ["warn", "error"] }],
    },
  },
];
```

### `docker-compose.yml`

```yaml
version: "3.9"
services:
  mongodb:
    image: mongo:7.0
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  mongo-express:
    image: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_SERVER: mongodb
    depends_on:
      - mongodb

volumes:
  mongo_data:
```

### `.env.example`

```
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/<project>
PORT=3000
```

### `.gitignore`

```
node_modules/
dist/
build/
.turbo/
.env
.env.local
*.env.local
```

## Step 4: Scaffold Each Lib

All libs use the **source-only pattern** — consumed via `workspace:*`, no compiled output.

### `libs/<lib>/package.json` (apply to shared, auth, database, config)

```json
{
  "name": "@<scope>/<lib>",
  "version": "0.1.0",
  "type": "module",
  "main": "./src/index.mts",
  "exports": { ".": "./src/index.mts" },
  "scripts": {
    "build":      "echo '<lib>: no build step'",
    "type-check": "tsc --noEmit",
    "test":       "bun test",
    "lint":       "eslint src"
  },
  "devDependencies": {
    "typescript": "~5.8.3"
  }
}
```

Add these **extra dependencies** per lib:

| Lib | Extra dependency |
|-----|-----------------|
| `auth` | `"elysia": "^1.4.0"` (peer), `"jose": "^5.0.0"` |
| `database` | `"mongodb": "^7.1.0"` |
| `config` | `"@sinclair/typebox": "^0.34.0"` |
| `shared` | _(none beyond devDeps)_ |

### `libs/<lib>/tsconfig.json`

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": { "noEmit": true },
  "include": ["src/**/*"]
}
```

### `libs/<lib>/src/index.mts`

```ts
// @<scope>/<lib> — add exports here
export {};
```

## Step 5: Scaffold Placeholder API

### `apps/apis/<project>-api/package.json`

```json
{
  "name": "@<scope>/<project>-api",
  "version": "0.1.0",
  "type": "module",
  "main": "./src/index.mts",
  "scripts": {
    "dev":        "bun --watch src/index.mts",
    "build":      "bun build src/index.mts --outdir dist --target bun",
    "start":      "bun dist/index.js",
    "test":       "bun test",
    "type-check": "tsc --noEmit",
    "lint":       "eslint src"
  },
  "dependencies": {
    "@<scope>/shared": "workspace:*",
    "@<scope>/config": "workspace:*",
    "elysia": "^1.4.0",
    "winston": "^3.17.0"
  },
  "devDependencies": {
    "typescript": "~5.8.3"
  }
}
```

### `apps/apis/<project>-api/src/index.mts`

```ts
import { Elysia } from "elysia";
import { createLogger } from "winston";

const logger = createLogger({ level: "info" });
const PORT = Number(process.env["PORT"] ?? 3000);

const app = new Elysia()
  .get("/health", (): { status: string } => ({ status: "ok" }))
  .get("/ready",  (): { status: string } => ({ status: "ready" }))
  .listen(PORT);

logger.info(`<project>-api running on port ${PORT}`);

export type App = typeof app;
```

### `apps/apis/<project>-api/tsconfig.json`

```json
{
  "extends": "../../../tsconfig.json",
  "compilerOptions": { "noEmit": true, "outDir": "dist" },
  "include": ["src/**/*", "tests/**/*"]
}
```

### `apps/apis/<project>-api/Dockerfile`

```dockerfile
FROM oven/bun:1 AS base
WORKDIR /app

FROM base AS install
COPY package.json bun.lock turbo.json ./
COPY apps/apis/<project>-api/package.json ./apps/apis/<project>-api/
COPY libs/ ./libs/
RUN bun install --frozen-lockfile

FROM install AS build
COPY apps/apis/<project>-api ./apps/apis/<project>-api
COPY libs ./libs
RUN bun build apps/apis/<project>-api/src/index.mts \
    --outdir apps/apis/<project>-api/dist \
    --target bun

FROM oven/bun:1 AS release
WORKDIR /app
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/apps/apis/<project>-api/dist ./dist
USER bun
EXPOSE 3000
ENTRYPOINT ["bun", "dist/index.js"]
```

## Step 6: Scaffold Placeholder UI

Create minimal files. Tell the user to invoke `angular-scaffold-agent` inside `apps/ui/<project>-ui/` to fully scaffold the Angular app.

### `apps/ui/<project>-ui/package.json`

```json
{
  "name": "@<scope>/<project>-ui",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev":        "ng serve",
    "build":      "ng build",
    "test":       "ng test",
    "lint":       "ng lint",
    "type-check": "tsc --noEmit"
  }
}
```

### `apps/ui/<project>-ui/README.md`

```md
# <project>-ui

Angular 21 frontend placeholder.

Run `angular-scaffold-agent` in this directory to scaffold the full Angular app.
```

## Step 7: GitHub Actions (`.github/workflows/deploy.yml`)

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: oven-sh/setup-bun@v2
        with:
          bun-version: "1.2.0"

      - name: Install
        run: bun install

      - name: Type-check
        run: bun run type-check

      - name: Lint
        run: bun run lint

      - name: Test
        run: bun run test

      - name: Build
        run: bun run build
```

## Step 8: Optional IAC

### Terraform

```
infrastructure/terraform/
├── envs/
│   ├── development/
│   │   ├── main.tf
│   │   ├── providers.tf
│   │   └── variables.tf
│   └── production/
│       ├── main.tf
│       ├── providers.tf
│       └── variables.tf
└── modules/
```

Placeholder `main.tf` per environment:

```hcl
# <project> — <env> environment
terraform {
  required_version = ">= 1.5.0"
}
```

### AWS CDK

```
infrastructure/cdk/
├── bin/
│   └── app.ts
├── lib/
│   └── <project>-stack.ts
├── cdk.json
├── package.json
└── tsconfig.json
```

Placeholder `bin/app.ts`:

```ts
#!/usr/bin/env node
import * as cdk from "aws-cdk-lib";

const app = new cdk.App();
// Add stacks here
app.synth();
```

## Step 9: Verification Gate

**Run all four commands. All must exit 0 before reporting success.**

```bash
bun install
bun run type-check
bun run lint
bun run build
```

If any fail, fix the errors before declaring the scaffold complete.

## Common Mistakes

| Mistake | Correct approach |
|---------|-----------------|
| Using `npm` or `yarn` | Always `bun` and `bunx` |
| Import specifiers ending in `.mts` | Use `.mjs` in import paths |
| Omitting `"type": "module"` | All packages must declare ESM |
| Using `any` in TypeScript | Use explicit types or `unknown` |
| Using `console.log` | Use Winston logger |
| Missing `/health` or `/ready` | Both endpoints are required on every API |
| Scaffolding feature folders | This skill creates structure only — features come later |
| Using Zod for validation | Use TypeBox (`@sinclair/typebox`) |
