# Implementation Notes

## 2026-12-10 — News data-file refactor (Option A)

- **Single source of truth:** News lives in `_data/news.yml` as a newest-first list of `{date, text}`. Order in the file is display order; there is no date sorting, so new items must go at the top. Dates are kept as display strings (e.g. "December 10, 2026") rather than YAML dates to avoid reformatting.
- **All values quoted:** Several items contain `: ` (e.g. "AI Systems: Rethinking", "s-cubed: Strategic"), which would break unquoted YAML.
- **Markdown in items:** `text` is passed through `markdownify` and the wrapping `<p>` tags are stripped, so `*italics*` and `[links](url)` still render inline inside the list item.
- **Whitespace control:** Used `{%- endfor %}` so the loop emits no blank lines between bullets. Without it, Kramdown renders a "loose" list (each item wrapped in `<p>`), which changes spacing vs. the old hard-coded list.
- **Text preserved verbatim:** Copied items exactly from the old `news.md`. The existing typo "I haved passed" in the December 10 item was then fixed to "I have passed" at the user's request.
- **Homepage wording change:** The homepage previously had its own slightly different wording for the May 14 item ("Presented an invited talk..." vs. news.md's "I presented..."); it now uses the news.md wording. It also now shows the December 10 item, which it was missing.
- **Verification:** Did not run `jekyll build` (the session hook requires `theme: minima`, and `_config.yml` uses `remote_theme: jekyll/minima@...`). Instead rendered the homepage News section locally with the `liquid` + `kramdown` gems and confirmed a tight 3-item `<ul>` with italics intact.
