`hpe-design-tokens` v2-Landmark provides designers and developers greater alignment with HPE’s refreshed visual identity by introducing an updated set of design tokens that reflect the new base color palette and design language.

## Contents

* [Key benefits](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-tokens-v1-to-v2-%28landmark%29/_edit#key-benefits)
* [New primitive colors](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-tokens-v1-to-v2-%28landmark%29/_edit#new-primitive-colors)
* [New Semantic color](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-tokens-v1-to-v2-%28landmark%29/_edit#new-semantic-color)
* [Typography Update: Introducing Graphik](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-tokens-v1-to-v2-%28landmark%29/_edit#typography-update-introducing-graphik)
* [HPE icons](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-tokens-v1-to-v2-%28landmark%29/_edit#hpe-icons)
* [Removed colors](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-tokens-v1-to-v2-%28landmark%29/_edit#removed-colors)


## Key benefits 

Complimenting HPE’s updated brand expression, **HPE Designs Tokens v2-Landmark** delivers a refined set of design tokens aligned with the new base color palette, typography, and updated design language.

This release ensures foundational styles - such as color, spacing, typography, and elevation - are consistent across all digital products and experiences. `hpe-design-tokens` v2-Landmark updates the previous set of primitives and semantic values to align with HPE brand.

### Brand-aligned color strategy

In line with updated brand guidelines, the primary color palette for both interactive and non-interactive elements is composed of greys and greens. These colors make up the majority of the interface, supporting a crisp, minimal aesthetic reinforcing clarity, consistency, and a modern visual identity across the design system.

<img width="450" height="60" alt="Primary palette colors of cool greys and HPE greens" src="https://github.com/user-attachments/assets/f6bd0aa9-79e2-45c7-9a92-ad93fa86fc04" />

<br />
<br />

**Example user interface with v2-Landmark theme applied**

<img width="675" height="530" alt="Dashboard hub with representative key metrics and quick access links." src="https://github.com/user-attachments/assets/a1c55c24-c6a1-4db2-ad20-674ce74feb3c" />

### Text, surfaces and borders
Text, icons and borders are use new cooler greys from the primary palette.

| Light mode | Dark mode |
| -- | -- |
|<img width="569" height="584" alt="Example assets rendered with cool greys on light background" src="https://github.com/user-attachments/assets/bb7e66d8-364a-410c-8852-0554fcc9168c" />|<img width="569" height="584" alt="Example assets rendered with cool greys on dark background" src="https://github.com/user-attachments/assets/8bab4467-e278-4334-a908-467697d7ac75" />|



## New primitive colors
As part of HPE’s new identity, we’ve introduced a new set of base (primitive) colors - the foundational values behind our Design System. These updated colors replace the previous primitives and are now aligned with the refreshed visual theme, ensuring consistency across all digital experiences.

While “primitive colors” may be a technical term, their impact is broad: they drive our semantic tokens, which define how color appears across components and interfaces. In practice, this means applications and websites will begin to reflect the new palette, with refined background, text, and accent colors that feel more modern and aligned with HPE’s updated brand.

The new palette reflects a more intentional approach to color - prioritizing clarity, contrast, and harmony across interfaces. While the changes may appear subtle, they bring a noticeable refinement to backgrounds, text, and accents, helping create a more consistent and polished experience.

You may also notice a cooler tone throughout the palette, particularly in the greys. This shift supports the overall visual direction of the theme, contributing to a cleaner and more contemporary feel.


<img width="880" height="1416" alt="All Colors" src="https://github.com/user-attachments/assets/15cbbcba-9537-4e0a-ad4e-4d9c1a147d15" />


### Data visualisations colors
We’ve introduced an improved data visualization palette, developed in collaboration with our brand and product design teams. This updated set features more vibrant, brand-aligned colors that enhance clarity and usability across charts and visual components.

The new palette is designed to reduce visual conflict with status colors, making it easier to distinguish between data and system feedback. Overall, it brings a more cohesive and accessible visual experience to our products.

<img width="808" height="80" alt="Frame 2131328911" src="https://github.com/user-attachments/assets/b6d02d09-4334-417d-94cb-fe317f062293" />

&nbsp;

<img width="387" height="172" alt="Frame 1087793" src="https://github.com/user-attachments/assets/d1c14deb-5a06-4d49-a8b4-468429181ea6" />

### Status color update

Status colors remain an essential part of the design token system, used to help communicate key states such as success, warning, error, and information. The most notable change is the info status color, which now uses the new brand blue, ensuring consistency with the refreshed visual identity.

### Status backgrounds

<img width="502" height="101" alt="Frame 2131328685" src="https://github.com/user-attachments/assets/25db24da-f137-4a60-969e-eda6e028592e" />

&nbsp;

<img width="502" height="261" alt="Frame 2131328910" src="https://github.com/user-attachments/assets/ff51ea95-fbf8-4e1f-835e-6387152e4a94" />

## New semantic color
A new color `color.background.neutral.xstrong.hover` has been added. This is for use in our new Primary buttons’ hover state.

<img width="304" height="85" alt="Frame 2131328942" src="https://github.com/user-attachments/assets/e2c8f468-9097-4eab-8a06-660b2a362d5c" />

### New primary button treatment
The primary button now features dark tones from the updated neutral palette.

<img width="512" height="505" alt="Button - primary" src="https://github.com/user-attachments/assets/c3e3b6eb-dfd2-49f0-9f5b-7a7702a9876b" />

## Typography Update: Introducing Graphik

One of the most significant changes in the Landmark update is the introduction of a new typeface: Graphik, which replaces HPE Metric as the primary font across the design system.

All design tokens and styles, headings and paragraph text, have been updated to include the new font, and are immediately available for use. The component library is also using these styles. This change ensures visual consistency and alignment with the refreshed brand identity.

<img width="316" height="239" alt="Headings" src="https://github.com/user-attachments/assets/38adb5ea-e433-42bd-82de-138e0849fc64" />

&nbsp;

<img width="880" height="130" alt="Frame 2131328943" src="https://github.com/user-attachments/assets/524d7821-93f0-48de-93b0-0e6a2b447a4f" />

## HPE icons
The updated theme now features the newly introduced set of rounded HPE icons, enhancing visual consistency and modern appeal. To achieve landmark styling, in addition to upgrading to tokens v2, users of grommet-icons should migrate to @hpe-design/icons-grommet.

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

<img width="321" height="497" alt="Colors" src="https://github.com/user-attachments/assets/27e9ef9e-272d-4692-93eb-7199e148e007" />


### Substituting yellow & orange
If you used decorative yellow or orange as a warning color you can use these color tokens instead:**

`color.border.warning`
`color.icon.warning`
`color.background.warning`
`color.foreground.warning`

<img width="331" height="289" alt="Colors2" src="https://github.com/user-attachments/assets/939e4c3d-ba52-4fd6-a72a-4da04a8bb1b7" />


### All other colors
For all other colors, please make sure to substitute the removed colors with another appropriate color from the decorative set that suits the use case.

<img width="306" height="497" alt="Frame 2131328794" src="https://github.com/user-attachments/assets/09849541-64a4-4985-9c03-eab7b2093623" />

