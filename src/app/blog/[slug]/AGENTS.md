# Individual posts

- Keep `generateStaticParams` in `page.tsx` in sync with `getPosts()` so every
  post has an exported route. Both the page and `generateMetadata` use
  `getPostBySlug` and call `notFound()` for unknown slugs.
- Edit `mdx.tsx` for MDX components, Shiki code highlighting and the handoff
  to the Mermaid renderer. Check a representative post in the static export.
