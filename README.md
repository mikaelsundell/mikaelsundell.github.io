# Mikael Sundell — project homepage

A small static website for `mikaelsundell.github.io`. No build tools or dependencies are required. Project content lives directly in `index.html`; visual styles live in `styles.css`.

## Preview

Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000.

## Publish on GitHub Pages

1. Create a repository named `mikaelsundell.github.io` under the `mikaelsundell` account.
2. Push these files to its `main` branch.
3. In **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/(root)**.
4. The site will be published at https://mikaelsundell.github.io.

The website does not load or render this README. It is only for maintaining the site.

## Branding and content

The header displays the GitHub avatar alongside a text wordmark. The avatar is loaded from GitHub and can be changed through the `.avatar` image in `index.html`.

Descriptions are curated from project READMEs and repository descriptions. The open-source section links to upstream projects; it does not claim ownership of them.
