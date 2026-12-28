# login

A minimal TanStack Start app with React, TypeScript and one server-rendered route.

## Run locally

Use Bun 1.5.0. On macOS or Linux, install it in your home directory with the
[official installer](https://bun.sh/) if needed.

```sh
curl -fsSL https://bun.sh/install | bash -s "bun-v1.5.0"
export PATH="$HOME/.bun/bin:$PATH"
bun --version
```

From the repository root, run

```sh
bun install --frozen-lockfile
bun run dev
```

Open http://localhost:3000 and edit `src/routes/index.tsx`. Add routes under
`src/routes`. The dev server and build regenerate `src/routeTree.gen.ts`.
Commit route tree changes alongside the routes.

## Check and preview

```sh
bun run typecheck
bun run build
bun run preview
```

Open the URL printed by the preview server to check the production build.
The blank starter has no test suite. Use Bun for dependency changes and
commit the updated `bun.lock`.
