# Memos documentation

Read the [Memos documentation](https://usememos.com/docs) or help improve it here.

## Contributing

Edit the MDX files in [content/docs](content/docs). You can open a pull request directly from GitHub. No local build is required.

- Keep the title and description in the frontmatter. Use the existing pages as examples.
- When adding or moving a page, update the nearest `meta.json` and any links to the page. Link to published paths such as `/docs/deploy/docker`.
- Store images under `public/content/docs/` and reference them from `/content/docs/`.
- Use Markdown and existing components such as `Cards` and `Card`. Avoid imports and executable JavaScript.
- Mention the Memos version you tested when documenting version-specific behavior.

The website publishes a reviewed snapshot of these files. The `api` entry in the root navigation is supplied by the website. For corrections to the generated [API reference](https://usememos.com/docs/api), see [Memos API definitions](https://github.com/usememos/memos/tree/main/proto).

This repository previously hosted the full website as `usememos/dotcom`. Existing documentation issues and pull requests remain here. To update an old checkout, run `git remote set-url origin https://github.com/usememos/docs.git`.
