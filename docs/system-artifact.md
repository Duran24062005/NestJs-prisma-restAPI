# System Artifact: NestJS Prisma REST API

## Purpose

This document records the current technical shape of the project so future
changes do not depend on conversation history. It should be updated when the
project changes architecture, data contracts, persistence behavior, runtime
configuration, or module ownership.

## System summary

The project is a NestJS REST API backed by Prisma ORM 7 and SQLite. It is in an
early implementation phase. The persistence layer is configured, a `Task` model
exists in the Prisma schema, and a `task` feature folder has been scaffolded.

The generated NestJS starter controller and service were removed. Because no
root controller is currently registered, `GET /` returns a NestJS `404 Not
Found` response.

## Runtime and tooling

- Framework: NestJS 11.
- Language: TypeScript.
- Package manager: Yarn.
- ORM: Prisma ORM 7.8.0.
- Database provider: SQLite.
- Local database artifact: `dev.db`.
- Required local environment key: `DATABASE_URL`.
- Generated Prisma Client output: `generated/prisma`.

## Application modules

### Root module

`src/app.module.ts` is the root NestJS module. It currently has no registered
imports, controllers, or providers.

Impact:

- No application routes are exposed by default.
- Feature modules must be imported here before their controllers become active.

### Prisma module

`src/prisma/prisma.module.ts` exports `PrismaService` so other modules can share
one database access provider through NestJS dependency injection.

`src/prisma/prisma.service.ts` extends Prisma Client and implements NestJS
lifecycle hooks:

- `onModuleInit` connects Prisma when the module starts.
- `onModuleDestroy` disconnects Prisma during shutdown.

The service imports Prisma Client from the generated output:

```ts
import { PrismaClient } from '../../generated/prisma/client';
```

### Task module

`src/task` currently contains scaffolds for:

- `TaskController`
- `TaskService`
- `TaskModule`

The module is not yet implemented as a complete feature. The controller has no
routes, the service has no business methods, and the module is not registered
in `AppModule`.

## Data model

The current Prisma model is:

```prisma
model Task {
  id          Int    @id @default(autoincrement())
  title       String
  description String
}
```

The initial migration creates a `Task` table with:

- `id`: integer primary key with autoincrement.
- `title`: required text.
- `description`: required text.

## Prisma 7 client decision

The project uses Prisma ORM 7 with this generator:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}
```

Decision:

- The generated Prisma Client lives in `generated/prisma`.
- Application code imports from `../../generated/prisma/client`.
- `@prisma/client` still remains a project dependency because the generated
  client uses its runtime.
- `generated/prisma` is ignored by Git and should be regenerated locally with
  `yarn prisma generate`.

Reason:

This avoids depending on an implicit generated client location and matches the
Prisma 7 generator configuration used by the repository.

## Local development flow

Install dependencies:

```bash
yarn install
```

Create the local environment file:

```bash
cp .env.example .env
```

Generate Prisma Client:

```bash
yarn prisma generate
```

Run the API in development:

```bash
yarn start:dev
```

Build the project:

```bash
yarn build
```

Run tests:

```bash
yarn test
```

## Versioned and generated artifacts

Versioned:

- `.env.example`
- `prisma/schema.prisma`
- `prisma/migrations`
- `prisma.config.ts`
- Source modules under `src`
- Documentation under `docs`

Generated or local:

- `.env`
- `generated/prisma`
- `dev.db`
- `dist`
- `node_modules`

## Current risks and next steps

- `TaskModule` is scaffolded but not wired into `AppModule`.
- `TaskController` does not expose CRUD routes yet.
- `TaskService` does not use `PrismaService` yet.
- There are no task-specific unit or e2e tests yet.
- The API currently has no root route, so `GET /` returns `404`.

Recommended next implementation step:

1. Implement `TaskModule` with controller/service providers.
2. Register `TaskModule` in `AppModule`.
3. Add CRUD routes for `Task`.
4. Add validation DTOs before accepting request bodies.
5. Add focused tests for task creation and listing.
