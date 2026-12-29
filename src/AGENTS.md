# Application source

- `app/` contains App Router pages, layouts and global styles.
- `components/` holds shared UI. Keep browser-only behavior in client components.
- `data/` supplies project records. The home page defines its work history separately.
- `lib/blog.ts` reads posts at build time. Keep filesystem access on the server.

Use the `@/` alias for imports from `src/`.
