# Partners in Food Solutions — FY26 Annual Report (web)

**Growth That Goes Further**: the web edition of the Partners in Food Solutions (PFS) fiscal year 2026 annual report.

This is a static, single-page site. It's plain HTML, CSS and JavaScript in one file, with no build step, no framework and no dependencies to install.

## What's in this repository

```
index.html     The whole report: markup, styles and scripts
images/        Photos, the PFS logo, partner logos and the CEO signature
.nojekyll      Tells GitHub Pages to serve the files as-is
```

## Viewing it locally

Open `index.html` in any modern browser. No server is needed.

## Publishing with GitHub Pages

1. Push this repository to GitHub.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder, then select **Save**.
4. After a minute or two, the report is live at `https://<your-account>.github.io/<repository-name>/`.

To use a custom domain (for example a subdomain of partnersinfoodsolutions.com), add it under **Settings → Pages → Custom domain** and follow GitHub's DNS instructions.

## Fonts

The page loads the Avenir typeface from the PFS Fonts.com web-font project, the same one the main PFS site uses. That licence only works on domains registered to it. On any other address (GitHub Pages, a local file, a staging domain) the page falls back automatically:

1. Avenir installed on the visitor's computer (most Macs have it)
2. Nunito Sans from Google Fonts

To get Avenir on a new domain, add that domain to the PFS Fonts.com project.

## Features

- **Navigation:** the PFS site header with an About menu, plus a hamburger menu on phones. A "you are here" dot rail on the right on tablets and desktops, and an "On this page" menu pinned to the top on phones.
- **Motion:** sections slide over the ones before them, with parallax photos, count-up statistics and growing chart bars. All motion is turned off for visitors who have "reduce motion" set on their device.
- **Responsive:** the layout adapts to phones, tablets and desktops without sideways scrolling.
- **Accessible:** all text is live text, with no words baked into images. Text colours meet WCAG 2.1 AA contrast. Images have alt text, and the charts and map have text descriptions. Headings and landmarks are structured for screen readers, and the page works with a keyboard alone.

## Making edits

Everything lives in `index.html`:

- **Text:** search for the words you want to change and edit them in place.
- **Photos:** replace a file in `images/` with one of the same name, or change the `src` in `index.html`. Update the image's `alt` text to describe the new photo.
- **Colours:** the brand colours are CSS variables at the top of the `<style>` block (`--green`, `--blue`, `--brown` and so on). The darker greens (`--green-a`, `--green-t`) are deliberate: they keep text and buttons readable. Check contrast before lightening them.
- **Section list:** the dot rail and "On this page" menu are built from the `SECS` list in the script near the bottom of the file. If you add, remove or rename a section, update that list to match its `id`.

## Credits

Content © Partners in Food Solutions. Partner logos belong to their respective companies. Please check with PFS before reusing any photos or logos elsewhere.
