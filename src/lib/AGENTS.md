# Blog helpers

`blog.ts` reads only `.mdx` files from `posts/`. It parses frontmatter and
normalizes filenames into slugs. Keep slugs unique after normalization.

When adding metadata, update the `Metadata` type, parser and consumers together.
Check `getPosts()` for list and static route generation and `getPostBySlug()`
for individual pages and their metadata.
