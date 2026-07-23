# adinand-legal

Public legal documents for the Android app **Adinand Auto File Sorter**
(`com.jyoti.zenautofilesorter`), served via GitHub Pages.

- Privacy Policy — <https://jyotitech2025.github.io/adinand-legal/privacy.html>
- Terms of Service — <https://jyotitech2025.github.io/adinand-legal/terms.html>

## Why this repo is public and separate

Google Play's User Data policy requires an accessible privacy-policy URL, and the app holds
`MANAGE_EXTERNAL_STORAGE` — the highest-scrutiny permission on Play — so the policy has to be
reachable by anyone, including a reviewer who is not signed in.

The app's own repository stays **private**: it holds build configuration, product strategy, and a
history that once contained signing material. GitHub Pages on a private repo needs a paid plan, so
these two documents live here instead. This repo publishes exactly the pages that must be public
and nothing else.

## Notes

- Plain HTML with a `.nojekyll` marker, deliberately. A Jekyll build that fails silently would take
  the privacy policy offline, and an unreachable policy URL is a compliance failure — static files
  cannot fail that way.
- These URLs are referenced from the app's Settings screen and from the Play Console listing.
  **Do not change the file names** once the listing points at them.
- Drafted in-house, not reviewed by a lawyer.
