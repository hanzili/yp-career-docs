# yp-career-docs

Content-only bilingual documentation repository prepared for future Git-based Wiki.js import.

## Repository Layout

- `content/en/`: English public documentation
- `content/tr/`: Turkish public documentation
- `assets/`: shared public assets used by both locales
- `private/`: private/internal material intentionally kept outside the public Wiki.js content tree

## Migration Notes

- Old Docsify/static-site files have been removed from the public content path.
- Shared assets were deduplicated into `assets/`.
- Locale-specific page paths are aligned under `content/en` and `content/tr`.

See `WIKIJS_MIGRATION.md` for the migration report and `WIKIJS_PAGE_PATHS.md` for the recommended Wiki.js path strategy.
