The following proposes a future state for the hpe-design-system monorepo.

## Monorepo structure

```
hpe-design-system/
|-- apps/
|   |-- copilot/         (chat interface)
|   |-- docs/            (documentation, guidance, and examples)
|   |-- mcp-server/      (MCP server with tools to interact with DS)
|   |-- pocketbase/      (realtime database server, schema builder, validations, subscriptions, REST API, JavaScript SDK, admin app, auth-n, auth-z, )
|   |-- system-manager/  (asset manager, workflows, dashboards, adoption tracker)
|   |-- tokens-manager/  (design tokens admin)
|-- packages/
|   |-- codemods/
|   |   |-- __tests__
|   |   |-- bin/
|   |   |-- transforms/
|   |   |-- package.json
|   |   |-- ...
|   |-- design-tokens/
|   |   |-- src/
|   |   |-- tokens/
|   |   |-- package.json
|   |   |-- ...
|   |-- icons/       (HPE icons)
|   |   |-- core/        (svg files)
|   |   |-- font/        (web fonts .woff, .ttf, .eot, + CSS)
|   |   |   |-- src/
|   |   |   |-- package.json
|   |   |   |-- ...
|   |   |-- grommet/     ()
|   |   |   |-- src/
|   |   |   |   |-- icons/
|   |   |   |   |   |-- ...
|   |   |   |   |-- index.ts
|   |   |   |-- package.json
|   |   |   |-- vite.config.ts
|   |-- ui-components/
|   |-- ...
|-- shared/
|   |-- hooks/
|   |   |-- __tests__/
|   |   |-- src/
|   |   |-- package.json
|   |   |-- tscofig.json
|   |   |-- vitest.config.ts
|   |-- ...
|-- package.json (monorepo root)
|-- pnpm-workspace.yaml (or lerna.json)
|-- ...
```