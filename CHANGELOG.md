# Changelog

## 0.1.2 — 2026-11-28

* Posts the channel preview only shows as “Please open Telegram to view this post” (all posts of some channels) now get a title, the start of their text (Telegram cuts it at about 1,000 characters) and their picture from the post’s own page, instead of the bare title “Post”. Each such post is loaded once and remembered.

## 0.1.1 — 2026-09-29

* When Telegram answers with its “View @channel” app page instead of the preview (it does so now and then), the feed reports a temporary “no preview this time” error instead of “not a public channel”, and the page is not kept in FreshRSS’s cache, so the next refresh fetches afresh.

## 0.1.0 — 2026-09-29

First release.

* Subscribe to a public channel with “Add a feed” and its link (`https://t.me/<channel>`, `t.me/s/<channel>`, a post link, `@<channel>`).
* Posts are read from the channel’s public web preview; no RSSHub, no Telegram account.
* Content: text with formatting and links, **every photo** of a post (albums included), video thumbnails, forwarded-from line, reply quote, link preview, documents, polls, buttons.
* Titles from the post’s first line; media-only posts get a label (Photo, Album · 5, Video…).
* RSSHub `/telegram/channel/<channel>` subscriptions can be read directly as well, and converted in one click together with hand-made “HTML + XPath” scrapers of `t.me/s/…`.
* Default refresh interval for new channels (1 hour), to stay clear of Telegram’s rate limits.
* English and Russian translations.
