# biyolokum.com static archive

- `site/` – the static site (about 63 MB, 978 files). Upload this folder.
- `wrangler.jsonc` – Cloudflare config pointing at `site/`.

## Deploy

Cloudflare Pages, direct upload (dashboard): Workers & Pages → Create → Pages → Upload assets → drag the `site/` folder.

Or CLI:

    npx wrangler deploy            # uses wrangler.jsonc (Workers static assets)
    # or
    npx wrangler pages deploy site --project-name biyolokum

Then add the custom domain `biyolokum.com` (and `www`) in the project settings.
URLs keep the original structure (`/2013/03/slug/`, `/category/x/`), so old links keep working.

## What was done

- 196 posts + the author page + the Turkish science blogs list page.
- 1,180,441 comments were found; 2,939 genuine ones are kept (2005–2022 plus 2 real ones from 2023).
  Everything from the 2023-06 → 2026 bot flood, plus 4 older spam items and trackback-style "…Wherever you go" pings, was dropped.
- 692 of 887 images were downloaded into `site/assets/img/`. The other ~184 were hosted on dead third-party hosts
  (old Picasa/Blogger/etc.) and still point at their original URL, shown faded.
- Added: archive page (`/arsiv/`), category pages, pagination, client-side search (`/ara/`).
- Comments are display-only (no form). Contact info on the author page is kept as it was public.
