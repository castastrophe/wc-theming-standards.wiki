## UI

What is UI? @todo add description

  * Link: `--wc-theme--color--ui-link`, used for setting the color for links inside UI.
    1. Variants describe context [`--on-dark`, `--on-saturated`], ex: `--wc-theme--color--ui-link--on-dark`
    2. Variants describe state [`--visited`, `--hover`, `--focus`], ex: `--wc-theme--color--ui-link--on-dark--visited`
  * Color: `--wc-theme--color--ui-base`, used for setting color on a ui-element. This could be a color for a button, a toggle, a progress bar or indicator, etc.
    1. Text appearing on this ui-element color [`--text`], ex: `--wc-theme--color--ui-base--text`
    2. Variants describe state [`--hover`, `--focus`], ex: `--wc-theme--color--ui-base--text--hover`
  * Color variants possible:
    * Base
    * Complement
    * Accent
    * Disabled
  * Border: `--wc-theme--ui--BorderWidth`, used for setting the default width for borders on ui-elements.
    * Properties supported include: [`width`, `style`, `radius`, `color`], ex: `--wc-theme--ui--BorderStyle`, `--wc-theme--ui--BorderRadius`, `--wc-theme--ui--BorderColor`
    * Color subsets include: [`--lightest`, `--darkest`], ex: `--wc-theme--ui--BorderColor--lightest`

## Surface
  * Color: `--wc-theme--color--surface--lightest`, used for setting background colors on larger surfaces.
    1. Text appearing on this ui-element color [`--text`, `--link`], ex: `--wc-theme--color--surface--lightest--text`.
      * Variants describe state for links [`--visited`, `--hover`, `--focus`], ex: `--wc-theme--color--surface--lightest--link--hover`.
  * Color variants possible:
    * Lightest
    * Lighter
    * Base
    * Darker
    * Darkest
    * Complement
    * Accent
  * Border: `--wc-theme--surface--BorderWidth`, used for setting the default width for borders on ui-elements.
    * Properties supported include: [`width`, `style`, `radius`], ex: `--wc-theme--surface--BorderStyle`, `--wc-theme--surface--BorderRadius`
    * Color subsets include: [`--lightest`, `--darkest`], ex: `--wc-theme--surface--BorderColor--lightest`

## Spacing
  * Container: `--wc-theme--spacing--container`, used for setting spacing inside a container element.
  * Padding: `--wc-theme--spacing--padding`, used for setting padding around a container element.
  * Content: `--wc-theme--spacing--content`, used for setting spacing between content elements.

## Typography
  * Font size: `--wc-theme--FontSize`, used to set the default font-size property
    * Variants for sizing purposes, specifically mapped to abstract names rather than tag elements for better reusability: [`--alpha`,`--beta`,`--gamma`,`--delta`,`--epsilon`,`--zeta`], ex: `--wc-theme--FontSize--alpha`
  * Line height: `--wc-theme--LineHeight`, same variants available as font-size
  * Font weight: `--wc-theme--FontWeight`, same variants available as font-size
  * Font family: `--wc-theme--FontFamily`

@TODO
```
  --pfe-theme--font-family: "RedHatText", "Overpass", Overpass, Helvetica, Arial, sans-serif;
  --pfe-theme--font-family--heading: "RedHatDisplay", "Overpass", Overpass, Helvetica, Arial, sans-serif;
  --pfe-theme--font-family--code: "Overpass Mono", Consolas, Monaco, Andale Mono, monospace;
  --pfe-theme--link--text-decoration: underline;
  --pfe-theme--link--text-decoration--hover: underline;
  --pfe-theme--color--text: #151515;
  --pfe-theme--color--text--on-dark: #fff;
  --pfe-theme--color--text--on-saturated: #eee;
  --pfe-theme--animation-timing: 0.2s ease-in 0s;
  --pfe-theme--box-shadow--sm: 0 0.0625rem 0.125rem 0 rgba(37, 37, 39, 0.1);
  --pfe-theme--box-shadow--md: 0 0.125rem 0.0625rem 0.0625rem rgba(37, 37, 39, 0.1), 0 0.25rem 0.6875rem 0.375rem rgba(37, 37, 39, 0.1);
  --pfe-theme--box-shadow--lg: 0 0.1875rem 0.4375rem 0.1875rem rgba(37, 37, 39, 0.1), 0 0.6875rem 1.5rem 1rem rgba(37, 37, 39, 0.1);
  --pfe-theme--box-shadow--inset: inset 0 0 0.625rem 0 rgba(37, 37, 39, 0.1);
  --pfe-theme--zindex--modal: 1001;
  --pfe-theme--zindex--navigation: 98;
  --pfe-theme--zindex--overlay: 97;
  --pfe-theme--zindex--content: 0;
```