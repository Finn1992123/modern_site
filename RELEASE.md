# Web release 1.0.8+12

The embedded app in `public/app/` is built from `modern_language` commit
`76fa1445e930f16348dea96dafdba1d7f6a4d4a3`.

This release adds the headteacher-only student progress Excel export.
It also includes the
desktop spacing fixes, multiple-class student views, payment children and
dictation updates. The home menu uses two columns with the teacher menu on its
own row, and the white-to-turquoise background extends across the full screen.
Teacher class and homework lists follow school level order from Pre Junior to
Proficiency, with numeric group ordering within each level (JA2 before JA10).

Build from the Flutter repository:

```sh
flutter build web --release --base-href /app/ --pwa-strategy none --build-number 12
```

Copy `build/web/` into this repository's `public/app/`, preserving `.htaccess`.
The service worker stays disabled, matching previous releases, so browser
caching does not hide new deployments.

After pulling `main` on the hosting server, run its normal install/build/deploy
process and restart the Node application if required by the hosting panel.
Check `/app/version.json`: it should report version `1.0.8`, build number `12`.

## Database changes

Pulling or deploying this site does not apply Supabase migrations.
The Flutter repository includes these migrations for existing installations:

- `supabase/migrations/202610120001_cascade_parent_deletion.sql`
- `supabase/migrations/202610200001_explicit_data_api_grants.sql`
- `supabase/migrations/202612040001_headteacher_student_progress_export.sql`

Apply them separately if they have not already been applied. See
`docs/parent_deletion_el.md` and `docs/data_api_grants.md` in that repository.
The one-time maintenance SQL scripts outside `migrations/` are manual utilities,
not deployment steps.
