The following proposes a future state for the hpe-design-system monorepo.

## Monorepo structure

```
hpe-design-system/
|-- apps/
|   |-- copilot/         (chat interface)
|   |-- docs/            (documentation, guidance, and examples)
|   |-- mcp-server/      (MCP server with tools to interact with DS)
|   |-- pocketbase/      (realtime database server, schema builder, validations, subscriptions, REST API, JavaScript SDK, admin app, auth-n, auth-z, )
|   |-- system-manager/  (admin management
|   |-- tokens-manager/
|-- packages/
|   |-- codemods/
|   |   |-- __tests__
|   |   |-- bin/
|   |   |-- transforms/
|   |   |-- package.json
|   |   |-- ...
|   |-- icons/
|   |   |-- font/
|   |   |-- grommet/
|   |   |   |-- src/
|   |   |   |   |-- icons/
|   |   |   |   |   |-- ...
|   |   |   |   |-- index.ts
|   |   |   |-- package.json
|   |   |   |-- vite.config.ts
|   |   |-- svg/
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