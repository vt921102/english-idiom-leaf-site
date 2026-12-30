# Idiom Leaf: website

The website of the iOS app **Idiom Leaf**, served by GitHub Pages from the `master` branch.

## URLs for App Store Connect

| Field | URL or value |
|---|---|
| Name | English Idiom Leaf |
| Marketing URL | https://vt921102.github.io/english-idiom-leaf-site/ |
| Support URL | https://vt921102.github.io/english-idiom-leaf-site/support.html |
| Privacy Policy URL | https://vt921102.github.io/english-idiom-leaf-site/privacy.html |
| App Privacy | Data Not Collected. The app has no network code and no third-party SDKs |

## Pages

- `index.html`: what the app does, with screenshots
- `support.html`: contact and common questions
- `privacy.html`: privacy policy
- `style.css`: styles for all pages, in the app's colors
- `app-store-badge.svg`: Apple's "Download on the App Store" badge, unchanged. Kept in the repo so that pages load nothing from other sites
- No font files: the site uses the font of the visitor's own device, which is San Francisco on Apple devices, like the app. Never add San Francisco files here, because Apple's license forbids it

Plain HTML and CSS. No build step, no scripts, no cookies.

## Keep in step with the app

- **Data:** if the app ever collects data, adds an account or goes online, update `privacy.html` and its date first.
- **Review waits:** the home page lists 3, 7, 14, 30, 60 and 120 days, from `Model/ReviewSchedule.swift`.
- **Settings:** `support.html` names buttons in Settings, such as "Save a copy", "App language" and "Meanings in".
- **Screenshots:** `screens/` holds each screenshot at 393 and 786 pixels wide.

## App Store and Facebook links

| Link | URL | Where it appears |
|---|---|---|
| App Store (app ID `6852429644`) | https://apps.apple.com/app/english-idiom-leaf/id6852429644 | The badge on the home page and the footer of every page |
| Facebook | https://www.facebook.com/englishpodcastforlisteningandspeaking | The footer of every page and "Contact us" on `support.html` |

- The store link has no country code, so Apple sends each visitor to the store of their own country.
- Every page has `<meta name="apple-itunes-app" content="app-id=6852429644">`, which makes Safari on iPhone show a banner that opens the app or its store page.
- Follow Apple's rules for the badge: do not redraw or recolor it, keep it at least 40 pixels tall, and leave clear space around it.

## Preview

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
