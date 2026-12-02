# hotelrobot-updates

Public update feed for **HotelRobot** (hotelrobot.eu). The website pulls `index.json` every hour and imports every file listed in `files` whose content has changed. Nothing here needs credentials: the site only reads public files.

## How an update works

1. Add a file `updates/YYYY-MM-DD.json` in the importer format (below).
2. Append its path to `files` in `index.json`.
3. Commit to `main`. The site imports it within about an hour; new robots, changed values and news appear on the site, in the change log (`/en/updates/`) and in the RSS feed (`/feed.xml`).

A file is imported again only when its content changes, so fix mistakes by editing the same file.

## Importer format

```json
{
  "_meta": { "version": "weekly-2026-12-09", "checked_at": "2026-12-09" },
  "sources": {
    "pudu_et1_web": { "title": "ET1 product page", "publisher": "Pudu Robotics", "url": "https://www.pudurobotics.com/en/products/et1", "type": "manufacturer_page" }
  },
  "manufacturers": [
    { "slug": "pudu", "name": "Pudu Robotics", "country": "CN", "website": "https://www.pudurobotics.com/", "summary": "One factual sentence." }
  ],
  "robots": [
    {
      "slug": "pudu-et1", "manufacturer": "pudu", "name": "PUDU ET1", "generation": "ET1",
      "category": "cleaning", "status": "published", "review": "auto_extracted", "created_at": "2026-12-09",
      "tasks": ["scrubbing"], "floors": ["hard"], "industries": ["hospitality"],
      "summary": "Two factual sentences in our own words.",
      "limitations": ["Concrete limitation a buyer should know."],
      "product_url": "https://...",
      "specs": { "width_mm": [552, "manufacturer", "pudu_et1_web"], "area_rate_practical_m2h": [[300, 720], "manufacturer", "pudu_et1_web", "optional note"] },
      "media": [
        { "type": "image", "url": "https://manufacturer-cdn/.../photo.png", "credit": "© Pudu Robotics", "source_url": "https://product page", "title": "PUDU ET1 – product image" },
        { "type": "video", "youtube": "VIDEOID1234", "title": "PUDU ET1 – official video", "credit": "Pudu Robotics" }
      ]
    },
    { "slug": "keenon-dinerbot-t9", "manufacturer": "keenon", "merge": true, "media": [ { "type": "image", "url": "https://..." } ], "specs": {} }
  ],
  "news": [
    {
      "slug": "short-kebab-slug", "date": "2026-12-08", "topic": "Product launch",
      "title": "Headline in sentence case",
      "summary": "One or two sentences.",
      "html": "<p>Own words, no copied paragraphs.</p><h2>What it means for buyers</h2><p>...</p>",
      "sources": [ { "title": "Publisher: headline", "url": "https://..." } ],
      "robots": ["pudu-et1"], "manufacturers": ["pudu"]
    }
  ]
}
```

Field keys, categories (`cleaning`, `delivery`, `serving`, `reception`, `multi-purpose`, `disinfection`), tasks, floors and industries are listed in `AGENTS.md`.
