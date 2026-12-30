# GUIDELINES_NEST_TRPC.md
## Core Philosophy – This library MUST feel native in NestJS projects

Every single decision must follow NestJS philosophy exactly as @nestjs/graphql and @nestjs/websockets do.

### 1. Overall Architecture Assumptions (never break these)
- It is a first-class NestJS integration package, not a thin wrapper around tRPC.
- Everything must be decorator-first, OOP, and heavily use NestJS DI.
- Mirror the exact DX of @nestjs/graphql (code-first approach with autoSchemaFile).
- Current stabilization support line:
  - Node.js `>=22` (`>=22.12` to load NestJS 12 from CommonJS — see section 12)
  - NestJS `^11.0.0 || ^12.0.0` (both majors tested — see section 12)
  - tRPC `11.x`
- Full integration with NestJS enhancer pipeline is NON-NEGOTIABLE:
  - @UseGuards, @UseInterceptors, @UsePipes, @UseFilters must work exactly as on @Controller or @Resolver.
  - Request-scoped providers, async providers, and REQUEST injection must work.
- Adapter-agnostic: zero code changes needed when switching between Express and Fastify.
- Support BOTH validation worlds without forcing one:
  - Zod (for tRPC type inference and frontend magic)
  - class-validator + ValidationPipe + DTOs (for classic NestJS users)

### 2. Public API Assumptions (this is what users will copy-paste)
- Primary onboarding API:
  - TrpcModule.forRoot({ path, autoSchemaFile, createContext? })
  - Decorators (exactly these names and signatures):
    - @Router('namespace'?)          // like @Controller or @Resolver
    - @Query('name', { input?, output? })
    - @Mutation('name', { input?, output? })
    - @Subscription('name', { input?, output? })
    - @TrpcContext('key')            // for context injection
    - @Input()                       // optional helper for Zod schemas
  - Generated AppRouter type must be importable and fully typed for the client.
- Advanced supported testing API:
  - `TrpcRouter` may remain public when it is part of the official in-process testing story via `getRouter().createCaller(...)`.
  - `TrpcRouter` must stay out of installation and quick-start docs; it belongs in testing-focused guidance only.
  - If we ever want `TrpcRouter` to become private, we must first introduce an equally strong official testing abstraction and migrate docs, samples, and tests to it.

### 3. Sample Folder Rules
- `sample/00-showcase` must demonstrate:
  - Feature modules with routers + services
  - Constructor DI (including request-scoped services)
  - Guards, interceptors, pipes, and filters on procedures
  - Mixed validation (Zod + class-validator DTO in the same router)
  - Context injection via @TrpcContext
  - Express + Fastify mains
  - Client with full type safety + typecheck step
- Focused samples under `sample/01-*`, `sample/02-*`, etc. should isolate one topic with minimal noise.
- Never simplify the full showcase for brevity — richness proves the integration depth.

### 4. Implementation Rules
- All routers are plain classes with decorators (no manual createRouter() calls visible to user).
- Use NestJS metadata reflection and discovery exactly like GraphQL module.
- Exception mapping: BadRequestException → tRPC BAD_REQUEST, etc.
- Context creation must be injectable and support both sync and async.
- Schema generation must produce a clean AppRouter type that works with createTRPCProxyClient.
- Never expose tRPC internals to the user unless they opt-in via advanced config.
- Unsupported internal surface includes:
  - deep imports into package internals such as `@nest-native/trpc/dist/...`
  - raw context/runtime helpers
  - raw schema generator helpers
  - transport internals such as `TrpcHttpAdapter`
  - metadata constants and DI tokens intended for package internals
- These internals must not appear in root exports, installation docs, or quick-start examples.
- Keep the package lean — no unnecessary dependencies in the published library package.
- Sample-only dependencies are acceptable when they prove an integration scenario; they must not leak into the published package contract.

### 5. Non-Negotiable Style & Patterns
- Use NestJS naming conventions (@nestjs/common style).
- Prefer constructor injection over module-level providers when possible.
- Always support global, module, and method-level enhancers.
- Tests must cover enhancer pipeline, request scoping, and both adapters.
- Documentation and README should follow Nest-style clarity without claiming official status.
- Documentation must preserve API tiers:
  - onboarding docs center on `TrpcModule`, decorators, and generated `AppRouter`
  - `TrpcRouter` appears only in testing-oriented docs
  - unsupported internals are documented as unsupported, not as hidden power-user APIs

