# Shared components

Keep components server-rendered by default. The two client components are
`nav-link.tsx` for active routes via `usePathname` and `mermaid.tsx` for diagrams.

- Edit `navbar.tsx` for the site name and links and `footer.tsx` for contact links.
- Use `section.tsx` for labelled home sections with an optional trailing link.
- Edit `work-list.tsx` for work rows and `project-list.tsx` for compact featured
  projects. The full project list has its own page.
- Keep post rows and the shared `formatDate` helper in `post-list.tsx`.
