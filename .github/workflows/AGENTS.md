# GitHub Actions

- `build.yml` checks pull requests targeting `main`. Reproduce the build with
  the Bun version pinned there, `bun install --frozen-lockfile` and `bun run build`.
- `deploy.yml` runs on every push to `main` and allows manual runs on `main`.
  It pins `out/` through Pinata and sends the CID to the server for automatic
  IPNS publication and pinning. Preserve the branch guard and CID-only handoff.
- Keep Pinata verbose logging disabled with an empty string. The action treats
  the string `false` as enabled and can log the environment.
- Check that the gateway serves the new CID and expected page content. The
  cache warmer can finish with warnings. Keep the previous pin available for
  visitors with cached pages.
