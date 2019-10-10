## UI

What is UI? @todo add description

  * Link: `--wc-theme--color--ui--link`, used for setting the color for links being used as UI (separate from `surface--link` which is a link informed by the context of the surface settings).
    1. **Properties** specifically supported such as text-decoration: [`--TextDecoration`], used in conjunction with context and state, ex: `--wc-theme--color--ui--link--TextDecoration`
    2. Variants describe **context** [`--on-dark`, `--on-saturated`], ex: `--wc-theme--color--ui--link--on-dark`
    3. Variants describe **state** [`--visited`, `--hover`, `--focus`], ex: `--wc-theme--color--ui--link--on-dark--visited`
  * Color: `--wc-theme--color--ui--base`, used for setting color on a ui-element. This could be a color for a button, a toggle, a progress bar or indicator, etc.
    1. Text appearing on this ui-element color [`--text`], ex: `--wc-theme--color--ui--base--text`
    2. Variants describe **state** [`--hover`, `--focus`], ex: `--wc-theme--color--ui--base--text--hover`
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
    * Note that the vanilla variable, `--wc-theme--LineHeight`, would be connected with general page content such as p tags, while the sizing variants, `--wc-theme--LineHeight--alpha`, would be most useful for headings.
  * Font weight: `--wc-theme--FontWeight`, same variants available as font-size
    * Note that the vanilla variable, `--wc-theme--FontWeight`, would be connected with general page content such as p tags, while the sizing variants, `--wc-theme--FontWeight--alpha`, would be most useful for headings.
  * Font family: `--wc-theme--FontFamily`
    * Variants for different usage: [`--heading`,`--code`], ex: `--wc-theme--FontFamily--heading`

## Depth or interaction
  * Animation: `--wc-theme--animation-timing`, used to set time and style of default animation
    * Variants for describing experience, such as [`--fast`, `--slow`], ex: `--wc-theme--animation-timing--fast`
  * Shadow: `--wc-theme--shadow`, used to set shadowing standards, often accepts the values supported by the box-shadow properties.
    * Variants for sizing, minimal variation supported [`--sm`, `--lg`], ex: `--wc-theme--shadow--sm`
    * Variant for inset shadowing, ex: `--wc-theme--shadow--inset`

## Layering, depth, or z-index
  * Properties for defining the depth of elements on the page, naming is generic, not specific to a certain component.  Accepts a number from 0-100+ (but we recommend staying under 100 if you can).
    * `interrupts`, ex: `--wc-theme--layer--interrupts`
    * `navigation`, ex: `--wc-theme--layer--navigation`
    * `overlay`, ex: `--wc-theme--layer--overlay`
    * `content`, ex: `--wc-theme--layer--content`
