# Recommended Wiki.js Page Path Mapping

## Goal

Keep **the same relative page paths** for English and Turkish, with locale separation handled by the top-level language segment.

## Recommended Mapping

- `content/en/home.md` -> English home page
- `content/tr/home.md` -> Turkish home page
- `content/en/about/mission.md` -> English `/about/mission`
- `content/tr/about/mission.md` -> Turkish `/about/mission`
- `content/en/caseworker/index.md` -> English `/caseworker`
- `content/tr/caseworker/index.md` -> Turkish `/caseworker`
- `content/en/resources/templates/simple-resume.md` -> English `/resources/templates/simple-resume`
- `content/tr/resources/templates/simple-resume.md` -> Turkish `/resources/templates/simple-resume`

## Practical Import Rule

For every public page:

1. Keep the path **relative to the locale root** unchanged.
2. Import English from `content/en/...`.
3. Import Turkish from `content/tr/...`.
4. Treat `home.md` as the locale home page.
5. Keep shared binaries in `assets/` rather than duplicating them under each locale.

## Handling Mismatches

- If a path exists in both locales, keep the same relative path in both.
- If a path exists in only one locale, import only that locale version and track the missing counterpart separately.
- Do not create artificial placeholder translations during import unless content owners explicitly want them.

## Suggested Locale Pairing Examples

- `content/en/programs/index.md` paired with `content/tr/programs/index.md`
- `content/en/mentee/getting-started.md` paired with `content/tr/mentee/getting-started.md`
- `content/tr/programs/events.md` currently has no English pair and should stay Turkish-only until an English page exists
