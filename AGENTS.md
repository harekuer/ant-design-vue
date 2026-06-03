# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

Ant Design Vue is a **Vue 3 component library** (not a multi-service app). There is no database, Docker Compose stack, or backend API to start for normal development.

### Node.js version

The VM default `node` on `PATH` is often **v22** (`/exec-daemon/node`). This legacy tree (Jest 25, webpack 4) works more reliably with **Node 16**:

```bash
export PATH="$HOME/.nvm/versions/node/v16.20.2/bin:$PATH"
```

Install once if missing: `nvm install 16` (after sourcing `~/.nvm/nvm.sh`).

### Install dependencies

There is **no committed `package-lock.json`**; CI generates one in a cache step. Locally use:

```bash
npm install --legacy-peer-deps
```

(`npm ci` fails without a lockfile; plain `npm install` may fail on peer-dep resolution with npm 8+.)

### Common commands

| Task                   | Command            | Notes                                            |
| ---------------------- | ------------------ | ------------------------------------------------ |
| Lint components        | `npm run lint`     | ESLint on `./components`                         |
| Unit tests (CI parity) | `npm test`         | Sets `WORKFLOW=true`, skips `demo.test*`         |
| Unit tests (full)      | `npm run test:dev` | Needs `antdv-demo` submodule populated           |
| Compile `lib/` + `es/` | `npm run compile`  | Uses `antd-tools/cli`                            |
| Examples playground    | `npm start`        | webpack-dev-server, `examples/` entry; see below |

### `antdv-demo` submodule

The git submodule `antdv-demo` (`tangjinzhou/antdv-demo`) holds documentation and demo markdown. It is **empty/unavailable** in many checkouts (private or removed remote). That blocks:

- `npm run dev:site` / `npm run dev:demo`
- `npm run test:dev` demo snapshot tests
- `examples/App.vue`, which imports `antdv-demo/docs/input/demo/basic.md`

For a minimal local examples server, ensure that file exists (or initialize the submodule if you have access).

### Examples dev server

From repo root (with Node 16 on `PATH`):

```bash
npm start -- --host 0.0.0.0 --port 8080
```

Default webpack config has no fixed port; **8080** is typical. The page mounts the input basic demo from `examples/App.vue`.

### Test snapshot drift

Without a pinned lockfile, `npm test` may report many **snapshot failures** (Vue 3 / `@vue/test-utils` HTML differences) while still executing the suite. CI uses a generated lockfile for reproducibility. Focused suites (e.g. `components/tag/__tests__/index.test.js`) are a good smoke check when full snapshots fail.

### Pre-commit hooks

`.huskyrc` runs `pretty-quick --staged` on pre-commit and `commitlint` on commit-msg. No separate Husky install step beyond `npm install`.
