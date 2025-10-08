HPE Icons are HPE specific icons complimenting HPE's new logo, typeface, and colors introduced in [hpe-design-tokens, v2 - Landmark](link to v2.0.0 release notes).

`@hpe-design/icons-grommet` provides HPE Icons for React applications built with Grommet and target HPE specific use cases.

## Overview

**From:** `grommet-icons`<br />
**To:** `@hpe-design/icons-grommet`

This migration introduces an updated icon library with improved naming consistency, clearer semantics, and refined visual alignment.
Some icons remain unchanged, others are deprecated, and several have been remapped to new names for consistency.

## Contents

* [Key benefits](#key-benefits)
* [Notable differences](#notable-differences)
* [Naming convention](#naming-convention)
* [Migration](#migration)
  * [Change types](#change-types)
  * [Update libraries](#update-libraries)
  * [Update library imports](#update-library-imports)
  * [Update remapped icon names](#update-remapped-icon-names)
* [Mapping reference](#mapping-reference)
  * [New](#new)
  * [Remapped](#remapped)
  * [Deprecated](#deprecated)
  * [Unchanged](#unchanged)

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

### Change types


| <div style="width: 384px;">Category</div> | Description | Action Required |
| -- | -- | -- |
| 🌟 New | Icon is a new addition to the set. | No migration steps required. |
| ✅ No change | Icon name and purpose are identical between libraries. | Repoint library — existing imports will continue to work. |
| ⚠️ Deprecated | Icon is removed with no direct replacement. | Review each use; replace with a suitable semantic or visual alternative. |where appropriate. Request help from the DS team if no candidate is found. |
| 🔁 Remapped | Icon name or glyph meaning has changed. | Update import paths and component references according to the mapping table provided. |
| 🌟 New | Icon is a new addtion to the set. | No migration steps required. |



### Update libraries

Remove `grommet-icons` as a dependency. Install `@hpe-design/icons-grommet`.
```bash
# NPM
npm uninstall grommet-icons
npm install @hpe-design/icons-grommet

# Yarn
yarn remove grommet-icons
yarn add @hpe-design/icons-grommet

# Pnpm
pnpm uninstall grommet icons
pnpm install @hpe-design/icons-grommet

```


### Update library imports

Replace `grommet-icons` with `@hpe-design/icons-grommet` for all imports.
```diff
- import { Alert } from 'grommet-icons';
+ import { Alert } from '@hpe-design/icons-grommet';
```

### Update remapped icon names

Use the mapping reference tables for suitable replacements.
```diff
- import { StatusCriticalSmall } from 'grommet-icons';
+ import { StatusCritical } from `@hpe-design/icons-gromme`;
```

## Mapping reference

### New

### Remapped

### Deprecated

### Unchanged