### 6. When in doubt
- Ask yourself: “Would this feel natural in a @nestjs/graphql project?”
- If the answer is no → redesign it until the answer is yes.

Follow these assumptions in EVERY file you generate or modify.
This is not a suggestion — it is the project constitution.

### 7. Differentiation Strategy
- NEVER use @UseMiddlewares — always expose real @UseGuards / @UsePipes / etc.
- Support both Zod AND class-validator in the same router.
- Prefer autoSchemaFile over external CLI.
- Always include @TrpcContext decorator.

### 8. Security Review Requirements (MANDATORY)
- Every PR analysis must include an explicit security pass; security is never implicit.
- Supply-chain checks are NON-NEGOTIABLE:
  - Review every dependency addition/update (including lockfile changes) for legitimacy and necessity.
  - `packages/trpc/package.json` must keep an explicit empty `"dependencies": {}` block.
  - Runtime requirements belong in `peerDependencies`; package-local test/build tools belong in `devDependencies`.
  - Flag unpinned Git/URL dependencies unless there is explicit, documented approval.
  - Inspect install/lifecycle scripts (`preinstall`, `install`, `postinstall`, `prepare`) for malicious behavior risk.
  - Watch for typosquatting, suspicious package ownership changes, abandoned packages, and sudden lockfile churn.
  - Treat Dependabot PRs as automation assistance, not approval to merge:
    - Keep major updates isolated, with one deliberate exception: the `nest-trpc-peer` group in `.github/dependabot.yml` — the peer/runtime set: `@nestjs/common`, `@nestjs/config`, `@nestjs/core`, `@nestjs/microservices`, `@nestjs/platform-express`, `@nestjs/platform-fastify`, `@nestjs/testing`, `@trpc/*`, `reflect-metadata`, `rxjs`, and `zod` — is grouped across major, minor, and patch. The `@nestjs/*` packages peer on each other, so a major that arrives one-package-per-PR leaves its siblings behind and fails `npm ci` with ERESOLVE before a single test runs (NestJS 12 did exactly that, fifteen PRs across the org); the other runtime peers ride in the same group so a framework major is evaluated together with the peers it ships against. Grouped, a major arrives as one PR that can actually be evaluated. Every `@nestjs/*` package the repo declares that peers on `common`/`core` belongs in the group — one left out reproduces the split-major failure. The `angular` group exists for the same reason: sample 12's `@angular/*` packages pin each other to the exact version, and one-package-per-PR patch bumps had left it at `common` 22.1.0 / `compiler` 22.1.3 / `core` 22.1.7 — a tree npm installs only by overriding peers, which is a warning and exit 0, so CI stayed green on a set Angular never shipped.
    - Verify `packages/trpc/package.json` still has `"dependencies": {}` after every dependency PR.
    - Run the same validation expected for a human-authored dependency update.
    - Do not auto-accept lockfile churn without understanding which direct dependency caused it.
    - When a grouped bump's `npm ci` fails with `Missing: <package>@<version> from lock file`, Dependabot moved the hoisted copies and left the old ones nested under the workspace (#225, 2026-11: sample 12 kept `@angular/platform-browser` 22.2.3 under its own `node_modules` while the manifest asked for 22.2.4). An in-place `npm install` then fails with ERESOLVE against the old exact peer pins. Delete every lockfile entry of the group, every path containing `node_modules/@angular/` for the `angular` group, and run `npm install --package-lock-only` with the npm in `packageManager`; `npm ci`, `release:check:overrides` and the sample's own checks prove the result.
