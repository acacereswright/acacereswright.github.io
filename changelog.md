# Changelog

## 2026-12-10

- **`_data/news.yml`** (new), **`news.md`**, **`index.markdown`**: Moved news items into a single data file. `news.md` now loops over all items and the homepage's News section loops over the first three (`limit: 3`), so new items only need to be added once at the top of `_data/news.yml`. This also fixes the homepage being out of sync with the news page (it was missing the December 10, 2026 item).
- **`_data/news.yml`**: Fixed typo in the December 10, 2026 item ("I haved passed" -> "I have passed").
