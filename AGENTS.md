# Portfolio

This is a static Next.js 15 site. Before editing a file, read the nested
`AGENTS.md` files along its path. The most specific instructions apply.

## Develop and verify

- Install with `bun install --frozen-lockfile`. Use `bun run dev` for Turbopack.
- Run `bun run lint` separately. The production build skips lint and type checks.
- Run `bun run build` and preview `out/` with `npx serve@latest out`.
  Check the changed page by opening its URL directly and refreshing it.

Keep the site usable without a Next.js server. Preserve static export,
trailing slashes and unoptimized images in `next.config.ts` for IPFS.
Use `package.json` for scripts and dependencies and `tsconfig.json` for aliases.

## Find the right source

- Follow `docs/redesign-spec.md` for the dark, single-column layout. Colour
  tokens live in `src/app/globals.css` and map to utilities in `tailwind.config.ts`.
- Start in `src/` for pages, components, data and helpers. Blog content lives
  in `posts/`. The build reads it from disk.
- Check `.github/workflows/` for CI and deployment and `scripts/ipfs/` for
  server setup and manual publishing helpers.

## Public assets

Next.js copies the contents of `public/` to the root of `out/`. Keep project
instructions outside that directory. Check exported assets at their root URLs.

- `resume.pdf` is the downloadable résumé and `axat-bhardwaj.jpg` is the home portrait.
- `favicon.ico` and `apple-touch-icon.png` are referenced by the root layout.
- `_redirects` includes a homepage fallback. Check the exported file and
  response content when testing a URL. A missing file can return HTTP 200.

## Publishing

Every push to `main` deploys the live site. Follow `.github/workflows/deploy.yml`
for publishing. It pins the export to IPFS and automatically updates the existing
IPNS name. ENS points to that stable name. Routine deployments require no ENS
transaction. The manual ENS step in `README.md` is obsolete.