- **Strictness scope.** The non-negotiables (100% coverage, cognitive-complexity ≤ 15, zero published runtime deps, isolated major-version review) govern the *core* published package (`packages/trpc`). Non-core code — `sample/*` (including the Angular showcase), the `website/`, and dev tooling — uses lighter rules: their dependency updates (including majors) may merge on green CI without the core's major-isolation ceremony.
- **Audit scope.** The `security:audit` release gate audits the *published* surface — `npm audit --omit=dev --audit-level=high`. Since the package publishes `"dependencies": {}`, this is exactly what consumers install. Advisories confined to dev/peer/build tooling or the docs `website/` are tracked and patched via Dependabot but do not block releases — they cannot reach consumers. Patch them in their own PRs. Two things Dependabot cannot do for those trees, both learned clearing a 92-alert backlog (2026-09): a transitive package that its parent pins *exactly* (`@nestjs/platform-express` → `multer`, `typed-rest-client` → `qs`, `sockjs` → `uuid`, Docusaurus' bundler → `serialize-javascript`, `@angular/build` → `vite`) only moves through an `overrides` entry in that tree's `package.json` — keep the override a caret range at the first fixed version, and drop it once the parent catches up. When that parent sits in a workspace that does not list the overridden package itself (sample 12 lists `@angular/build`, not `vite`), nest the override under the parent, `"@angular/build": { "vite": "^8.3.3" }`: npm forwards the root overrides into a workspace only when a rule names one of its direct dependencies (npm/cli#9357), so a top-level `vite` rule is silently ignored there. Re-resolve with `npm update <package> --workspaces --include-workspace-root`; a plain `npm install` keeps the lockfile's old entry. A lockfile regenerated by a tool that does not honor overrides brings the pinned version back: Dependabot's grouped Angular 22.2.3 PR (#200, 2026-10-21) placed `@angular/build` under sample 12 with its own vite 8.3.0 next to the root's overridden 8.3.5, and nothing failed. `release:check:overrides` (`scripts/check-overrides.mjs`) now fails the release gate when a lockfile entry violates an override, so such a PR goes red before it merges; the repair is to delete the re-nested parent and child entries from the lockfile and run `npm install --package-lock-only` with the npm the repo declares in `packageManager`, which places `@angular/build` again through the override. npm 11.13.0, declared here until 2026-11, does not: it ignores the nested rule for the exact pin when it places the parent anew, so deleting the parent and installing, or `npm update vite --workspaces --include-workspace-root`, nests 8.3.0 again (#215, 2026-11-01), while 11.16.0 and 11.21.1, from the same lockfile, place it through the override. On an npm that old, delete only the nested `node_modules/@angular/build/node_modules/vite` entry, so the parent resolves to the root `vite`, and let `npm ci` and `release:check:overrides` prove it; `npm ls` then reports that edge as invalid. Also, the `@nestjs/*` 11 line has to be bumped by hand while the grouped peer PR proposes 12, because Dependabot offers the latest major, not the latest 11.x, so the samples' exact pins go stale (11.1.28 while 11.2.5 existed) and carry the parent's old transitive pins with them. `@nestjs/platform-fastify` 11 pins `fastify` exactly (5.11.3 through 11.2.8). Under npm 11.13.0 no `fastify` rule reached that edge when npm placed the package anew, and `npm audit fix` or `npm update fastify` re-nested 5.11.3 under the parent (2026-10-26), which is why #213 moved it by copying the samples' entries for the fixed `fastify` subtree over the root's; with npm 11.21.1, `npm update fastify --workspaces --include-workspace-root` keeps the root `fastify` and nests nothing (2026-11-01). Whichever way it moves, `npm ci`, `release:check:overrides` and the fastify samples prove it. Never run `npm audit fix` in this tree.
- **When the only fix is a major the parent does not admit, the build proves the override first.** In 2026-10 two website advisories had no fix on the line their parent asks for: `tinypool` (GHSA-5gmw-xhrv-c9v3, GHSA-85c8-ppgw-ccpr; fixed in 2.1.2, while `@docusaurus/core` 3.10 asks for `^1`) and `postcss-selector-parser` (GHSA-rj75-hqrm-r3gf; fixed in 7.1.6, while cssnano 6's plugins ask for `^6`). `website/package.json` overrides both across the major, proven on a Docusaurus site build (nest-native/trpc, 2026-10-11): with `postcss-selector-parser` 7 the built CSS and every asset except webpack's runtime chunk are byte-identical, and with `future.faster.ssgWorkerThreads` switched on (it is off here, so Docusaurus never loads `tinypool`) the site builds through a `tinypool` 2 worker pool. Drop both overrides once Docusaurus moves to those majors. The root `package.json` overrides `glob` to `^14.0.3` and `minimatch` to `^11.0.1` (GHSA-3g3m-2fjr-6pw4, GHSA-g3hv-75wg-m249) the same way: mocha 12, nyc 18 and test-exclude 8 still ask for `glob` ^13 and `minimatch` ^10, and Stryker 10 for `minimatch` ~10.2.4. Keep the two rules together: `glob` loads a bundle with its own `minimatch` inlined, so a `minimatch` rule alone closes the alert while glob 13 keeps matching with minimatch 10 code. For the same reason the `glob` floor is 14.0.3, not the advisory's 14.0.2: 14.0.2 bundles a `minimatch` from before 11.0.1. Proven on `test:cov` (same files and totals), mocha's watch mode and a Stryker dry run (same file lists). The floors are now `glob` ^15.0.9 (GHSA-ph72-6qx5-m2gq, fixed in 15.0.5) and `minimatch` ^11.0.31 (GHSA-p9q2-3w37-w9wr, fixed in 11.0.25), proven the same way on 2026-12-30. Drop both once those parents accept the fixed majors. In 2026-12 `domutils` (fixed in 4.1.0) and `parse5` (fixed in 8.1.1) joined them the same way: cheerio, css-select, htmlparser2 and renderkid ask for `domutils` 2 or 3, and `parse5` 7. With both overridden, and `postcss-selector-parser` at 7.2.1, the built site is byte-identical file by file (nest-native/kafka, 2026-12-24).
- Application security checks are required in PR reviews:
  - Auth/authz bypass risk, privilege escalation, and data exposure in handlers, decorators, and context wiring.
  - Input-validation gaps and injection surfaces (command/template/SQL-like patterns, prototype pollution, path traversal).
  - Unsafe dynamic execution (`eval`, `new Function`) and unsafe deserialization patterns.
  - Secret leakage in code, tests, sample files, logs, and documentation.
  - Transport risks such as insecure CORS/CSRF assumptions, SSRF vectors, and open redirects when relevant.
- Any unresolved high-risk security finding blocks merge until mitigated or explicitly accepted by maintainers.

### 9. Release Version Synchronization (MANDATORY)
- Version drift between `packages/trpc` and `sample/*` is a release blocker.
- When bumping `packages/trpc/package.json` version, update ALL `sample/*/package.json` entries for `"@nest-native/trpc"` in the same change.
- Regenerate `package-lock.json` after version alignment (`npm install`) so resolution state is consistent.
- Never publish if any sample still points to an older package version.
- `npm run release:check` is a release blocker:
  - sample version sync must pass
  - compatibility-table sync must pass: both README compatibility tables, the support policy, installation, and the support line above carry the `engines` floor and the `@nestjs/*` peer range from `packages/trpc/package.json` (`scripts/check-compat-tables.mjs`)
  - README link validation must pass
  - workspace resolution must show the target version everywhere
  - package tarball validation must pass and exclude unintended artifacts such as `.tsbuildinfo`

Required pre-publish checklist:
1. Bump version in `packages/trpc/package.json`.
2. Update `sample/*/package.json` to the exact same `@nest-native/trpc` version.
3. Run `npm install`.
4. Run `npm run release:check`.
5. Run `npm ls @nest-native/trpc --workspaces --depth=0` and verify every sample resolves to the target version.
6. Run full validation: `npm run ci`.

Required post-publish checklist:
1. Tag the release commit on `main`: `git tag v<version> <release-commit-sha> && git push origin v<version>`. Use a lightweight tag named `v<version>` (e.g. `v0.4.3`) pointing at the `chore: release v<version>` commit. Tag pushes bypass `main`'s branch-protection rules and do not require a PR.
2. Confirm registry version exists: `npm view @nest-native/trpc@<version> version`.
3. Download published artifact: `npm pack @nest-native/trpc@<version>`.
4. Re-run `npm run ci` with samples pinned to that published version before closing the release.

### 10. Cognitive Complexity Review
- When changes touch `packages/trpc/**/*.ts`, AI agents should run `npm run complexity:check` and `npm run complexity:report`.
- CI enforces a cognitive-complexity threshold of `15`, with Biome (`complexity/noExcessiveCognitiveComplexity`, config in `biome.json`), per package source function.
- Treat the PR complexity report as a review signal for deltas and hotspots, not an automatic refactor mandate.
- Do not reduce complexity by weakening Nest-native architecture, public API clarity, validation behavior, or test coverage.

### 11. Mutation testing (Stryker — occasional targeted audit, local only, never in CI)

Mutation testing here is an **occasional, targeted audit — not a per-PR gate**.
Run it deliberately when you've written or reworked non-trivial logic in a file
and want to know whether its tests actually pin the behavior. It has found real
gaps here (a param-metadata `propertyKey` guard, redundant serializer branches),
so it is worth doing — occasionally and precisely. Plain `npm test` and CI are
unchanged; **CI never runs mutation testing.**

**Run it scoped, never full-package.** The command runner re-runs the whole
suite per mutant, so a full run is slow and a large surface can time out. Scope
to the one file you changed:

- `STRYKER_MUTATE='packages/trpc/generators/zod-serializer.ts' npx stryker run --concurrency 2`
  — low concurrency keeps RAM in check and avoids the CPU oversubscription that
  turns kills into timeouts. Read survivors from
  `reports/stryker-incremental.json` or `reports/mutation/mutation.html`.
- `npm run test:mutation` / `test:mutation:full` remain for incremental / full
  passes; expect them to be slow on a large surface.

**Verify a kill without re-running Stryker — the fast path.** Hand-apply the
surviving mutation to the source, run the plain suite (or just the one spec),
confirm your new test fails, then `git checkout --` to revert. This decouples
the slow "find survivors" step from a fast "prove the kill" step.

**If a run times out, kill the leftovers first** — a killed Stryker command can
leave detached test processes that starve the next run; `pgrep -f stryker`,
`kill -9`, confirm RAM recovered, then retry.

Treat each survivor by the doctrine: add a test that kills it; simplify
redundant code whose mutant is behaviorally equivalent (with a CHANGELOG note);
mark a genuine equivalent with `// Stryker disable next-line <Mutator>:
<reason>`; or, for timing/randomness, assert bounds/progression. Keep CI fast —
that is a deliberate contract.

### 12. Peer majors — NestJS 12 and the recipe for the next one

**The peer-major recipe (applied to NestJS 12 on 2026-09-06).** A new major of a
peer dependency is *widened into*, never *swapped to*:

1. Widen the published range in `packages/trpc/package.json`
   (`"@nestjs/common": "^11.0.0 || ^12.0.0"`, same for `@nestjs/core`).
2. Keep the devDependencies and the lockfile on the older major at first, so the
   default `npm ci` + suite + samples keep testing that end of the range.
3. Add the new end to the `nestjs-compat` matrix in `.github/workflows/ci.yml`.
   Each entry installs one end of the range on top of the lockfile with
   `--no-save` and runs the suite **and every sample** against it: the
   `11 floor` entry pins `11.0.0` exactly (the reason is written next to the
   pin), the `11 latest` entry
   floats on `^11.0.0`, and the default install is on 12. Both ends of the range are then
   tested claims, not assumptions. A floor is an install-graph fact, not a
   source fact: `11.0.0` is this package's floor because nothing it uses was
   added by a later 11.x, but `@nestjs/platform-fastify` 11.0.0 and 11.0.1
   shipped peering `^10`, so the entry pins fastify at `11.0.2` separately,
   and `@nestjs/config` (sample 09) has its own version line and its own
   field. Such sibling floors are not peer-range corrections — no consumer can
   reach the versions below them — and the published range changes only if
   the suite actually fails at a floor.
4. Prove what the tree actually is before running anything, because npm makes
   it easy to test a tree you did not ask for. The samples pin the `@nestjs/*`
   set to an exact version, so a root-only install either fails with ERESOLVE
   or nests the lockfile's major under each sample and the samples "pass on 11"
   while running on 12 — the leg installs with `--workspaces --include-workspace-root`.
   A downgrade that silently no-ops leaves the lockfile's version in place, and a peer conflict npm can override is a warning
   plus exit 0 that neither `npm ls` nor `--strict-peer-deps` reports
   afterwards (the previous 12 leg carried exactly that: sample 09's
   `@nestjs/config@^4` peers `^10 || ^11`, npm overrode it, and the run was
   green) — so the leg runs `scripts/check-nestjs-resolution.mjs`, which
   requires the *exact* pinned version from inside every workspace, fails on
   nested copies, and checks every peer range in the NestJS ecosystem — every
   installed package at any depth that is `@nestjs/*` or peers on one, this
   package's own published ranges included — against the tree the suite will
   run on. That final-tree check is the gate; grepping the install log for
   the warning was tried and dropped, because npm also prints it for
   transitional states that end coherent (replacing `@nestjs/*` under a
   package whose peers admit both majors prints dozens in the sibling repos
   for a tree the check then proves clean). The same script runs with no
   argument in `release:check`, against the lockfile.
5. Update the support line here, both README compatibility tables
   (`README.md` and `packages/trpc/README.md` — the one npm shows),
   `website/docs/support-policy.md`, `website/docs/installation.md`, and the
   claims matrix, in the same PR as the code and the leg.
   `scripts/check-compat-tables.mjs` (in `npm run release:check`) fails when
   any of them lags the manifest's `engines` floor or `@nestjs/*` peer range —
   the package README was left on Node `>=20` by the Node 20 sunset and on
   NestJS `11.x` by the first pass of this widening, which is why the check
   exists.

**The default install is on NestJS 12 since 2026-12-24.** The devDependencies
and the lockfile moved from 11 to 12 together, with the grouped Dependabot
update for the peer set. The published range did not change: NestJS 11 stays in
it for as long as NestJS patches 11, and the `nestjs-compat` matrix tests
`11 floor` and `11 latest` (`^11.0.0`) on every run. On that date 11 had 54% of
`@nestjs/core`'s weekly downloads and 12 had 30%
(`https://api.npmjs.org/versions/@nestjs%2Fcore/last-week`), so a red 11 leg
blocks a release like any other job. The next major follows the same order:
widen the published range, test the new end in a leg of its own, and move the
default install later, as a separate decision.

**NestJS 12 is ESM-only — never deep-import a directory index from `@nestjs/*`.**
`@nestjs/common` and `@nestjs/core` ship an exports map of
`{ ".", "./internal", "./*.js", "./*": "./*.js" }`. A deep import of a *file*
path such as `@nestjs/core/injector/constants` resolves (to
`./injector/constants.js`) and is fine. A deep import of a *directory* such as
`@nestjs/common/interfaces` does not: there is no `interfaces.js`, and ESM does
not resolve a directory index through `./*` — TS2307 at build time,
`ERR_MODULE_NOT_FOUND` at runtime. That one import was the only thing in this
package that broke on 12; it is now a local `type Controller = object` alias
(exactly how Nest 12 defines the type). `packages/trpc/test/nestjs-deep-imports.spec.ts`
enforces the rule: it scans every `.ts` file in the package for
`@nestjs/<pkg>/<subpath>` specifiers and fails unless `<subpath>.js` is a
regular file inside the installed package, on whichever Nest major is
installed. Do not work around it with a deeper path such as
`@nestjs/common/interfaces/controllers/controller.interface` — that is still an
internal path, and the type is plain `object` on 12 anyway.

**The specs load through ts-node's CommonJS hook, never an ESM loader.** The
`mocha` config in the root `package.json` requires `ts-node/register`, so a
spec loads NestJS 12 through `require(esm)`, as a consumer's CommonJS app does.
Do not add `--loader ts-node/esm`: its resolver does not support export
patterns with a suffix such as `./*.js`, so the
`@nestjs/common/pipes/validation.pipe.js` import inside `@nestjs/core` 12.5
resolves to `validation.pipe.js.js` and the suite stops before its first test.
The default install, which is on NestJS 12, catches a regression.

**The Node floor stays `>=22`; NestJS 12 needs `>=22.12` of it.** This package
publishes CommonJS, and a CommonJS app loads the ESM-only NestJS 12 through
Node's `require(esm)`, which is unflagged on Node `>=22.12` (and `>=20.19`,
below this package's floor). `engines.node` stays `>=22` because it describes
the whole peer range — the NestJS 11 end runs on any Node 22 — but every place
that states the floor (the support line above, both READMEs, the support
policy, installation) carries the `>=22.12` qualifier for 12, so nobody reads
`>=22` as "any Node 22 runs NestJS 12". Raising `engines` to `>=22.12` would
be a floor change for 11 users and is a separate decision.

**Dual CommonJS/ESM publishing is a dated non-goal; revisit in 2027.** Every
community NestJS library that supports 12 today (nestjs-cls, nestjs-pino, the
OpenTelemetry and throttler packages) publishes CommonJS and loads 12 through
`require(esm)` exactly as this package does, and no consumer has asked for ESM
output. An ESM or dual build is a breaking change with a real cost and no
demonstrated benefit, so do not start one "while at it". Revisit when a
consumer cannot load the package, or when those community libraries move.

**NestJS 12 reorders lifecycle hooks.** `onModuleInit`, `onApplicationBootstrap`
and the shutdown hooks now run by component hierarchy level, not by
registration order. Nothing in this package — code, tests, or samples — may
assume a cross-provider lifecycle order, and no test may assert one.
