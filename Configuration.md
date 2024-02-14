## Site settings
- `siteName` - string
  - The name of your site
  - **Default value:** "Bun Blog"
- `siteDescription` - string
  - The description of your site
  - **Default value:** "A customizable, extendendable and easy-to-use markdown blogging website written in Bun! 🔥"
- `siteKeywords` - array[string]
  - The keywords of your site (for seo)
  - **Default value:** ["blog", "bun", "javascript", "js"]
- `siteIcon` - string
  - The icon url of your site (favicon)
  - **Default value:** ""
- `siteImage` - string
  - The image url of your site (for social media embeds)
  - **Default value:** ""

## Misc
- `baseURL` - string
  - The base url of your site (set this to the hostname of your site)
  - **Default value:** "https://blog.example.com"
- `defaultTheme` - string
  - The default theme of your site
  - **Default value:** "midnight"

## Refresh settings
- `templateRefreshInterval` - number
  - The template refresh interval of your site (in seconds)
  - **Default value:** 5
- `postRefreshInterval` - number
  - The post refresh interval of your site (in seconds)
  - **Default value:** 300

## Format settings
- `dateFormat` - string
  - The format to use when formatting dates
  - **Default value:** "MM/dd/yyyy hh:mm tt"

## RSS settings
- `rss.title` - string
  - The RSS title of your site
  - **Default value:** "{{ siteName }}"
- `rss.description` - string
  - The RSS description of your site
  - **Default value:** "{{ siteDescription }}"
- `rss.generator` - string
  - The RSS generator of your site
  - **Default value:** "Bun Blog {{ version }}"
- `rss.feed_url` - string
  - The RSS feed url of your site
  - **Default value:** "{{ baseURL }}/rss.xml"
- `rss.site_url` - string
  - The RSS site url of your site
  - **Default value:** "{{ baseURL }}"
- `rss.copyright` - string
  - The RSS copyright of your site
  - **Default value:** "Copyright 2024 {{ siteName }}"
- `rss.ttl` - number
  - The TTL of your site
  - **Default value:** 60

## Server settings
- `server.host` - string
  - The server host of your site (ip or a hostname)
  - **Default value:** "0.0.0.0"
- `server.port` - number
  - The server port of your site
  - **Default value:** 3000