<i id="wiki-icon">⚙️</i>
<p id="wiki-perex">How to modify the template.</p>

Booty is built with SASS, which makes it very easy to customize. You can change colors, fonts, and dimensions by overriding the default variables.

## SASS Variables

The primary variables are located in `scss/_variables.scss`. You can override them in your own SASS file before importing Booty.

| Variable | Default Value | Description |
| --- | --- | --- |
| `$primary` | `#b00071` | Primary theme color. |
| `$secondary` | `#912a7e` | Secondary theme color. |
| `$color-text-light` | `whitesmoke` | Color for light text on dark backgrounds. |
| `$link-color` | `steelblue` | Default link color. |
| `$height-header` | `50px` | Height of the navigation bar. |
| `$height-footer` | `60px` | Height of the footer. |

## How to Customize

To customize Booty, create a new SASS file and override the variables before importing Booty's SCSS:

```scss
// 1. Override variables
$primary: #007bff;
$secondary: #6c757d;

// 2. Import Booty
@import "path/to/booty/scss/booty";
```

## Compiling SASS

You can use the built-in npm script to compile your SCSS files:

```bash
npm run sass
```

Or watch for changes:

```bash
npm run watch
```
