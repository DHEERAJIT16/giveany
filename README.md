One room, everyone's in.

A realtime group chat in a single HTML file. Pick a username, log in, and talk in one shared room. Built on Supabase, styled like Apple's Messages, and it follows your light or dark setting.

**Live:** https://dheerajit16.github.io/invictus-chat/

## Features

- Username and password sign-up, no email needed
- One shared room with the last 100 messages and live updates
- Enter sends, Shift+Enter adds a new line
- Admins can ban and unban members
- Light and dark themes, works on phone and desktop
- No build step and no dependencies beyond `supabase-js` from a CDN

## Run it

Open `index.html` in a browser, or serve the folder from any static host such as GitHub Pages.

It talks to the Supabase project set in the `createClient(...)` call at the top of the script. To use your own, replace that URL and publishable key.

## Backend it expects

- `profiles`: `id`, `username`, `is_admin`, `banned`
- `messages`: `id`, `user_id`, `body`, `created_at`, with realtime enabled for inserts
- Row-level security on both tables. The ban and admin checks in the page are only cosmetic, so the database policies must stop users from editing `is_admin` or `banned` on their own profile and from posting while banned.

## Notes

- Usernames are mapped to `<username>@invictus-chat.app` so Supabase email auth works without real emails. There is no password reset.
- The publishable key in `index.html` is meant to be public. Your RLS policies are what protect the data.

## License

[MIT](LICENSE)
Made by IWD ft. Claude
