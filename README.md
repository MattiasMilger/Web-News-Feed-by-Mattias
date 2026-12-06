# Web News Feed by Mattias

A browser-based RSS news feed reader built with vanilla HTML, CSS, and JavaScript. Runs entirely client-side - no server or backend required. Designed for GitHub Pages.

## Try It Out

The live version is available at: **https://mattiasmilger.github.io/Web-News-Feed-by-Mattias/**

### Run Locally

Open `index.html` in a modern browser. No build tools or dependencies required.

## Features

- **RSS Feed Reading** - Fetch and display articles from any public RSS/Atom feed.
- **Amalgamated Feeds** - Combine multiple RSS sources into a single category (comma-separated URLs).
- **Feed Organization** - Arrange feeds into up to 10 rows; each feed has a row (1-10) and an order (1-10) controlling its position within the row. Max 10 feeds per row.
- **Auto-Disable Failing Sources** - An RSS source (one URL inside a feed) that fails a number of automatic checks in a row is switched off and no longer fetched, so dead sources stop using resources. Set the number under **Settings** in Manage Feeds (default 6, `0` = never disable automatically). Only automatic checks count: the refresh button, being offline, or a general proxy outage (nothing answering at all) never disable anything. A disabled source is locked in Edit Feed until you enable or remove it, and a feed whose sources are all disabled shows a hollow dot.
- **Test, Disable & Enable Sources** - In Edit Feed each RSS source has a **Test** button (tries it now and reports whether it works and how many articles it returned), a **Disable/Enable** button for turning a source off or on by hand, and a remove button. Disable/Enable is applied when you press Save.
- **Source Badges** - Every article displays its source domain.
- **Pagination** - Articles displayed 12 per page, up to 10 pages per feed.
- **Live Search** - Filter and highlight articles by keyword in real-time.
- **Dark / Light Theme** - Toggle between dark and light modes (dark by default).
- **Refresh Button** - The refresh button (&#x21BB;) re-fetches every feed immediately, ignoring the cache and retry waits. Articles stay on screen and update in place. It is only disabled while it is running; its tooltip shows how old the open feed is.
- **Auto-Refresh** - A feed refreshes in the background once its articles are older than 30 minutes (feed clicks, returning to the tab and a 5-minute background check all follow the same rule). A feed that fails, or where some of its sources fail, is retried after 5 minutes, then 10, 20... up to 30 minutes. Nothing is fetched while offline, and everything catches up when the connection returns. If you have scrolled down, new articles wait until you are back at the top. The timings are constants at the top of `config.js`.
- **Article Cache** - Loaded feeds are cached (in memory and `localStorage`), so switching feeds or reloading shows articles instantly; stale feeds refresh in the background while their old articles stay visible. "Fetching news..." only appears when a feed has nothing to show yet.
- **Cached Notice** - When the articles on screen are only a saved copy (the last update failed so the feed's dot is red, you are offline, or a source of an amalgamated feed did not answer), a "Cached" notice above the list explains why and shows how old the copy is. It clears itself when the feed updates successfully.
- **data config** - Export, import, or reset your configuration via JSON files, accessible in the site footer directly above the repository link.
- **Persistent Storage** - All settings saved in your browser's `localStorage`.
- **Responsive Design** - Works on desktop and mobile devices.
- **Easy Dismissal** - All dialogs and menus close by clicking the background overlay, using the Close button, or pressing `Escape`.

## Project Structure

```
Web News Feed by Mattias/
├── index.html      # Main HTML structure and page layout
├── style.css       # Styling, theming (CSS variables), responsive design
├── config.js       # Configuration constants, state management, localStorage, export/import/reset
├── rss.js          # RSS/Atom feed fetching (via CORS proxies), XML parsing, article extraction
├── utils.js        # Utility functions: datetime display, messages, search highlighting
├── dialogs.js      # Modal dialog logic: feed manager, config manager, add/edit/remove feeds
├── ui.js           # Main UI controller: feed buttons, article rendering, pagination, app init
└── README.md       # This file
```

### Module Responsibilities

| Module | Purpose |
|---|---|
| `config.js` | App constants, runtime state, load/save to `localStorage`, export/import/reset |
| `rss.js` | RSS fetching via CORS proxies with fallback, XML parsing, amalgamation |
| `utils.js` | Message notifications, date formatting, text highlighting |
| `dialogs.js` | Modal dialogs: feed manager, config manager, add/edit feeds |
| `ui.js` | Feed buttons, article display, pagination, search, theme toggle, app bootstrap |

## How It Works

1. **Configuration** loads from `localStorage` on startup. If none exists, default feeds (Cyberthreats, AI, IT General) are loaded.
2. **Feed buttons** are rendered in rows, sorted by each feed's row (1-10) then order (1-10) within that row.
3. Clicking a feed button shows its cached articles immediately. If they are older than 30 minutes (and the feed is not waiting to retry after a failure), the RSS URLs are fetched through **CORS proxies** (with automatic fallback) since browsers block direct cross-origin requests; the old articles stay on screen, the feed's dot pulses, and the list updates in place when the fetch finishes. A feed with nothing cached shows "Fetching news..." (and its first articles as soon as one source answers). A failed feed is retried automatically with a growing wait (5, 10, 20... up to 30 minutes) - use the refresh button to retry at once.
4. The XML response is parsed client-side using `DOMParser`, supporting both RSS 2.0 and Atom formats.
5. Articles are sorted by publication date (newest first) and displayed with **pagination** (12 per page, max 10 pages).
6. The **search box** filters articles in real-time and highlights matching text.
7. **Source switching**: after each automatic check of a source, a success resets its failure count and a failure adds one; when the count reaches the Settings value the source is disabled and skipped from then on.
8. **Feed management** (add, edit, remove) is done through the Manage Feeds dialog. Each feed has a row and an order; editing a feed into an occupied slot swaps the two feeds.
9. **data config** (accessed via the site footer) allows exporting your setup as a JSON file, importing a previous export, or resetting to defaults (with typed in-app confirmation).

## Technical Notes

- **No external dependencies** - pure vanilla HTML, CSS, and JavaScript.
- **CORS Proxies** - Multiple free proxies are tried with automatic fallback (`allorigins.win`, `cors.lol`, `codetabs.com`, `cors.eu.org`, and `rss2json.com` as a last resort). The fastest working one is tried first, and a slow one is raced by the next after 2 seconds. Proxies that are rate limited, need an API key, or keep failing are skipped for a while (up to 30 minutes, 6 hours for API-key errors); their state is shown under **Settings → Connection** in Manage Feeds, with a "Retry all proxies" button. rss2json only returns the newest 10 items per source, so older cached articles from that source are kept. No API keys are used.
- **Forgiving parsing** - Feeds with HTML entities (`&nbsp;`), bare `&` or control characters are repaired before parsing; non-UTF-8 feeds (e.g. ISO-8859-1) are decoded correctly; Atom, RSS 1.0/2.0 and JSON Feed are supported. Testing a web page instead of a feed suggests the page's own feed URL. The same article appearing in two sources of one feed is shown once.
- **Caching** - Completed fetches are kept per feed for 30 minutes (fresh) and up to 24 hours (still shown, and refreshed when stale). A feed switched away from mid-load keeps loading and is cached when it finishes. If a source in an amalgamated feed fails, its previously cached articles are kept. Writes to `localStorage` are batched (and flushed when the page is hidden or closed) so several feeds finishing together do not stall the page.
- **Source health** - Consecutive failures per source are counted (at most once per 2 minutes per source, so a source shared by two feeds isn't counted twice for one outage) and kept in `newsfeed_source_health`; a success resets the count. Which sources are disabled, and the auto-disable setting, are part of the config and are included in Export/Import. State is kept per source URL, so the same URL used in two feeds is one source. Disabling a source also removes its saved articles from the feeds. The timing constants are at the top of `config.js`.
- **localStorage** - Configuration (`newsfeed_config`), the article cache (`newsfeed_cache`) and the source failure counters (`newsfeed_source_health`) persist in the browser. Clearing browser data will reset feeds to defaults.

## Browser Support

Works in all modern browsers (Chrome, Firefox, Edge, Safari). Requires JavaScript enabled.

## Credits

**Developer**: Mattias Milger  
**Email**: mattias.r.milger@gmail.com  
**GitHub**: [MattiasMilger](https://github.com/MattiasMilger/Vasenvaktaren)

## More Projects

Check out more of my work at [mattiasmilger.github.io](https://mattiasmilger.github.io/)
