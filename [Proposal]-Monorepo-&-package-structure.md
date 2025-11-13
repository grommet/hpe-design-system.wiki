The following proposes a future state for the hpe-design-system monorepo.

**Contents**
- [Monorepo structure](#monorepo-structure)
- [Packages](#packages)

## Monorepo structure

```
hpe-design-system/
|-- apps/
|   |-- copilot/          (chat interface for AI assistant)
|   |-- docs/             (documentation, guidance, and examples -- called aries-site as of Oct 2025)
|   |-- examples/         (storybook of the docs examples -- used to be in aries-core)
|   |-- mcp-client/       (MCP client agent)
|   |-- mcp-server/       (MCP server with tools to interact with DS)
|   |-- pocketbase-app/   (realtime database server, schema builder, validations, subscriptions, REST API, JavaScript SDK, admin app, auth-n, auth-z, )
|   |-- storybook/        (public storybook)
|   |-- system-manager/   (asset manager, workflows, dashboards, adoption tracker)
|   |-- tokens-manager/   (design tokens admin)
|-- packages/             (packages published to NPM)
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
|   |-- icons-svg/        (svg files)
|   |-- icons-font/         (web fonts .woff, .ttf, .eot, + CSS)
|   |   |   |-- src/
|   |   |   |-- package.json
|   |   |   |-- ...
|   |-- icons-grommet/      (HPE icons for Grommet)
|   |   |   |-- src/
|   |   |   |   |-- icons/
|   |   |   |   |   |-- ...
|   |   |   |   |-- index.ts
|   |   |   |-- package.json
|   |   |   |-- vite.config.ts
|   |-- linter/           (static code analysis and quality)
|   |-- themes/           (hpe themes for targeted UI libraries)
|   |   |-- core/
|   |   |-- react/
|   |-- ui-components/    (UI libraries for targeted Web frameworks)
|   |   |-- core/         (Web Component UI library)
|   |   |-- react/        (React-based UI library)
|   |-- ...
|   sandbox/              (demo apps and prototypes)
|   |-- grommet-app/
|   |-- native-web/
|   |-- tailwind-app/
|   |-- proto-manage-saved-views/
|   |-- ...
|-- shared/               (utilities to share across local projects)
|   |-- aries-core/       (Internal UI library. Code examples which can be consumed across repo's projects, especially from /apps dir)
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

## Packages

```
@hpe-design/codemods
@hpe-design/design-tokens
@hpe-design/eslint-plugin-hpe
@hpe-design/icons-svg
@hpe-design/icons-grommet
@hpe-design/icons-webfont
@hpe-design/theme-core
@hpe-design/theme-react
@hpe-design/ui-components-core
@hpe-design/ui-components-react
```





.