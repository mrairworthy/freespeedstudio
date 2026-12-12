# Free Speed Studio

[freespeedstudio.de](https://freespeedstudio.de) introduces good2way, goodCoffee and goodStats. The website uses static HTML, CSS, local images and system fonts.

## Products

- [good2way](https://good2way.com/) is the aviation reference app for iPhone and iPad. The home page covers [version 3.2.0](https://apps.apple.com/de/app/good2way/id6758906298).
- [goodCoffee](goodcoffee.html) and [goodCoffee auf Deutsch](goodcoffee-de.html) introduce the upcoming iPhone and iPad app. Both languages have support pages and a preview of the app privacy notice.
- [goodStats](goodstats.html) includes a product overview, [support](goodstats-support.html) and [app privacy information](goodstats-privacy.html) for the Mac app.

The [imprint](imprint.html) and [website privacy notice](privacy.html) apply to the studio website.

## Local preview

Run the following command from the website root and visit <http://127.0.0.1:8766/>.

```sh
python3 -m http.server 8766 --bind 127.0.0.1
```

## Deployment

GitHub Pages serves the root of `main`. Keep `CNAME`, `robots.txt`, `sitemap.xml` and `app-ads.txt` at the root. No build step is required.
