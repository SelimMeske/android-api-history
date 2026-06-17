# The Android API Record

A single-page reference site documenting every Android platform release from
**API level 1 (2008) to API 37 today** — including Android 17 (API 37, released
June 2026) — with what each release introduced and **33 in-depth deep dives** on the platform shifts
that reshaped how Android apps are built (the runtime, permissions, scoped storage,
Compose, coroutines, background limits, and more).

Every release and deep dive links to its **primary sources** — official Android
documentation (`developer.android.com`, `source.android.com`), the Android
Developers Blog, and the Android version history.

## Stack

- A single, self-contained `index.html` — no dependencies, no build step.
- Vanilla JavaScript with client-side **hash routing** (`#/v/23`, `#/topic/scoped-storage`).
- Works offline and renders a no-JS fallback.

## Run locally

Just open the file:

```sh
open index.html
```

Or serve it (any static server works):

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy

### GitHub

```sh
git remote add origin git@github.com:<you>/android-api-record.git
git push -u origin main
```

### Netlify

The repo includes `netlify.toml`, so no dashboard configuration is needed:

- **Build command:** _(none)_
- **Publish directory:** `.`

Connect the GitHub repo in Netlify (**Add new site → Import an existing project**)
and it deploys on every push to `main`. Or deploy by hand with the CLI:

```sh
npx netlify-cli deploy --prod
```

## Project layout

```
index.html      # the entire site (content + styles + router)
netlify.toml    # publish dir, security headers, SPA fallback
README.md
```

## Editing content

All content lives in two arrays near the bottom of `index.html`:

- `VERSIONS` — one object per release (`api`, `ver`, `name`, `codename`, `date`,
  `summary`, `sections`, `related`).
- `TOPICS` — one object per deep dive (`id`, `title`, `since`, `blurb`, `body`, `links`).

Source citations live in the `VERSION_DOCS` and `TOPIC_SOURCES` lookup tables just
below those arrays.

## Sources

Compiled from official Android documentation and cross-checked against the Android
version history. Last reviewed June 2026.
