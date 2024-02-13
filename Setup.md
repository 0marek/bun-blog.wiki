**If you only have access to a static environment, you can check out [Static Building](static-building).**

You need [Bun](https://bun.sh) for this project. If you don't have it, you can install it using the script on their website.

1. Install packages:
    ```bash
    bun install
    ```

2. Make a `config.json`. You can start by copying or renaming/copying `config.json.example` to `config.json`.

3. Run bun-blog listening on the address and port configured in the config:
    ```bash
    bun start
    ```

4. Write your posts inside the `posts` directory using [Markdown](https://www.markdownguide.org/basic-syntax/) and [Frontmatter](https://jekyllrb.com/docs/front-matter/) following the examples in that folder. You can also use subdirectories to organize your posts.
    - **TIP:** Use `draft: true` to prevent a post being parsed.

5. Enjoy your blog! 🔥