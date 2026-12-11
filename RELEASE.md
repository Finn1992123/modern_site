# Web release 1.0.8+14

The embedded app in `public/app/` is built from `modern_language` commit
`017361850f459c278391213b22862af189dd6d7a`.

The headteacher Excel export includes averages by grading field, whole-number percentages, and rounded feedback boxes. The worksheet uses a larger logo, pastel colors, and black table borders.
It also includes the
desktop spacing fixes, multiple-class student views, payment children and
dictation updates. The home menu uses two columns with the teacher menu on its
own row, and the white-to-turquoise background extends across the full screen.
Teacher class and homework lists follow school level order from Pre Junior to
Proficiency, with numeric group ordering within each level (JA2 before JA10).

Build from the Flutter repository:

```sh
flutter build web --release --base-href /app/ --pwa-strategy none --build-number 14
```

Copy `build/web/` into this repository's `public/app/`, preserving `.htaccess`.
The service worker stays disabled, matching previous releases, so browser
caching does not hide new deployments.

After pulling `main` on the hosting server, run its normal install/build/deploy
process and restart the Node application if required by the hosting panel.
Check `/app/version.json`: it should report version `1.0.8`, build number `14`.

## Database changes

Pulling or deploying this site does not apply Supabase migrations.
The Flutter repository includes these migrations for existing installations:

- `supabase/migrations/202610120001_cascade_parent_deletion.sql`
- `supabase/migrations/202610200001_explicit_data_api_grants.sql`
- `supabase/migrations/202612040001_headteacher_student_progress_export.sql`
- `supabase/migrations/202612110001_student_progress_field_averages.sql`

Apply them separately if they have not already been applied. See
`docs/parent_deletion_el.md` and `docs/data_api_grants.md` in that repository.
The one-time maintenance SQL scripts outside `migrations/` are manual utilities,
not deployment steps.
