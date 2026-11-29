# Finora v1.0.7 - changes

## Fixed
- XSS: all user data escaped before rendering; loaded/imported expenses sanitized
- Input validation on add-expense (amount cap, valid date, 80-char item)
- Removed fake Gmail/Facebook/GitHub login buttons
- Storage-failure warning instead of silent catch
- Reminder date bug (UTC vs local) fixed
- Footer: Backup / Restore / Delete all my data, disclaimer, privacy link
- Modals: role=dialog, Esc to close; reduced-motion; safe-area padding
- Service worker rewritten (GET only, ok-only caching, CDN caching for offline, live version.json)
- Manifest: maskable icon, id, lang, categories, shortcut, theme-matched splash
- Icons compressed; 180px apple-touch icon added
- Versions unified at 1.0.7 (index.html APP_VERSION, version.json, sw.js VERSION)
- Meta description, Open Graph tags, viewport-fit=cover, defer on Chart.js/confetti

## Still to do
- Real auth + cloud sync (Supabase/Firebase)
- Self-host Tailwind/Chart.js/fonts; build Tailwind
- Vite/TypeScript migration, tests, CI
- Push notifications; signed Play Store bundle
- Edit/undo expenses, custom categories, dark mode, Hindi
- Add contact email in privacy.html
