# Subhansu Singh - personal site (Netlify)

Static site (`public/`) plus one small backend function (`netlify/functions/api.mjs`).
The backend gives you:

- a shared **profile view counter**
- an **owner-only Journey** section (posts and photos), protected by a PIN that is checked on the server

Your PIN is never stored in the code. You set it as an environment variable.

## Deploy (about 5 minutes)

1. Unzip this folder.
2. Create a new GitHub repository and upload the **contents** of the unzipped folder
   (the `public` and `netlify` folders, `netlify.toml`, `package.json`, `README.md`),
   same way you uploaded Confirm-Before-You-Walk.
3. In Netlify: **Add new site -> Import an existing project -> GitHub** and pick the repo.
   Leave the build settings as they are (`netlify.toml` sets everything).
4. Before or right after the first deploy: **Site configuration -> Environment variables -> Add a variable**
   - `OWNER_PIN`    = your login PIN (a longer password also works)
   - `TOKEN_SECRET` = any long random text (for example 30+ random letters and numbers)
5. **Deploys -> Trigger deploy -> Deploy site** (needed after adding variables).
6. Open your site. Tap the lock icon in the top bar, enter your PIN, and the Journey section appears.

Drag-and-drop deploys will NOT work for the backend (they do not install the function's dependency).
Use the GitHub route above.

## How it behaves

- Everyone sees the projects, the games, the robot, the themes and the view counter.
- Only after logging in with the PIN do you see the Journey section, the Journey nav link and the posting box.
- Posts and photos are stored in Netlify Blobs and can only be read through the PIN-protected API.
  Photos are shrunk in the browser (max 1400px) before upload.
- The journey list refreshes every few seconds while you are logged in.
- The view counter counts once per browser tab session (reloading does not add a view).
- Login lasts 12 hours or until you tap the lock icon again.
- Game scores, "pocket found" and similar are saved in each visitor's own browser.

## Notes

- If login says "not set up yet", `OWNER_PIN` is missing. Add it and redeploy.
- A 6-digit PIN is easy to guess by trying every number. For stronger protection use a longer PIN or a password.
- To test locally: `npm i -g netlify-cli`, then run `netlify dev` in this folder.
