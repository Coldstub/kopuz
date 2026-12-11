# SoundCloud api-v2 fixtures

`mixed-selections.logged-out.json`: `GET https://api-v2.soundcloud.com/mixed-selections?limit=10&offset=0&linked_partitioning=1`,
the one call soundcloud.com/discover makes for its shelves, captured logged out on
2026-12-11 (no cookies, no account). Trimmed for size and to the fields the plugin
reads: three items per shelf, three track stubs per system playlist, users cut to
id/kind/username/permalink/avatar_url, and every `client_id`-bearing URL dropped
(`next_href` would carry it; all were null here).

Shape: `collection[]` of `kind: "selection"` shelves (`id`/`urn`, `title`,
`description`, `style`) whose items are `items.collection[]`, either

- `kind: "playlist"`: numeric `id`, `title`, `artwork_url`, `user`, `track_count`;
  tracks are not inlined (open with `/playlists/{id}`), or
- `kind: "system-playlist"`: URN `id` (`soundcloud:system-playlists:...`),
  `title`/`short_title`, `description`/`short_description`, `calculated_artwork_url`
  (`artwork_url` is null), and `tracks[]` as stubs (`id`, `kind`, `policy`,
  `monetization_model`) that the website fills with `GET /tracks?ids=<ids>`.

Logged out the feed had 3 shelves ("Artists to watch out for", "Curated by
SoundCloud", "Trending by genre") and no next page. A signed-in feed is personalised
and is not committed here.
