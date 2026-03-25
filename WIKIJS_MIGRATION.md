# Wiki.js Migration Report

## Overview

This repository was converted from a Docsify-style bilingual static docs site into a **content-only** repository for a future Git-based Wiki.js import.

The public documentation now lives under:

- `content/en/`
- `content/tr/`
- `assets/`

The `private/` directory was intentionally kept outside the public Wiki.js content structure.

## Old To New Path Mapping

### Core page mapping

- `docs/README.md` -> `content/en/home.md`
- `docs-tr/README.md` -> `content/tr/home.md`

### Directory mapping rules

The following public content directories were moved path-for-path into the new locale roots:

- `docs/about/**` -> `content/en/about/**`
- `docs/caseworker/**` -> `content/en/caseworker/**`
- `docs/checklists/**` -> `content/en/checklists/**`
- `docs/log-platform/**` -> `content/en/log-platform/**`
- `docs/mentee/**` -> `content/en/mentee/**`
- `docs/people/**` -> `content/en/people/**`
- `docs/programs/**` -> `content/en/programs/**`
- `docs/resources/**` -> `content/en/resources/**`
- `docs/surveys/**` -> `content/en/surveys/**`

- `docs-tr/about/**` -> `content/tr/about/**`
- `docs-tr/caseworker/**` -> `content/tr/caseworker/**`
- `docs-tr/checklists/**` -> `content/tr/checklists/**`
- `docs-tr/log-platform/**` -> `content/tr/log-platform/**`
- `docs-tr/mentee/**` -> `content/tr/mentee/**`
- `docs-tr/people/**` -> `content/tr/people/**`
- `docs-tr/programs/**` -> `content/tr/programs/**`
- `docs-tr/resources/**` -> `content/tr/resources/**`
- `docs-tr/surveys/**` -> `content/tr/surveys/**`

### Shared asset consolidation

- `docs/brand/assets/ypca-logo.png` -> `assets/brand/ypca-logo.png`
- `docs-tr/brand/assets/ypca-logo.png` -> `assets/brand/ypca-logo.png`
- `ypca-logo.png` -> `assets/brand/ypca-logo.png`
- `docs/resources/templates/jake-latex-resume.tex` -> `assets/templates/jake-latex-resume.tex`
- `docs-tr/resources/templates/jake-latex-resume.tex` -> `assets/templates/jake-latex-resume.tex`

### Removed instead of migrated

These files were removed instead of moved because they were obsolete site shell files, duplicate placeholders, or empty content stubs:

- `docs/_sidebar.md`
- `docs-tr/_sidebar.md`
- `docs/index.html`
- `docs-tr/index.html`
- `index.html`
- `manifest.json`
- `docs/package.json`
- `docs/package-lock.json`
- `docs-tr/package.json`
- `docs/.nojekyll`
- `.github/workflows/static.yml`
- `private/index.html`
- `docs/brand/logo.md`
- `docs-tr/brand/logo.md`
- `docs/resources/templates.md`
- `docs-tr/resources/templates.md`
- `docs/data/logs.md`
- `docs/data/matchmaking.md`
- `docs-tr/data/logs.md`
- `docs-tr/data/matchmaking.md`

## Removed Files And Directories

The old public site source directories were removed after content migration:

- `docs/`
- `docs-tr/`

The following repo-level leftovers were also removed:

- root Docsify/redirect shell files
- old Docsify package manifests
- old GitHub Pages deployment workflow
- duplicate public logo files

## Broken Links Found And Fixed

- `docs/mentee/index.md` linked to missing `../programs/events.md`; updated to `content/en/programs/index.md`
- `docs/mentee/index.md` linked to invalid `../about/surveys/overview.md`; updated to `content/en/surveys/overview.md`
- `docs-tr/README.md` linked to missing `caseworker/onboarding-checklist.md`; updated to `content/tr/caseworker/index.md`
- `docs/surveys/overview.md` used `/surveys/findings-2025.md`; updated to relative `findings-2025.md`
- `docs-tr/surveys/overview.md` used `/surveys/findings-2025.md`; updated to relative `findings-2025.md`
- locale home pages were rewired from duplicated logo paths to shared `assets/brand/ypca-logo.png`
- template index pages were rewired to the shared `assets/templates/jake-latex-resume.tex`
- template index pages now use working relative links for related template and operational pages
- template index pages now point to `log-platform/usage-and-governance.md` instead of removed empty `data/logs.md` placeholders

Validation result: all Markdown links under `content/en/` and `content/tr/` resolve after migration.

## Pages That Only Exist In One Language

No English-only pages remain.

Turkish-only pages:

- `content/tr/programs/career-academy.md`
- `content/tr/programs/events.md`

These pages were preserved and not deleted.

## Remaining Manual Follow-Up

The following Turkish-locale pages appear to still contain English source text or near-identical English content and should be reviewed later if full Turkish localization is desired:

- `content/tr/people/mentees.md`
- `content/tr/people/professionals.md`
- `content/tr/resources/index.md`
- `content/tr/resources/links.md`
- `content/tr/resources/templates/index.md`
- `content/tr/resources/templates/cover-letter.md`
- `content/tr/resources/templates/deadline-tracker.md`
- `content/tr/resources/templates/job-tracker.md`
- `content/tr/resources/templates/linkedin-checklist.md`
- `content/tr/resources/templates/semester-planner.md`
- `content/tr/resources/templates/simple-resume.md`
- `content/tr/resources/templates/weekly-study-plan.md`
- `content/tr/surveys/overview.md`
- `content/tr/surveys/findings-2025.md`

Additional follow-up items:

- decide whether the Turkish-only program pages should eventually gain English counterparts
- decide whether `private/` should later get its own separate private Wiki.js import path
