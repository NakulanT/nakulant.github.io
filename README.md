# Blog

Personal blog built with [Astro](https://astro.build), published to GitHub Pages at https://nakulant.github.io.

## Write a post

1. Add a Markdown file to `src/content/blog/`, e.g. `my-post.md`:

   ```md
   ---
   title: 'My post'
   description: 'One sentence shown in the post list and search results.'
   pubDate: '2026-12-02'
   ---

   Post body in Markdown.
   ```

2. Preview locally: `npm run dev`, then open http://localhost:4321.
3. Push to `main`. The GitHub Action builds the site and publishes it in about a minute.

## Commands

| Command | Does |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Local preview at http://localhost:4321 |
| `npm run build` | Build the site into `dist/` |
| `npm run preview` | Serve the built site locally |
