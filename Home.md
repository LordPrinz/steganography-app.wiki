# Steganography App

Image steganography web app: hide and recover data using **LSB**, **DCT (Koch–Zhao)** and **Haar DWT + QIM**, with a robustness lab that benchmarks each method against JPEG compression, resizing and blur.

- **Architecture & decisions:** [docs/DESIGN.md](Design)
- **Workflow, roles & conventions:** [CONTRIBUTING.md](Contributing)
- **Wiki:** generated from these docs on every merge to `main` ([`wiki.yml`](https://github.com/LordPrinz/steganography-app/blob/main/.github/workflows/wiki.yml)); edit the files in this repository, not the wiki
- **Board:** GitHub Projects → _Steganography App_

## Stack

| Layer             | Tech                                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Runtime / tooling | [Bun](https://bun.com) 1.4 — package manager, test runner, `Bun.serve`, `Bun.SQL`, `Bun.s3`, `Bun.Image`, `Bun.password` |
| Frontend          | Next.js 16 (App Router), React 19, Tailwind CSS 4, TanStack Query                                                        |
| API & worker      | Bun + TypeScript, Zod contracts                                                                                          |
| Database          | PostgreSQL via `Bun.SQL`, plain SQL migrations                                                                           |
| Object storage    | Cloudflare R2 via `Bun.s3` (RustFS locally)                                                                              |
| Cache / limits    | Redis via Bun `RedisClient`                                                                                              |
| Quality           | Biome, TypeScript strict, Husky git hooks, GitHub Actions                                                                |

## Repository layout

```
apps/
  api/            HTTP API (Bun.serve)
  worker/         background jobs: encoding, decoding, robustness experiments
  web/            Next.js frontend
packages/
  stego-engine/   steganographic methods, payload framing, metrics — pure TS, no I/O
  image-io/       decoding / encoding / attacks on top of Bun.Image
  native/         pixel kernels in C, loaded through bun:ffi
  contracts/      Zod schemas shared by api and web
  db/             SQL migrations, migration runner, row types (Bun.SQL)
  storage/        ObjectStore port, S3 adapter (Bun.S3Client) and in-memory fake
infra/            docker-compose for Postgres, Redis, RustFS (S3) and Caddy
tools/
  bench/          robustness bench CLI: method x attack x image matrix, CSV/JSON output
scripts/          git hooks and GitHub automation (Bun scripts)
docs/             design docs and ADRs
```

## Getting started

Requirements: Bun ≥ 1.4.4, Docker, a C compiler (Xcode command line tools, gcc or clang).

```bash
bun install            # also installs the git hooks and builds the C kernels
cp .env.example .env   # then set JWT_SECRET (openssl rand -base64 48), HANDOFF_ENCRYPTION_KEY and KEY_ENCRYPTION_KEY (each openssl rand -base64 32)
bun run infra:up       # Postgres :5432, Redis :6379, RustFS S3 :9000 (console :9001/rustfs/console/), Caddy :8080
bun run db:migrate
bun run dev            # api :4000, worker, web :3000
```

http://localhost:3000 is enough for everyday work. To test per-IP rate limits, browse
http://localhost:8080 instead (Caddy in front of Next sets the client IP; see `docs/DESIGN.md`) and set
`APP_ORIGIN=http://localhost:8080` in `.env`.

## Scripts

| Command                       | What it does                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| `bun run dev`                 | api + worker + web in watch mode                                                                        |
| `bun run check` / `check:fix` | Biome lint + format                                                                                     |
| `bun run typecheck`           | `tsc` in every workspace                                                                                |
| `bun test`                    | all tests (DB / Redis / S3 tests need `TEST_DATABASE_URL` / `TEST_REDIS_URL` / `TEST_S3_*`)             |
| `bun run build`               | production build of the web app                                                                         |
| `bun run e2e`                 | Playwright happy path (`tools/e2e`); needs `infra:up`, `db:migrate`, one-time `bunx playwright install` |
| `bun run db:new <name>`       | new empty migration `packages/db/migrations/NNNN_<name>.sql`                                            |
| `bun run db:migrate`          | apply migrations                                                                                        |
| `bun run native:build`        | rebuild the C kernels (`packages/native/build/`)                                                        |
| `bun run native:sanitize`     | run the C kernels under ASan + UBSan                                                                    |
| `bun run bench <images…>`     | robustness matrix to a table, `--csv`/`--json` for rows; `--help`, `--preset koch-zhao`                 |
| `bun run native:bench`        | benchmark TS vs TinyCC vs `-O3` on a 12 MP image                                                        |
| `bun run native:format`       | format the C sources (clang-format 19.1.7 through `pipx`)                                               |

### End-to-end test

`bun run e2e` drives a real browser through sign up, upload, encode, download, decode (chosen method and
auto), lab mode A and the history. It needs the Docker services, a migrated database and the `.env` from
`.env.example`, and starts the API, worker and web app itself unless they already run. Install the browser once
with `bunx playwright install chromium` in `tools/e2e`.

Sign-ups are limited to 5 an hour per client IP. The test sends its own `X-Client-IP`, which the API only believes
from `TRUSTED_PROXIES` (set in `.env.example`). Without `TRUSTED_PROXIES`, wait out the limit or delete the `stego:ratelimit:register-ip:*`
keys in Redis.

## Architecture decision records

| #   | Decision | Status |
| --- | --- | --- |
| [0001](ADR-0001-Monorepo-on-Bun-workspaces) | Monorepo on Bun workspaces | accepted |
| [0002](ADR-0002-Bun-built-ins-over-libraries) | Bun built-ins over libraries | accepted |
| [0003](ADR-0003-Redis-for-ephemeral-shared-state) | Redis for ephemeral shared state | accepted |
| [0004](ADR-0004-Pixel-kernels-in-C-via-bunffi) | Pixel kernels in C via bun:ffi | accepted |
| [0005](ADR-0005-Stego-codec-interface) | Stego codec interface | accepted |
| [0006](ADR-0006-Error-correction-as-a-method-wrapper) | Error correction as a method wrapper | accepted |
| [0007](ADR-0007-Koch–Zhao-coefficient-pair-and-strength) | Koch–Zhao coefficient pair and strength | accepted |
| [0008](ADR-0008-Haar-DWT-+-QIM-band,-level-and-step) | Haar DWT + QIM: band, level and step | accepted |
| [0009](ADR-0009-Layered-embedding-LSB,-DCT-and-DWT-in-one-image) | Layered embedding: LSB, DCT and DWT in one image | accepted |
| [0010](ADR-0010-User-steganography-keys) | User steganography keys | accepted; superseded in part by [ADR 12](0012-per-image-placement-keys.md) |
| [0011](ADR-0011-Deployment-on-a-VM-with-Compose-and-Caddy) | Deployment on a VM with Compose and Caddy | accepted |
| [0012](ADR-0012-Per-image-placement-keys-and-a-server-side-key-envelope) | Per-image placement keys and a server-side key envelope | accepted |
| [0013](ADR-0013-Recipes-for-sharing-one-image) | Recipes for sharing one image | accepted |
