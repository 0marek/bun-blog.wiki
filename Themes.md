To change your theme, use the `defaultTheme` option in `config.json`. There will be a client-specific theme selector implemented soon.

# Table of contents
- [Default Themes](#default-themes)
- [Community Themes](#community-themes)
- [Make a theme](#make-a-theme)

# Default Themes
These are the themes that come with bun-blog.

## 🌃 Midnight
- ID: `midnight`

Screenshots coming soon.

# Community Themes
These are the themes made by the community.

**If you made a theme and want to add it here, send it to my email (`me@marekk.net`) or make a pull request.**

## Make a theme
You can make themes by adding css files to `public/assets/css`, using the `:root[theme="your-theme"]` (or `html[theme="your-theme"]`) selectors (where `your-theme` is the name of your theme), and importing it inside `public/assets/css/styles.css`.