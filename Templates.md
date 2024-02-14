Templates are used to show up-to-date content on pages or components.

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
- `{{ dateFormat }}` - The format to use when formatting dates *(set in the config)*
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

### Posts
- `{{ posts.(post).title }}` - Shows the title of the post that has the `(post)` id
- `{{ posts.(post).coverImage }}` - Shows the cover image url of the post that has the `(post)` id
- `{{ posts.(post).author }}` - Shows the author (see [Authors](#authors) for the variables and replace `authors.(author)` with `posts.(post).author`) of the post that has the `(post)` id
- `{{ posts.(post).draft }}` - Shows the draft status of the post that has the `(post)` id
- `{{ posts.(post).pubDate }}` - Shows the publish date of the post that has the `(post)` id
- `{{ posts.(post).editedDate }}` - Shows the last edit date of the post that has the `(post)` id
- `{{ posts.(post).description }}` - Shows the description of the post that has the `(post)` id
- `{{ posts.(post).tags }}` - Shows the tags of the post that has the `(post)` id
- `{{ posts.(post).id }}` - Shows the id of the post that has the `(post)` id
- `{{ posts.(post).formattedDate }}` - Shows the formatted date of the post that has the `(post)` id *(formatted using the format set in the config)*
- `{{ posts.(post).date }}` - Shows the most recent date of the post that has the `(post)` id (can be the publish date or the last edit date depending on which is more recebnt)
- `{{ posts.(post).fileName }}` - Shows the file name of the post that has the `(post)` id
- `{{ posts.(post).content }}` - Shows the content of the post that has the `(post)` id
- `{{ posts.(post).coverImageHtml }}` -Shows the cover image html of the post that has the `(post)` id
- `{{ posts.(post).tagsHtml }}` - Shows the tags html of the post that has the `(post)` id

### Authors
- `{{ authors.(author).displayName }}` - Shows the display name of the author that has the `(author)` id
- `{{ authors.(author).avatar }}` - Shows the avatar url of the author that has the `(author)` id
- `{{ authors.(author).avatarHtml }}` - Shows the avatar html of the author that has the `(author)` id
- `{{ authors.(author).fileName }}` - Shows the file name of the author that has the `(author)` id (if it's in the `authors` folder)
- `{{ authors.(author).content }}` - Shows the content (description) of the author that has the `(author)` id
- `{{ authors.(author).id }}` - Shows the id of the author that has the `(author)` id
- `{{ authors.(author).posts }}` - Shows the posts (in cards) of the author that has the `(author)` id
- `{{ authors.(author).postsHtml }}` - Shows the posts (in cards) html of the author that has the `(author)` id
- `{{ authors.(author).postsCount }}` - Shows the post count of the author that has the `(author)` id

### Tags
- `{{ tags.(tag).displayName }}` - Shows the display name of the tag that has the `(tag)` id
- `{{ tags.(tag).image }}` - Shows the image url of the tag that has the `(tag)` id
- `{{ tags.(tag).imageHtml }}` - Shows the image html of the tag that has the `(tag)` id
- `{{ tags.(tag).fileName }}` - Shows the file name of the tag that has the `(tag)` id (if it's in the `tags` folder)
- `{{ tags.(tag).content }}` - Shows the content (description) of the tag that has the `(tag)` id
- `{{ tags.(tag).id }}` - Shows the id of the tag that has the `(tag)` id
- `{{ tags.(tag).posts }}` - Shows the posts (in cards) of the tag that has the `(tag)` id
- `{{ tags.(tag).postsHtml }}` - Shows the posts (in cards) html of the tag that has the `(tag)` id
- `{{ tags.(tag).postsCount }}` - Shows the post count of the tag that has the `(tag)` id

## Post
These templates are only usable on a post page.

See [Posts](#posts) for the variables and replace `posts.(post)` with `post`.

## Author
These templates are only usable on an author page.

See [Authors](#authors) for the variables and replace `authors.(author)` with `author`.

## Tag
These templates are only usable on a tag page.

See [Tags](#tags) for the variables and replace `tag.(tag)` with `tag`.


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
- `{{ pages.post }}` - The post page *(post templates only get parsed if the page you're viewing is a post page)*
- `{{ pages.tag }}` - The tag page *(tag templates only get parsed if the page you're viewing is a tag page)*
- `{{ pages.author }}` - The author page *(author templates only get parsed if the page you're viewing is an author page)*
- `{{ pages.error.403 }}` - The 403 error page
- `{{ pages.error.404 }}` - The 404 error page