# adulixlabs.com

The Adulix Labs website, including each app's privacy policy (the URLs given to Google Play).

Plain static pages built by GitHub Pages with Jekyll: no JavaScript, no cookies, no analytics,
no third-party requests (the font is self-hosted). A Content-Security-Policy in the layout keeps
it that way.

| Path | Source |
| --- | --- |
| `/` | [index.html](index.html) |
| `/quilla/` | [quilla/index.html](quilla/index.html) |
| `/quilla/privacy/` | [quilla/privacy/index.md](quilla/privacy/index.md): **the** Quilla privacy policy |

The header and footer live in [_layouts/default.html](_layouts/default.html); styles in
[assets/site.css](assets/site.css). An app's pages set `app: <name>` in their front matter to use
its brand colour (see `.app-quilla`).

## Changing a privacy policy

The policy must match what the app actually does, and its Play Console Data safety answers. When
an app's data handling changes, update its policy here, change the effective date, and update the
Data safety form in the same release.

## Preview locally

```bash
podman run --rm -it -p 4000:4000 -v "$PWD":/srv/jekyll:Z -e JEKYLL_UID=0 -e JEKYLL_GID=0 \
  docker.io/jekyll/jekyll:pages jekyll serve --host 0.0.0.0
```

Then open http://localhost:4000.

## Hosting

GitHub Pages from `main`, custom domain `adulixlabs.com` ([CNAME](CNAME)), HTTPS enforced. DNS
is at Namecheap: four `A` records for `@` pointing to GitHub Pages, and a `www` `CNAME` to
`adulix-labs.github.io`. Mail (the Zoho `MX` and `TXT` records) is separate: don't touch it when
changing the site's DNS.

The Nunito font is under the SIL Open Font License ([assets/fonts/OFL.txt](assets/fonts/OFL.txt)).
