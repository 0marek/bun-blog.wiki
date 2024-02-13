Templates are used to show up-to-date content on pages or components.

**⚠️ This is not a complete list. There may be templates missing or not have their name updated.**

**Template types:**
- [Variables](#variables)
- [Components](#components)
- [Pages](#pages)

# Variables
These templates contain text only.

## Global
These templates can be used everywhere.

- `{{ version }}` - Version of bun blog you're running
- `{{ siteName }}` - Site name *(set in the config)*
- `{{ siteDescription }}` - Site d
description *(set in the config)*
- `{{ siteKeywords }}` - Site keywords *(set in the config)*
- `{{ siteIcon }}` - Site icon *(set in the config)*
- `{{ siteImage }}` - Site image *(set in the config)*
- `{{ baseURL }}` - Base URL for the site *(set in the config)*
- `{{ defaultTheme }}` - The default theme *(set in the config)*
- `{{ templateRefreshInterval }}` - The template refresh interval *(set in the config)*
- `{{ postRefreshInterval }}` - The post refresh interval *(set in the config)*
- `{{ dateString }}` - The string to format dates *(set in the config)*
- `{{ rss.title }}` - RSS title *(set in the config)*
- `{{ rss.description }}` - RSS description *(set in the config)*
- `{{ rss.generator }}` - RSS generator *(set in the config)*
- `{{ rss.feed_url }}` - RSS feed URL *(set in the config)*
- `{{ rss.site_url }}` - RSS site URL *(set in the config)*
- `{{ rss.copyright }}` - RSS copyright *(set in the config)*
- `{{ rss.categories }}` - RSS categories
- `{{ rss.ttl }}` - RSS TTL *(set in the config)*
- `{{ server.host }}` - Address the server is listening on *(set in the config)*
- `{{ server.port }}` - Port the server is listening on *(set in the config)*

## Post
These templates are only usable on a post page.

- `{{ post.title }}` - Post title
- `{{ post.coverImage }}` - Post cover image
- `{{ post.coverImageHtml }}` - HTML for the post cover image
- `{{ post.author }}` - Post author
- `{{ post.draft }}` - Is it a draft? (true/false)
- `{{ post.pubDate }}` - Post publish date
- `{{ post.editedDate }}` - Post last edit date
- `{{ post.description }}` - Post description
- `{{ post.tags }}` - Post tags
- `{{ post.content }}` - Post content
- `{{ post.id }}` - Post ID (slug)
- `{{ post.date }}` - Most recent date (can be the publish date or the last edit Date)
- `{{ post.fileName }}` - The file name of the post

## Tag

## Author


# Components
These templates contain HTML components.

## Global
These templates can be used everywhere.
- `{{ components.navbar }}` - Navbar
- `{{ components.cards.post }}` - Post card
- `{{ components.cards.author }}` - Author card
- `{{ components.lists.posts }}` - Post cards list
- `{{ components.lists.authors }}` - Author cards list


# Pages
These templates contain full pages.

## Global
These templates can be used everywhere.

- `{{ pages.index }}` - The index page
- `{{ pages.error.403 }}` - The 403 error page
- `{{ pages.error.404 }}` - The 404 error page

## Post
These templates are only usable on a post page.

- `{{ pages.post }}` - The page of the post you're viewing

## Tag
These templates are only usable on a tag page.

- `{{ pages.tag }}` - The page of the tag you're viewing

## Author
These templates are only usable on an author page.

- `{{ pages.author }}` - The page of the author you're viewing