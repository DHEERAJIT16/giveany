# INVICTUS

One room. Everyone's in.

A single-file realtime group chat. Sign up with a username and password, then talk in one shared room. Admins can ban and unban members.

## Stack

- `index.html`: all markup, styles and JS, no build step
- [Supabase](https://supabase.com): auth, Postgres and realtime (via `supabase-js@2` from a CDN)

## Run it

Open `index.html` in a browser, or serve the folder from any static host (GitHub Pages works).

It connects to the Supabase project set in the `createClient(...)` call near the top of the script. To use your own project, replace that URL and publishable key.

## Backend it expects

- `profiles`: `id`, `username`, `is_admin`, `banned`
- `messages`: `id`, `user_id`, `body`, `created_at` (realtime enabled on inserts)
- Row-level security on both tables. The ban and admin checks in the UI are cosmetic; the database policies are what enforce them.

## Notes

- Usernames are mapped to `<username>@invictus-chat.app` so Supabase email auth can be used without real emails. There is no password reset.

## License

[MIT](LICENSE)
