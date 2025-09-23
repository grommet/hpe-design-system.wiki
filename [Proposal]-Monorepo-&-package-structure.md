The following proposes a future state for the hpe-design-system monorepo.

## Monorepo structure

```
hpe-design-system/
|-- apps/
|   |-- copilot/          (interactive agent)
|   |-- docs/             (documentation, guidance, and examples)
|   |-- mcp-server/       (MCP server with tools to interact with DS)
|   |-- pocketbase/       (realtime database server, schema builder, validations, subscriptions, REST API, JavaScript SDK, admin app, auth-n, auth-z, )
|   |-- system-manager/   (asset manager, workflows, dashboards, adoption tracker)
|   |-- tokens-manager/   (design tokens admin)
|-- packages/
|   |-- codemods/         (code transforms to assist migrations)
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
|   |-- icons/            (HPE icons)
|   |   |-- core/         (svg files)
|   |   |-- font/         (web fonts .woff, .ttf, .eot, + CSS)
|   |   |   |-- src/
|   |   |   |-- package.json
|   |   |   |-- ...
|   |   |-- grommet/      (HPE icons for Grommet)
|   |   |   |-- src/
|   |   |   |   |-- icons/
|   |   |   |   |   |-- ...
|   |   |   |   |-- index.ts
|   |   |   |-- package.json
|   |   |   |-- vite.config.ts
|   |-- linter/           (static code analysis and quality)
|   |-- ui-components/
|   |-- ...
|-- shared/               (utilities to share across local projects)
|   |-- hooks/
|   |   |-- __tests__/
|   |   |-- src/
|   |   |-- package.json
|   |   |-- tsconfig.json
|   |   |-- vitest.config.ts
|   |-- ...
|-- package.json          (monorepo root)
|-- pnpm-workspace.yaml   (or lerna.json)
|-- ...
```

> fsadfads