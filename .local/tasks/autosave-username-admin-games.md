# Auto-save Username & Admin-only Game Controls

## What & Why
Two small UX/security improvements:
1. **Auto-save username on login** — save the last used username to `localStorage` after a successful login, and pre-fill it next time the login page loads. Users don't have to retype their username every visit.
2. **Admin-only game management** — the Games page currently shows ADD GAME, edit (pencil), and delete (trash) buttons to every logged-in user. These must be hidden from non-admin users; only admins should see them.

## Done looks like
- On the login page, the USERNAME field is pre-filled with the last successfully logged-in username (if any).
- On the Games page, non-admin users see the game list but no ADD GAME button and no edit/delete icons on each card.
- Admin users still see and can use all game management controls as before.

## Out of scope
- Saving passwords or any other credentials.
- Changing backend permission checks (API already enforces admin-only for game mutations).

## Steps
1. **Login page — save & restore username** — On successful login in `onSubmit`, write the username to `localStorage` (key: `mdw_last_username`). On page load, read that key and use it as the `defaultValues.username` for the form.
2. **Games page — admin gate controls** — Import `useAuth` and read `user.role`. Wrap the ADD GAME `<Dialog>` trigger button in a conditional that only renders for admins. Similarly, conditionally render the edit and delete `<button>` elements inside each game card only when the user is admin.

## Relevant files
- `artifacts/mdw-panel/src/pages/login.tsx`
- `artifacts/mdw-panel/src/pages/games.tsx`
- `artifacts/mdw-panel/src/lib/auth.tsx`
