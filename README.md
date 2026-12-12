# Double Top Marketing Workspace

A static Dreamy Editorial marketing workspace for Jamie IP and Double Top Culinary.

## Included modules

Dashboard · Content Planning · Planning Library · Marketing Calendar · Publishing Scheduler · Daily Tasks · Daily Work Log · Asset Library · KPI Tracking · Account Analytics · Monthly Reports · Settings

## Deployment

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. It publishes the repository root to GitHub Pages after a push to `main`.

1. In this repository, open **Settings → Pages** and choose **GitHub Actions** as the source.
2. Open **Actions** and confirm the Pages deployment succeeds.
3. The expected URL is `https://michelleloh200-droid.github.io/double-top-marketing-workspace/`.
4. Configure this exact URL in the backend Authentication Site URL and Redirect URLs before testing sign-up, email confirmation, sign-in and password reset.

## Backend and data

The frontend currently points to the existing Lovable-managed Supabase-compatible backend. It has **not** yet been migrated to a separate Supabase Free project. Public browser settings are stored in `config.js`; no service-role key or database password is present in this repository.

Previously verified in the database: 27 Jamie IP archive rows, 4 calendar events and 3 daily tasks. DTT Culinary content and analytics start empty. Keep RLS enabled and test with a second, pending user before inviting the team.

## Current limitations

- Asset Library stores external links only; file upload is not enabled.
- Publishing and analytics are manual. No Instagram API, auto-sync or auto-publishing is connected.
- Reach is aggregated per post and labelled **Total Post Reach**, not unique reach.
- Monthly reports can be printed or saved as PDF from the browser.
- End-to-end authentication redirects, role management and CRUD actions still need to be tested from the final Pages URL before treating this as production-ready.
- GitHub Pages hosting for this public repository is free within GitHub's published usage limits. The Lovable-managed backend may have separate usage/billing rules; do not assume its runtime is free without checking its plan.
