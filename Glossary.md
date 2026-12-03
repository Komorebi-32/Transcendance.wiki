**English** · [[Français|Glossaire]]

# Glossary

The words of our stack, in plain language and in alphabetical order. Add a term when you had to look it up: someone else will need it too.

### CommonJS and ESM

Two ways JavaScript files load each other. **ESM** uses `import`/`export` and is the modern standard: the web app uses it. **CommonJS** uses `require()`/`module.exports`: the API uses it, as NestJS usually does. We always write `import` in TypeScript, and the compiler settings decide which format comes out. `@ft/shared` is built in both formats, so both apps can load it. See [base overview §2](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/platform/base-overview.md#2-typescript-configuration).

### Contract

What one part of the project promises another: the shape of an API response, a route, a WebSocket event, a shared database table. Shared types and schemas live in `@ft/shared`, where every export is a contract. Changing one affects another group: see [CONTRIBUTING §3.2](https://github.com/Komorebi-32/Transcendance/blob/main/CONTRIBUTING.md#32-types).

### Controller (NestJS)

A class that answers HTTP requests. `@Controller('health')` on the class and `@Get()` on a method make that method answer `GET /api/health` (`main.ts` adds `/api` to every route). A controller handles the HTTP part only, and leaves the real work to a provider.

### Corepack

A tool that comes with Node 22. `corepack enable` installs the exact pnpm version pinned in the root `package.json` (`"packageManager"`), so everyone uses the same pnpm. Node 25 and later no longer include it: one more reason to run `nvm use` first.

### Decision record

A short file in [`documentation/decisions/`](https://github.com/Komorebi-32/Transcendance/tree/main/documentation/decisions) that explains one technical choice: context, decision, why, consequences. Read the existing ones before reopening a debate, and write one when the team settles a new one.

### Decorator

A `@Something(...)` label on a class, a method or a parameter. It does not run your logic: it describes the code to a framework. NestJS reads decorators at startup to know which class is a controller, which method answers which route, and so on.

### Dependency injection

NestJS creates the providers itself and gives each class the ones its constructor asks for. You write `constructor(private readonly users: UsersService) {}` and never call `new UsersService()`. Import injected classes with a normal `import`, not `import type`: type-only imports disappear when compiled, and NestJS needs the real class while the app runs.

### Lockfile

`pnpm-lock.yaml`: the exact version of every dependency, so everyone and CI install the same thing. pnpm writes it; never edit it by hand. Commit it whenever it changes.

### Module (NestJS)

A class marked `@Module({...})` that groups one feature: its controllers, its providers, the modules it imports and the providers it shares. `AppModule` is the root: NestJS starts from it and follows the `imports` to find everything else. A controller that no module reachable from `AppModule` lists does not exist, and its routes return 404. Each group owns one feature module: A System, B Identity, C Social, D Content. Not to be confused with a JavaScript module, which is just a file with `import`/`export`.

### Monorepo

One git repository for several packages. Ours holds the API, the web app and the shared package, so a contract change and the code that uses it land in the same pull request. See [decision 0001](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/decisions/0001-monorepo-pnpm-typescript.md).

### nvm

Node Version Manager: installs several versions of Node.js side by side and switches between them. Run `nvm use` in the repository: it reads `.nvmrc` and switches to Node 22.

### ORM

Object-Relational Mapping: a library that connects database tables to objects in code. A table becomes a model (`users` → `User`), a row becomes an object, a column becomes a field, and you query with code instead of writing SQL by hand. We use Prisma: see [decision 0002](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/decisions/0002-orm-prisma.md).

### Package

A folder with a `package.json`, which gives its name, its dependencies, its scripts (`dev`, `build`…) and what it exports. Ours are `@ft/api` (NestJS, in `apps/api`), `@ft/web` (React, in `apps/web`) and `@ft/shared` (types and Zod schemas, in `packages/shared`). The two apps never import each other: they only share `@ft/shared`.

### pnpm

The package manager we use instead of npm: it installs dependencies and links our packages together. It is fast (each library is stored once on your disk), strict (a package can only import what it declares) and built for monorepos. Never run `npm install` here: it would create a second lockfile.

### Provider (NestJS)

A class that holds logic: database queries, business rules, calls to other services. It is usually called a service (`UsersService`). NestJS creates it and passes it to the classes that need it (see Dependency injection). Controllers stay thin and call providers.

### PWA

Progressive Web App: a website that can be installed on a phone or a computer like an app, and can keep working offline. It needs a manifest (name, icons) and a service worker (a script that caches files).

### REST API

A style of web API where URLs name resources and HTTP methods say what to do with them: `GET /api/users/42` reads user 42, `POST /api/users` creates one, `PATCH` updates and `DELETE` removes. Data travels as JSON. Our API answers under `/api`.

### Squash merge

The only merge method enabled on our repository: all the commits of a pull request become one commit on `main`. Commit as often as you like on your branch, since `main` only gets one commit per pull request. See [CONTRIBUTING §4.3](https://github.com/Komorebi-32/Transcendance/blob/main/CONTRIBUTING.md#43-merging).

### SSR

Server-Side Rendering: the server builds the full HTML of a page and sends it ready to display, instead of the browser building it with JavaScript. Pages show sooner and search engines read them better. Our web app does not use it: Vite builds a single-page app that renders in the browser.

### WebSocket

A connection that stays open between the browser and the server, so either side can send a message at any time. HTTP is like sending letters: the browser asks and the server answers. A WebSocket is like an open phone line. We use it for live updates: presence, chat, notifications.

### Workspace (pnpm)

The whole repository, as declared in `pnpm-workspace.yaml` (`apps/*` and `packages/*`). pnpm installs every package of the workspace in one go and links them together: `"@ft/shared": "workspace:*"` in a `package.json` means "use the copy in this repository, never download it". npm and Yarn call each package "a workspace", which is why the two words get mixed up.

### Zod

A validation library. A Zod **schema** is a normal object that describes the shape of some data and checks it while the app runs: `schema.parse(data)` returns the data or throws an error, and `schema.safeParse(data)` returns `{ success, data }` or `{ success, error }`. TypeScript types disappear when compiled, so they cannot check data that comes from the network, but schemas can. `z.infer<typeof Schema>` turns a schema into a TypeScript type, so each shape is written once. Example: [`health.ts`](https://github.com/Komorebi-32/Transcendance/blob/main/packages/shared/src/health.ts).
