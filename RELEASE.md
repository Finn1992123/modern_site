# Web release 1.0.8+11

The embedded app in `public/app/` is built from `modern_language` commit
`7db47871bf77f3e0a5e4d3e925bc7a992a06cabf`.

It includes all application updates through 20 October 2026, including the
desktop spacing fixes, multiple-class student views, payment children and
dictation updates. The home menu uses two columns with the teacher menu on its
own row, and the white-to-turquoise background extends across the full screen.
Teacher class and homework lists follow school level order from Pre Junior to
Proficiency, with numeric group ordering within each level (JA2 before JA10).

Build from the Flutter repository:

```sh
flutter build web --release --base-href /app/ --pwa-strategy none
```

Copy `build/web/` into this repository's `public/app/`, preserving `.htaccess`.
The service worker stays disabled, matching previous releases, so browser
caching does not hide new deployments.

After pulling `main` on the hosting server, run its normal install/build/deploy
process and restart the Node application if required by the hosting panel.
Check `/app/version.json`: it should report version `1.0.8`, build number `11`.

## Database changes

Pulling or deploying this site does not apply Supabase migrations.
The Flutter repository includes these migrations for existing installations:

- `supabase/migrations/202610120001_cascade_parent_deletion.sql`
- `supabase/migrations/202610200001_explicit_data_api_grants.sql`

Apply them separately if they have not already been applied. See
`docs/parent_deletion_el.md` and `docs/data_api_grants.md` in that repository.
The one-time maintenance SQL scripts outside `migrations/` are manual utilities,
not deployment steps.
