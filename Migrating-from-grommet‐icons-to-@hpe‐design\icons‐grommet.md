HPE Icons are HPE specific icons complimenting HPE's new logo, typeface, and colors introduced in [hpe-design-tokens, v2 - Landmark](link to v2.0.0 release notes).

`@hpe-design/icons-grommet` provides HPE Icons for React applications built with Grommet and target HPE specific use cases.

## Contents

* [Key benefits](#key-benefits)
* [Notable differences](#notable-differences)
* [Naming convention](#naming-convention)
* [Migration](#migration)

## Key benefits

- **Curated, HPE specific icon set** - HPE Icons are a subset of those previously provided in `grommet-icons`. Duplicative, ambiguous, and non-HPE specific icons have been removed. See [icon migration](link to section) for suitable replacements.
- **Improved naming** - Semantically named icons prescribing which icon icon is suited for the use case.
- **Design-to-code parity** - Icon names within Figma and this library have one-to-one parity for design-to-code consistency.
- **Seamless integration** - All icons work seamlessly with `grommet` and `grommet-theme-hpe`.

## Notable differences

Differences between `grommet-icons` and `@hpe-design/icons-grommet` include:

- Namespace remapping
  - Consolidated status icons. 
  - safdasffds
- **Removals**
  - Brand, social, and product badges (e.g. Facebook, Figma, Ubuntu, etc.) [Deprecated badges](link to section)
  - Icon glyphs sans known HPE use cases [Removals](link to section)

## Naming convention

Icon naming convention follows `[entity | concept] - [action | context] - [style | variant] - [modifier]`.

## Migration

### Summary

### Package migration

Remove `grommet-icons` as a dependency.
```bash
# NPM
npm uninstall grommet-icons

# Yarn
yarn remove grommet-icons

# Pnpm
pnpm uninstall grommet icons

```

Install `@hpe-design/icons-grommet`.
```
# NPM
npm install @hpe-design/icons-grommet

# Yarn
yarn add @hpe-design/icons-grommet

# Pnpm
pnpm install @hpe-design/icons-grommet
```
