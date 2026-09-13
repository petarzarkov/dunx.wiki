# dunx

Dependency injection for Bun. Controllers, scoped modules, validation, OpenAPI,
WebSockets, queues, an ORM, auth, a test harness and an ops dashboard, released
together and tested together on Bun's own primitives.

```bash
bunx @dunx/create-app my-api
```

Latest release `v3.8.1`. Requires Bun `>=1.4.1`. MIT licensed.

[Guide](https://dunx.win) · [Live demo](https://demo.dunx.win) ·
[Coverage](https://dunx.win/coverage) ·
[Releases](https://github.com/petarzarkov/dunx/releases) ·
[npm](https://www.npmjs.com/org/dunx)

## What this wiki is for

The reference material lives in the repository and is published at
[dunx.win](https://dunx.win). This wiki holds what sits around it: a map of
where to look, the questions people ask first, and the errors they hit after.

Pages here link to the guide rather than restate it, so nothing goes stale in
two places at once.

| You want to                        | Read                                                                    |
| ---------------------------------- | ----------------------------------------------------------------------- |
| Get an app running                 | [First steps](https://dunx.win/guide/first-steps)                       |
| Look up one capability             | The guide index below                                                   |
| Understand a decision              | [ARCHITECTURE.md](https://github.com/petarzarkov/dunx/blob/main/docs/ARCHITECTURE.md)                     |
| Move an existing NestJS app        | [Migrating from NestJS](https://dunx.win/guide/migration-from-nest)     |
| Fix an error you are staring at    | [[Troubleshooting]]                                                     |
| Ask the obvious question first     | [[FAQ]]                                                                 |
| See it running before committing   | [demo.dunx.win](https://demo.dunx.win)                                  |
| Send a pull request                | [CONTRIBUTING.md](https://github.com/petarzarkov/dunx/blob/main/CONTRIBUTING.md) |
| Point an agent at it               | [setup.md](https://dunx.win/setup.md), [llms.txt](https://dunx.win/llms.txt) |

## The smallest app that runs

```ts
import { Module } from '@dunx/core';
import { Controller, Get, HttpFactory } from '@dunx/http';

export class GreetingsService {
  greet(name: string): string {
    return `hello, ${name}`;
  }
}

@Controller('greetings')
export class GreetingsController {
  constructor(private readonly greetings: GreetingsService) {}

  @Get('/')
  index(): { greeting: string } {
    return { greeting: this.greetings.greet('world') };
  }
}

@Module({
  controllers: [GreetingsController],
  providers: [GreetingsService],
})
export class AppModule {}

const app = await HttpFactory.create(AppModule);
await app.listen(3000);
```

There is no `@Injectable()` and no `@Inject()`. The constructor parameter types
are the wiring, and two entries in `bunfig.toml` are what read them:

```toml
preload = ["@dunx/transform/preload"]

[test]
preload = ["@dunx/transform/preload"]
```

Bun's test runner reads its own `preload` key, so the `[test]` entry is what
keeps `bun test` working. Miss it and the app boots while the suite fails at the
first provider that takes a constructor parameter. `bunx @dunx/create-app`
writes both for you.

## Guide index

Twenty-eight pages, published at [dunx.win](https://dunx.win) and written in
[`docs/guide/`](https://github.com/petarzarkov/dunx/tree/main/docs/guide).

**Getting started**
[Introduction](https://dunx.win/guide/introduction) ·
[First steps](https://dunx.win/guide/first-steps)

**Fundamentals**
[Providers](https://dunx.win/guide/providers) ·
[Modules](https://dunx.win/guide/modules) ·
[Controllers](https://dunx.win/guide/controllers) ·
[Validation](https://dunx.win/guide/validation) ·
[Lifecycle](https://dunx.win/guide/lifecycle)

**Techniques**
[Middleware and guards](https://dunx.win/guide/middleware-and-guards) ·
[WebSockets](https://dunx.win/guide/websockets) ·
[OpenAPI](https://dunx.win/guide/openapi) ·
[Testing](https://dunx.win/guide/testing)

**Infrastructure**
[Configuration](https://dunx.win/guide/configuration) ·
[Logging](https://dunx.win/guide/logging) ·
[Database](https://dunx.win/guide/database) ·
[Caching](https://dunx.win/guide/caching) ·
[Queues](https://dunx.win/guide/queues) ·
[Scheduling](https://dunx.win/guide/scheduling) ·
[Authentication](https://dunx.win/guide/authentication) ·
[Files and images](https://dunx.win/guide/files-and-images)

**Going live**
[Deployment](https://dunx.win/guide/deployment) ·
[Health checks](https://dunx.win/guide/health-checks) ·
[Agent tooling](https://dunx.win/guide/agent-tooling) ·
[Metrics](https://dunx.win/guide/metrics) ·
[Upgrading](https://dunx.win/guide/upgrading) ·
[Resilience](https://dunx.win/guide/resilience)

**Messaging**
[Events](https://dunx.win/guide/events) ·
[RPC](https://dunx.win/guide/rpc) ·
[Message brokers](https://dunx.win/guide/message-brokers)

## Packages

Each one is opt-in. `@dunx/core` has zero dependencies, and an app that imports
no queue installs no queue.

| Package                                                                     | Holds                                                       |
| --------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [`@dunx/core`](https://github.com/petarzarkov/dunx/tree/main/packages/core)  | Container, modules, lifecycle, config, events, resilience   |
| [`@dunx/http`](https://github.com/petarzarkov/dunx/tree/main/packages/http)  | `Bun.serve` adapter, controllers, middleware, gateways      |
| [`@dunx/transform`](https://github.com/petarzarkov/dunx/tree/main/packages/transform) | The load-time transform that records constructor types |
| [`@dunx/infra`](https://github.com/petarzarkov/dunx/tree/main/packages/infra) | Database, Redis, queues, AMQP, schedule, storage, images   |
| [`@dunx/openapi`](https://github.com/petarzarkov/dunx/tree/main/packages/openapi) | OpenAPI 3.1 from the routes' own schemas                |
| [`@dunx/auth`](https://github.com/petarzarkov/dunx/tree/main/packages/auth)  | better-auth mounted, a session guard, password hashing      |
| [`@dunx/testing`](https://github.com/petarzarkov/dunx/tree/main/packages/testing) | The real container with bindings replaced               |
| [`@dunx/dashboard`](https://github.com/petarzarkov/dunx/tree/main/packages/dashboard) | An opt-in operations page for a running app         |
| [`@dunx/create-app`](https://github.com/petarzarkov/dunx/tree/main/tools/create-app) | The scaffolder                                       |
| [`@dunx/mcp`](https://github.com/petarzarkov/dunx/tree/main/tools/mcp)       | An MCP server so an agent can read your app                 |

## Examples

Each runs in CI, and each exits 0 with no database, Redis or S3 installed.

| Example                                                                          | Answers                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------- |
| [`minimal`](https://github.com/petarzarkov/dunx/tree/main/examples/minimal)       | What does it look like? Five files           |
| [`databases`](https://github.com/petarzarkov/dunx/tree/main/examples/databases)   | SQLite async and sync, Postgres, MySQL       |
| [`testing`](https://github.com/petarzarkov/dunx/tree/main/examples/testing)       | Overrides, a real server on port 0, a guard  |
| [`full`](https://github.com/petarzarkov/dunx/tree/main/examples/full)             | Every package in one long-running service    |
| [`binary`](https://github.com/petarzarkov/dunx/tree/main/examples/binary)         | One standalone compiled executable           |

## Getting help

- A bug, with the steps that reproduce it:
  [open an issue](https://github.com/petarzarkov/dunx/issues/new)
- A security report: [SECURITY.md](https://github.com/petarzarkov/dunx/blob/main/SECURITY.md)
- A question: check [[FAQ]] and [[Troubleshooting]] first, then open an issue
