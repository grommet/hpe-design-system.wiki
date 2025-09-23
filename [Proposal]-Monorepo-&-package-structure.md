The following proposes a future state for the hpe-design-system monorepo.

## Monorepo structure

```
hpe-design-system/
|-- apps/
|   |-- copilot/
|   |--mcp-server/
|   |-- system-manager/
|   |-- tokens-manager/
|-- packages/
|   |__codemods/
|   |-- icons/
|   |   |-- font/
|   |   |-- grommet/
|   |   |   |-- icons/
|   |   |   |   |-- index.ts
|   |   |   |-- package.json
|   |   |   |-- vite.config.ts

|   |  |-- svg/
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