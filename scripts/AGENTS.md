# IPFS helpers

`ipfs/setup.sh` provisions a server and `ipfs/publish.ts` manually publishes
a CID using the existing IPNS key. See `ipfs/README.md` for setup background.

Use `.github/workflows/deploy.yml` at the repository root for routine
publishing. Preserve the existing IPNS key because ENS points to its name.
Running either helper can change live infrastructure.
