# Streaming Regional Filter (India)

Hide Indian movies and shows on **Netflix** and **Prime Video** in Chrome.
The extension checks titles against a bundled Wikidata catalog, so it needs
no API key and makes no network requests. It changes what you see in the
browser without changing your account or recommendations.

| What you see | What the filter does by default |
| --- | --- |
| A mixed row such as “Top 10 in India” | Checks each card and keeps the other titles visible. |
| A category such as “Hindi Movies” | Hides the entire row, which can include foreign dubs. |
| A search result or featured banner | Checks the title and any available origin or release year. |

## Install in Chrome

1. On GitHub, choose **Code → Download ZIP** and extract the archive.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the extracted folder containing `manifest.json`.
4. Refresh any open Netflix or Prime Video tabs. Filtering starts automatically.

**To update**, replace the files in the folder you loaded, click **Reload**
on the extension’s card in `chrome://extensions`, then refresh the streaming tabs.

## Try it and adjust the filter

Open the extension popup, uncheck **Filter enabled**, then click **Save**.
Hidden cards and rows return in open tabs. Check it again and save to resume
filtering. You only need to refresh tabs after installing or updating the extension.

- **A foreign title disappeared?** Turn off **Hide shared-name titles too**
  and save. This keeps titles the catalog flags as ambiguous when the card
  lacks explicit origin information. The option is on by default.
- **Want to hide something else?** Enter one word or phrase per line and
  save. For example, `space` matches “Lost in Space” but skips “Spaceballs”.
  These rules apply to titles and category headings on both services,
  regardless of origin. Remove the line and save to restore anything hidden
  only by that rule.

## Automatic filtering

The extension bundles a country-of-origin catalog containing tens of thousands
of Indian films, TV series, and web series from Wikidata. It includes English
names, aliases, original titles where available, and release years. The current
count and catalog build date appear in the popup. No API key is needed.
The previous version's explicit title blocks remain as a small compatibility
fallback for missing catalog records and familiar short names.

- **Title detection:** checks poster image alt text, card attributes, accessible
  labels, text titles, and banner logos rather than relying on one link label.
- **Title variants:** handles punctuation, “Play”/“Watch” labels, season numbers,
  language-edition suffixes, and “The Movie” suffixes.
- **Origin metadata:** uses explicit country-of-origin metadata when a card
  supplies it. A dub's audio language or Indic script alone is not origin proof.
- **Dynamic pages:**** rechecks lazy-loaded posters, text/label changes, new cards,
  and recycled cards. There is no periodic whole-page polling.

## Supported pages

- Netflix `www.netflix.com`: browse rows, title cards, search/galleries, billboards.
- Prime Video `*.primevideo.com`: modern `article`/list cards, poster-only cards,
  search/detail links, featured banners and carousels.
- Amazon `www.amazon.com`, `www.amazon.in`, `www.amazon.co.uk`: `/gp/video/` pages, including `/detail/` and
  `/dp/` links within those pages.

## Privacy and limitations

Filtering happens locally with only the `storage` permission. The extension
makes **no network requests**, sends no browsing history to a service, and does
not change either platform's recommendations or account settings. Settings, including custom terms, sync
through Chrome; the catalog is bundled with the extension.

This is broader than a hand-picked list, but cannot guarantee every title is
removed. Wikidata can have missing, outdated, or incorrect country/name/year
records. Newly released or unlisted titles, unfamiliar page layouts, and posters
with no accessible text can escape detection. Shared names remain inherently
ambiguous without origin metadata. Language rows can also contain foreign dubs.

## Development

Node.js 22 or newer:

```sh
npm ci
npm test
```

Tests cover Prime/Amazon and Netflix fixtures, country and title matching,
shared-name handling, poster-only cards, banners, lazy loading, recycled cards,
settings restoration, and storage failures. These fixtures do not prove current
logged-in Chrome compatibility; verify real streaming pages after reloading.

Rebuild the offline catalog before shipping an update:

```sh
npm run catalog:update
npm test
```

The build script queries Wikidata's public data through the QLever mirror,
collecting productions with country of origin **India** (including coproductions)
and checking for names shared with non-Indian films and series. It validates the
result before replacing `catalog.js`; a failed query preserves the old catalog.
This build step is the only part that contacts a catalog service. It requires no
credentials and sends no viewing history. QLever's source snapshot can lag behind
Wikidata; the recorded build date is the retrieval date.

Data: [Wikidata](https://www.wikidata.org/), structured data under
[CC0](https://www.wikidata.org/wiki/Wikidata:Licensing).
Query service: [QLever](https://qlever.dev/wikidata).
