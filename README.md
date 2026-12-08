# Tees Auto Body & Paint of Henderson: website

A one-page static site. No build step: `index.html` plus the `images/` folder.

## Preview locally
```
python -m http.server 5174
```
Then open http://localhost:5174

## Deploy (GitHub → Vercel)
1. Push this folder to a new GitHub repo.
2. In Vercel: **Add New → Project → Import** the repo.
3. Framework preset: **Other**. Leave the build command empty and keep the output directory as the root (`./`).
4. Deploy. After you connect a domain, put full URLs (https://yourdomain.com/images/...) in the `og:image` meta tag and the JSON-LD `image`/`logo` in `index.html`, and add the site URL to the Google Business Profile.

## Editing
- Phone, address and hours are in `index.html`. Search for `675-7777` or `Monday`. The open/closed badge logic is in the script (`OPEN`/`CLOSE`).
- Logo: `images/logo-mark.svg` (icon) and `images/logo-full.svg` (icon + wordmark, for social/print).
- Brand colors: the `:root` block at the top of the `<style>` (purple `--purple`, gold `--gold`, plum backgrounds).
- Photos: `images/*.webp`. The originals from Google Maps are in `images/raw/`, which git ignores.

## Estimate form
The hero form works without a backend. On submit it opens the visitor's text app with a pre-filled message to (702) 675-7777.
That only works if that number can receive texts. To receive requests by email instead (recommended):
1. Create a free form at https://formspree.io and copy its endpoint (`https://formspree.io/f/xxxxxxx`).
2. In `index.html`, search for `FORM_ENDPOINT` and paste the endpoint between the quotes.
