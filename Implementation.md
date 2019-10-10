So how do we actually use these theme variables inside our web components?  What are the best practices around putting this spec into practice?

## Defining the theme
Recommend attaching theme variables to `:root` loaded via a single css file.  For example:

```css
:root {
  --theme--var1: foo;
  --theme--var1: foo;
}
```