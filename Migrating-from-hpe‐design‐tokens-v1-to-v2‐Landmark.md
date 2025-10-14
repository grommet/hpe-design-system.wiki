`hpe-design-tokens` v2-Landmark provides designers and developers greater alignment with HPE’s refreshed visual identity by introducing an updated set of design tokens that reflect the new base color palette and design language.

## Contents

* [Key benefits](#key-benefits)
* [Notable changes](#notable-changes)
  * [New primitive colors](#new-primitive-colors)
  * [New semantic colors](#new-semantic-color)
    * [Data visualisations colors](#data-visualisations-colors)
    * [Status color update](#status-color-update)
    * [New semantic color](#new-semantic-color)
    * [New primary button treatment](#new-primary-button-treatment)
  * [New font face: Introducing Graphik](#new-font-face-introducing-graphik)
  * [New HPE icons](#hpe-icons)
  * [Removed colors](#removed-colors)
* [Upgrading to v2.x](#upgrading-to-v2.x)


## Key benefits 

Complimenting HPE’s updated brand expression, **HPE Designs Tokens v2-Landmark** delivers a refined set of design tokens aligned with the new base color palette, typography, and updated design language.

This release ensures foundational styles - such as color, spacing, typography, and elevation - are consistent across all digital products and experiences. `hpe-design-tokens` v2-Landmark updates the previous set of primitives and semantic values to align with HPE brand.

### Brand-aligned color strategy

In line with updated brand guidelines, the primary color palette for both interactive and non-interactive elements is composed of greys and greens. These colors make up the majority of the interface, supporting a crisp, minimal aesthetic reinforcing clarity, consistency, and a modern visual identity across the design system.

<img width="450" height="60" alt="Primary palette colors of cool greys and HPE greens" src="https://github.com/user-attachments/assets/f6bd0aa9-79e2-45c7-9a92-ad93fa86fc04" />

<br />
<br />

**Example user interface with v2-Landmark theme applied**

<img width="608" height="477" alt="Dashboard hub with representative key metrics and quick access links." src="https://github.com/user-attachments/assets/a1c55c24-c6a1-4db2-ad20-674ce74feb3c" />

### Text, surfaces and borders
Text, icons and borders are use new cooler greys from the primary palette.

| Light mode | Dark mode |
| -- | -- |
|<img width="461" height="473" alt="Example assets rendered with cool greys on light background" src="https://github.com/user-attachments/assets/bb7e66d8-364a-410c-8852-0554fcc9168c" />|<img width="461" height="473" alt="Example assets rendered with cool greys on dark background" src="https://github.com/user-attachments/assets/8bab4467-e278-4334-a908-467697d7ac75" />|

## Notable changes

### New primitive colors
As part of HPE’s new identity, we’ve introduced a new set of base (primitive) colors - the foundational values behind our Design System. These updated colors replace the previous primitives and are now aligned with the refreshed visual theme, ensuring consistency across all digital experiences.

While “primitive colors” may be a technical term, their impact is broad: they drive our semantic tokens, which define how color appears across components and interfaces. In practice, this means applications and websites will begin to reflect the new palette, with refined background, text, and accent colors that feel more modern and aligned with HPE’s updated brand.

The new palette reflects a more intentional approach to color - prioritizing clarity, contrast, and harmony across interfaces. While the changes may appear subtle, they bring a noticeable refinement to backgrounds, text, and accents, helping create a more consistent and polished experience.

You may also notice a cooler tone throughout the palette, particularly in the greys. This shift supports the overall visual direction of the theme, contributing to a cleaner and more contemporary feel.

<img width="440" height="708" alt="All Colors" src="https://github.com/user-attachments/assets/15cbbcba-9537-4e0a-ad4e-4d9c1a147d15" />

----------------------------------------------------

### New semantic colors

#### Data visualisations colors
We’ve introduced an improved data visualization palette, developed in collaboration with our brand and product design teams. This updated set features more vibrant, brand-aligned colors that enhance clarity and usability across charts and visual components.

The new palette is designed to reduce visual conflict with status colors, making it easier to distinguish between data and system feedback. Overall, it brings a more cohesive and accessible visual experience to our products.

<img width="404" height="40" alt="Data visualization colors" src="https://github.com/user-attachments/assets/b6d02d09-4334-417d-94cb-fe317f062293" />

&nbsp;

<img width="387" height="172" alt="Example meter chart with data visualization colors applied" src="https://github.com/user-attachments/assets/d1c14deb-5a06-4d49-a8b4-468429181ea6" />

#### Status color update

Status colors remain an essential part of the design token system, used to help communicate key states such as success, warning, error, and information. The most notable change is the info status color, which now uses the new brand blue, ensuring consistency with the refreshed visual identity.

##### Status backgrounds

<img width="300" height="60" alt="Critical, warning, okay, and okay status color backgrounds" src="https://github.com/user-attachments/assets/25db24da-f137-4a60-969e-eda6e028592e" />

&nbsp;

<img width="400" height="209" alt="notification messages with status colors applied" src="https://github.com/user-attachments/assets/ff51ea95-fbf8-4e1f-835e-6387152e4a94" />

#### New semantic color
A new color `color.background.neutral.xstrong.hover` has been added. This is used for the new Primary button's hover state.

<img width="243" height="68" alt="Dark grey color swatch" src="https://github.com/user-attachments/assets/e2c8f468-9097-4eab-8a06-660b2a362d5c" />

#### New primary button treatment
The primary button now features dark tones from the updated neutral palette.

<img width="354" height="350" alt="Primary buttons showing all interactive states in light and dark modes" src="https://github.com/user-attachments/assets/c3e3b6eb-dfd2-49f0-9f5b-7a7702a9876b" />

-----------------------------------------

### New font face: Introducing Graphik

One of the most significant changes in the Landmark update is the introduction of a new typeface: Graphik, which replaces MetricHPE as the primary font across the design system.

All design tokens and styles, headings and paragraph text, have been updated to include the new font, and are immediately available for use. The component library is also using these styles. This change ensures visual consistency and alignment with the refreshed brand identity.

<img width="316" height="239" alt="Headings using Graphik font face at various sizings" src="https://github.com/user-attachments/assets/38adb5ea-e433-42bd-82de-138e0849fc64" />

&nbsp;

<img width="880" height="130" alt="Paragraph using Graphik font face" src="https://github.com/user-attachments/assets/524d7821-93f0-48de-93b0-0e6a2b447a4f" />

------------------------------------------

### HPE icons
The v2-Landmark theme now features the newly introduced set of rounded HPE icons, enhancing visual consistency and modern appeal. To achieve landmark styling, in addition to upgrading to `hpe-design-tokens` v2-Landmark, users of `grommet-icons` should migrate to `@hpe-design/icons-grommet`. [Icon migration guide](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-grommet%E2%80%90icons-to-@hpe%E2%80%90design%5Cicons%E2%80%90grommet)

<img width="224" height="33" alt="HPE Icons" src="https://github.com/user-attachments/assets/28da983b-e2be-454e-9dc9-b93ede87fff3" />

## Removed colors
The following colors have been removed:

### Decorative colors
While likely less utilized by product designers, the new Landmark theme introduces a more streamlined palette for decorative colors. Since decorative colors are true-to-brand, several previously available options have been deprecated to maintain brand integrity. As a result, the following semantic colors have been removed.

- `color.decorative.red`
- `color.decorative.yellow`
- `color.decorative.orange`
- `color.decorative.teal`

### Substituting red
**If you used red as a critical status color you can use these tokens instead:**

`color.border.critical`
`color.icon.critical`
`color.text.critical`
`color.background.critical`
`color.foreground.critical`

<img width="215" height="332" alt="Colors" src="https://github.com/user-attachments/assets/27e9ef9e-272d-4692-93eb-7199e148e007" />


### Substituting yellow & orange
If you used decorative yellow or orange as a warning color you can use these color tokens instead:

`color.border.warning`
`color.icon.warning`
`color.background.warning`
`color.foreground.warning`

<img width="221" height="194" alt="Colors2" src="https://github.com/user-attachments/assets/939e4c3d-ba52-4fd6-a72a-4da04a8bb1b7" />


### All other colors
For all other colors, please make sure to substitute the removed colors with another appropriate color from the decorative set that suits the use case.

<img width="205" height="333" alt="Frame 2131328794" src="https://github.com/user-attachments/assets/09849541-64a4-4985-9c03-eab7b2093623" />

## Upgrading to v2.x

**Upgrade `hpe-design-tokens`**
```bash
# NPM
npm install hpe-design-tokens@2 --save

# Yarn
yarn upgrade hpe-design-tokens@2

# Pnpm
pnpm update hpe-design-tokens@2
```

**Update font face**
```diff
-@font-face {
-            font-family: "Metric";
-            src: url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Regular.woff2") format('woff2'),
-                 url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Regular.woff") format('woff');
-          }
-          @font-face {
-            font-family: "Metric";
-            src: url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Regular.woff2") format('woff2'),
-                 url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Regular.woff") format('woff');
-            font-weight: 400;
-          }
-          @font-face {
-            font-family: "Metric";
-            src: url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Bold.woff2") format('woff2'),
-                 url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Bold.woff") format('woff');
-            font-weight: 700;
-          }
-          @font-face {
-            font-family: "Metric";
-            src: url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Semibold.woff2") format('woff2'),
-                 url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Semibold.woff") format('woff');
-            font-weight: 600;
-          }
-          @font-face {
-            font-family: "Metric";
-            src: url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Medium.woff2") format('woff2'),
-                 url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Medium.woff") format('woff');
-            font-weight: 500;
-          }
-          @font-face {
-            font-family: "Metric";
-            src: url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Light.woff2") format('woff2'),
-                 url("https://www.hpe.com/content/dam/hpe/fonts/metric-hpe-web/MetricHPE-Web-Light.woff") format('woff');
-            font-weight: 100;
-          }
+@font-face {
+            font-family: "Graphik";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphik-Regular-Web.woff2") format('woff2');
+          }
+          @font-face {
+            font-family: "Graphik";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphik-Regular-Web.woff2") format('woff2');
+            font-weight: 400;
+          }
+          @font-face {
+            font-family: "Graphik";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphik-Bold-Web.woff2") format('woff2');
+            font-weight: 700;
+          }
+          @font-face {
+            font-family: "Graphik";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphik-Semibold-Web.woff2") format('woff2');
+            font-weight: 600;
+          }
+          @font-face {
+            font-family: "Graphik";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphik-Medium-Web.woff2") format('woff2');
+            font-weight: 500;
+          }
+          @font-face {
+            font-family: "Graphik";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphik-Extralight-Web.woff2") format('woff2');
+            font-weight: 100;
+          }
+          @font-face {
+            font-family: "GraphikXXCondensed";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphikXXCondensed-Regular-Web.woff2") format('woff2');
+          }
+          @font-face {
+            font-family: "GraphikXXCondensed";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphikXXCondensed-Regular-Web.woff2") format('woff2');
+            font-weight: 400;
+          }
+          @font-face {
+            font-family: "GraphikXXCondensed";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphikXXCondensed-Bold-Web.woff2") format('woff2');
+            font-weight: 700;
+          }
+          @font-face {
+            font-family: "GraphikXXCondensed";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphikXXCondensed-Semibold-Web.woff2") format('woff2');
+            font-weight: 600;
+          }
+          @font-face {
+            font-family: "GraphikXXCondensed";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphikXXCondensed-Medium-Web.woff2") format('woff2');
+            font-weight: 500;
+          }
+          @font-face {
+            font-family: "GraphikXXCondensed";
+            src: url("https://www.hpe.com/content/dam/hpe/fonts/graphik/HPEGraphikXXCondensed-Extralight-Web.woff2") format('woff2');
+            font-weight: 100;
+          }
```

**Component tokens**

No changes required. 🎉 

**Audit any use of deprecated colors**

[Removed colors](#removed-colors)

