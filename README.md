<p align="center">
  <img src=".github/logo.svg" width="96" height="96" alt="">
</p>

<h1 align="center">Gateweave Guard</h1>

Security in one place for teams on Cloudflare. Guard reads your account's Security Insights, your
zones' WAF and bot activity, and the lockfiles of your repositories, and shows what is wrong in one
list. A finding becomes a Gateweave Track issue, or a fix pull request from Gateweave Agents.

Guard only reads. It never changes a Cloudflare setting or a repository by itself.

To run Guard on your own Cloudflare account, from a fresh clone to a connected account, follow the
[quickstart](docs/quickstart.md).

Your AI assistant can ask it what is wrong: paste `https://<your-guard>/mcp` into Claude Code or any
MCP client and sign in. See [docs/self-hosting.md](docs/self-hosting.md).

> **Status: early.** It works end to end and Gateweave runs it for its own account, but it is new:
> expect changes, and read [docs/architecture.md](docs/architecture.md) before you rely on it.

## Getting started

Guard runs on Node.js 24 and pnpm 12. From the repository root:

```sh
pnpm install
pnpm doctor      # checks Node, pnpm and the local setup, with fixes for anything missing
pnpm dev:setup   # once: creates .dev.vars and migrates the local D1 database
pnpm dev
```

The app runs on http://localhost:4760, with Workers, D1 and Durable Objects all local. To check a
change the way CI will, run `pnpm verify`.

## Scripts

| Command           | Purpose                                                                      |
| ----------------- | ---------------------------------------------------------------------------- |
| `pnpm install`    | Install dependencies                                                         |
| `pnpm doctor`     | Check the local toolchain and setup, with fixes for anything missing         |
| `pnpm dev:setup`  | One-time: create `.dev.vars` and migrate the local D1 database               |
| `pnpm dev`        | Run the app on http://localhost:4760 (Workers, D1 and Durable Objects local) |
| `pnpm check`      | Biome lint and format check (`pnpm format` fixes most findings)              |
| `pnpm typecheck`  | Type-check every package (regenerates Wrangler and route types first)        |
| `pnpm test`       | Run every test suite                                                         |
| `pnpm build`      | Production build                                                             |
| `pnpm verify`     | Everything CI runs: check, typecheck, test, build                            |
| `pnpm run deploy` | Build, apply D1 migrations, deploy                                           |
| `pnpm wrangler`   | The pinned Wrangler, run from the repository root                            |

Scope a script to one package with `pnpm --filter <name> <script>`, for example
`pnpm --filter @gateweave/guard-web test`. Wrangler commands that use the build output (`deploy`,
`versions upload`, `preview`) run from the repository root through `pnpm wrangler …`.

To contribute, see [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems privately, as
[SECURITY.md](SECURITY.md) describes.

Licensed under the GNU Affero General Public License v3.0 only.
