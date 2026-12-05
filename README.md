# luminaac.org

The LuminAAC marketing website. Plain HTML and CSS with no build step.

The app (My Voice, the Bridge and the family server) lives in
[marcusdax/luminaac-ultimate](https://github.com/marcusdax/luminaac-ultimate) and is served at luminaac.app.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Technology | `technology.html` |
| Get the app | `get.html` |
| About | `about.html` (with `about.css`, `hero-wave.js`, `tokens.css`, `brand/`, `vendor/three/`) |

`media/` holds screenshots from My Voice. `docs/` holds the brochure, user guide and clinician brief.

## Run it locally

```bash
python3 -m http.server 8080
```

## Hosting

Today: a Vercel project. `vercel.json` sends the old `/website/*` and `/welcome/*` addresses to the new ones.

Planned: a Cloud Storage bucket behind a load balancer on GCP. The same redirects then move into the load balancer's URL map.

Pictograms in the screenshots: Sergio Palao, ARASAAC (arasaac.org), CC BY-NC-SA, Government of Aragón.
