# Cielo Hub website

A single-page site. No build step is needed.

## Files
- `index.html`: the whole page (layout, styles and scripts)
- `logo.png`: the Cielo logo
- `og-image.png`: the picture shown when the link is shared

## Publishing with GitHub Pages
1. Upload these files to the root of the repository.
2. Go to Settings, then Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. The site goes live at the address GitHub shows, usually within a minute or two.

## Using cielohub.uk
In Settings, then Pages, add `cielohub.uk` as the custom domain, then follow GitHub's DNS instructions with your domain provider.
Once it's live, change the `og:image` line in `index.html` to the full address, `https://cielohub.uk/og-image.png`, so link previews show the picture.

## Forms
The demo form is sent to a Google Apps Script in the Yellow Sky Google account (code in `apps-script/Code.gs`). It emails each request to alex@cielohub.uk and logs it in the "Cielo website enquiries" Google Sheet. If the visitor used the calculator first, their figures are included.

The script's web app address goes in `index.html`, on the line starting `var FORM_URL`. Visitors just fill in the form and press the button. It never opens their email app.
