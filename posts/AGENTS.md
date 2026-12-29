# Blog posts

Add a `.mdx` file with a unique, URL-friendly filename. The filename determines
the slug. Renaming a file can break existing links. Check the exported post
under `out/blog/` and the date order on the blog index.

Follow the existing frontmatter format. Keep each field on one line because
`src/lib/blog.ts` splits lines on `:` followed by a space. The site uses
`title`, `date` and `description`. Existing posts also include author and tags.

```yaml
---
title: "Post title"
date: "YYYY-MM-DD"
author: "Author name"
description: "Short summary for search and sharing"
tags: ["Topic"]
---
```

The existing examples cover Ethereum consensus (`From-Beacon-to-Beam.mdx`),
account abstraction (`erc-4337-account-abstraction.mdx`), rollups
(`layer-2-solutions.mdx`) and gas costs (`evm-gas-optimizations.mdx`).
