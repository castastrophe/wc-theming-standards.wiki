## UI

What is UI? @todo add description

  * Link: `--theme--color--ui--link`, used for setting the color for links being used as UI (separate from `surface--link` which is a link informed by the context of the surface settings).
    1. **Properties** specifically supported such as text-decoration: [`--TextDecoration`], used in conjunction with context and state, ex: `--theme--color--ui--link--TextDecoration`
    2. Variants describe **context** [`--on-dark`, `--on-saturated`], ex: `--theme--color--ui--link--on-dark`
    3. Variants describe **state** [`--visited`, `--hover`, `--focus`], ex: `--theme--color--ui--link--on-dark--visited`
  * Color: `--theme--color--ui--base`, used for setting color on a ui-element. This could be a color for a button, a toggle, a progress bar or indicator, etc.
    1. Text appearing on this ui-element color [`--text`], ex: `--theme--color--ui--base--text`
    2. Variants describe **state** [`--hover`, `--focus`], ex: `--theme--color--ui--base--text--hover`
  * Color variants possible:
    * Base
    * Complement
    * Accent
    * Disabled
  * Border: `--theme--ui--BorderWidth`, used for setting the default width for borders on ui-elements.
    * Properties supported include: [`width`, `style`, `radius`, `color`], ex: `--theme--ui--BorderStyle`, `--theme--ui--BorderRadius`, `--theme--ui--BorderColor`
    * Color subsets include: [`--lightest`, `--darkest`], ex: `--theme--ui--BorderColor--lightest`

## Surface
  * Color: `--theme--color--surface--lightest`, used for setting background colors on larger surfaces.
    1. Text appearing on this ui-element color [`--text`, `--link`], ex: `--theme--color--surface--lightest--text`.
      * Variants describe state for links [`--visited`, `--hover`, `--focus`], ex: `--theme--color--surface--lightest--link--hover`.
  * Color variants possible:
    * Lightest
    * Lighter
    * Base
    * Darker
    * Darkest
    * Complement
    * Accent
  * Border: `--theme--surface--BorderWidth`, used for setting the default width for borders on ui-elements.
    * Properties supported include: [`width`, `style`, `radius`], ex: `--theme--surface--BorderStyle`, `--theme--surface--BorderRadius`
    * Color subsets include: [`--lightest`, `--darkest`], ex: `--theme--surface--BorderColor--lightest`

## Spacing
  * Container: `--theme--spacing--container`, used for setting spacing inside a container element.
  * Padding: `--theme--spacing--padding`, used for setting padding around a container element.
  * Content: `--theme--spacing--content`, used for setting spacing between content elements.

## Typography
  * Font size: `--theme--FontSize`, used to set the default font-size property
    * Variants for sizing purposes mapped to contextual names for reusability: [`--hero`, `--subhero`, `--title`, `--headline`, `--subheadline`, `--section`, `--subsection`, `--body`, `--detail`]
    * T-shirt sizing variants allowed on each context as well (modifiers): [`--xs`, `--sm`, `--md`, `--lg`, `--xl`]; recommend keeping this subset small (don't dive into xxs or xxl).  If a particular context is altering sizing dramatically across the board, consider a contextual theme that updates the values of the base theme to meet this need.
  * Line height: `--theme--LineHeight`, same variants available as font-size
    * Note that the vanilla variable, `--theme--LineHeight`, would be connected with general page content such as p tags, while the sizing variants, `--theme--LineHeight--hero`, would be most useful for headings.
  * Font weight: `--theme--FontWeight`, same variants available as font-size
    * Note that the vanilla variable, `--theme--FontWeight`, would be connected with general page content such as p tags, while the sizing variants, `--theme--FontWeight--title`, would be most useful for headings.
  * Font family: `--theme--FontFamily`
    * Variants for different usage: [`--heading`,`--code`], ex: `--theme--FontFamily--heading`

## Depth or interaction
  * Animation: `--theme--animation-timing`, used to set time and style of default animation
    * Variants for describing experience, such as [`--fast`, `--slow`], ex: `--theme--animation-timing--fast`
  * Shadow: `--theme--shadow`, used to set shadowing standards, often accepts the values supported by the box-shadow properties.
    * Variants for sizing, minimal variation supported [`--sm`, `--lg`], ex: `--theme--shadow--sm`
    * Variant for inset shadowing, ex: `--theme--shadow--inset`

## Layering, depth, or z-index
  * Properties for defining the depth of elements on the page, naming is generic, not specific to a certain component.  Accepts a number from 0-100+ (but we recommend staying under 100 if you can).
    * `interrupts`, ex: `--theme--layer--interrupts`
    * `navigation`, ex: `--theme--layer--navigation`
    * `overlay`, ex: `--theme--layer--overlay`
    * `content`, ex: `--theme--layer--content`
