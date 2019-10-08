## Color

### UI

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
### Surface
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


@TODO
```
  --pfe-theme--ui--border-width: 1px;
  --pfe-theme--ui--border-style: solid;
  --pfe-theme--ui--border-radius: 3px;
  --pfe-theme--surface--border-width: 1px;
  --pfe-theme--surface--border-style: solid;
  --pfe-theme--surface--border-radius: 3px;
  --pfe-theme--surface--border: #d2d2d2;
  --pfe-theme--surface--border-lightest: #ededed;
  --pfe-theme--surface--border-darkest: #333333;
  --pfe-theme--logo--favicon: url(https://static.redhat.com/libs/redhat/brand-assets/2/corp/favicon.png);
  --pfe-theme--logo--svg: url(https://static.redhat.com/libs/redhat/brand-assets/2/corp/logo.svg);
  --pfe-theme--logo--svg--on-dark: url(https://static.redhat.com/libs/redhat/brand-assets/2/corp/logo--on-dark.svg);
  --pfe-theme--logo--png: url(https://static.redhat.com/libs/redhat/brand-assets/2/corp/logo.png);
  --pfe-theme--logo--png--on-dark: url(https://static.redhat.com/libs/redhat/brand-assets/2/corp/logo--on-dark.png);
  --pfe-theme--container-spacer: 16px;
  --pfe-theme--container-padding: 16px;
  --pfe-theme--content-spacer: 30px;
  --pfe-theme--animation-timing: 0.2s ease-in 0s;
  --pfe-theme--box-shadow--sm: 0 0.0625rem 0.125rem 0 rgba(37, 37, 39, 0.1);
  --pfe-theme--box-shadow--md: 0 0.125rem 0.0625rem 0.0625rem rgba(37, 37, 39, 0.1), 0 0.25rem 0.6875rem 0.375rem rgba(37, 37, 39, 0.1);
  --pfe-theme--box-shadow--lg: 0 0.1875rem 0.4375rem 0.1875rem rgba(37, 37, 39, 0.1), 0 0.6875rem 1.5rem 1rem rgba(37, 37, 39, 0.1);
  --pfe-theme--box-shadow--inset: inset 0 0 0.625rem 0 rgba(37, 37, 39, 0.1);
  --pfe-theme--zindex--modal: 1001;
  --pfe-theme--zindex--navigation: 98;
  --pfe-theme--zindex--overlay: 97;
  --pfe-theme--zindex--content: 0;
  --pfe-theme--font-size--xxl: 48px;
  --pfe-theme--font-size--xl: 40px;
  --pfe-theme--font-size--alpha: 36px;
  --pfe-theme--font-size--beta: 28px;
  --pfe-theme--font-size--gamma: 24px;
  --pfe-theme--font-size--delta: 20px;
  --pfe-theme--font-size--epsilon: 18px;
  --pfe-theme--font-size--zeta: 16px;
  --pfe-theme--font-size: 18px;
  --pfe-theme--line-height--xxl: 1.2;
  --pfe-theme--line-height--xl: 1.2;
  --pfe-theme--line-height--alpha: 1.3;
  --pfe-theme--line-height--beta: 1.3;
  --pfe-theme--line-height--gamma: 1.3;
  --pfe-theme--line-height--delta: 1.5;
  --pfe-theme--line-height--epsilon: 1.5;
  --pfe-theme--line-height--zeta: 1.5;
  --pfe-theme--line-height: 1.5;
  --pfe-theme--font-weight--xxl: 300;
  --pfe-theme--font-weight--xl: 300;
  --pfe-theme--font-weight--alpha: 400;
  --pfe-theme--font-weight--beta: 400;
  --pfe-theme--font-weight--gamma: 400;
  --pfe-theme--font-weight--delta: 400;
  --pfe-theme--font-weight--epsilon: 400;
  --pfe-theme--font-weight--zeta: 400;
  --pfe-theme--font-weight: 400;
  --pfe-theme--font-family: "RedHatText", "Overpass", Overpass, Helvetica, Arial, sans-serif;
  --pfe-theme--font-family--heading: "RedHatDisplay", "Overpass", Overpass, Helvetica, Arial, sans-serif;
  --pfe-theme--font-family--code: "Overpass Mono", Consolas, Monaco, Andale Mono, monospace;
  --pfe-theme--link--text-decoration: underline;
  --pfe-theme--link--text-decoration--hover: underline;
  --pfe-theme--color--text: #151515;
  --pfe-theme--color--text--on-dark: #fff;
  --pfe-theme--color--text--on-saturated: #eee;
```