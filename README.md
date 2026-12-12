# Asia Strategic Review – Digital (ASR Digital)

Official independent website starter for Asia Strategic Review – Digital. The site complements the existing Medium publication at https://medium.com/asia-strategic-review.

## Features
- Responsive publication homepage
- Latest Medium stories via publication RSS feed
- Independent website article area
- About, contributor and editorial policy pages
- Static files; no paid theme, database or hosting required

## Publish free with GitHub Pages
1. Upload all files in this folder to the root of the public `asr-digital` repository (extract the ZIP first).
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then Save.
5. Wait for GitHub Pages to show your public website URL.

## Medium feed
The site reads `https://medium.com/feed/asia-strategic-review` through the external RSS-to-JSON service rss2json. This service may occasionally be unavailable; the direct Medium link remains available as a fallback.

## Independent articles
Add new article cards to `articles.js` in the `window.ASR_ARTICLES` array. For a more complete independent article publishing workflow (full article pages, author dashboard, database and login), a backend or CMS will be needed. This starter is static and has no private editor login.

## Before launch
- Add ASR's official editorial email to the contributor page.
- Confirm editorial policy and publication details with the editors.
- Ensure all content and imagery are owned, licensed or used with permission.
