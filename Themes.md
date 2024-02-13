You can make themes by adding css files to `public/assets/css`, using the `:root[theme="your-theme"]` (or `html[theme="your-theme"]`) selectors (where `your-theme` is the name of your theme), and importing it inside `public/assets/css/styles.css`.

To change your theme, use the `defaultTheme` option in `config.json`. There will be a client-specific theme selector implemented soon.