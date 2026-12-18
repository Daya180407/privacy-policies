# Privacy Policies

Privacy policy pages for all my apps. This repo is a static site for GitHub Pages.

## Structure

- `index.html` - main page with the app list
- `style.css` - shared styles
- `apps/template.html` - starter template for a new policy
- `apps/<app-name>.html` - one policy page per app

## Add a new app policy

1. Copy `apps/template.html` to `apps/<app-name>.html`.
2. Replace every `[bracketed]` placeholder with your text.
3. Open `index.html` and copy the example card comment. Change the app name and link it to `apps/<app-name>.html`.
4. Commit the changes.

## Enable GitHub Pages (one time)

1. Open repo Settings > Pages.
2. Under "Build and deployment", set Source to **Deploy from a branch**.
3. Pick branch **main** and folder **/ (root)**. Save.
4. After a minute, the site is live at: https://Daya180407.github.io/privacy-policies/

An app policy link looks like: https://Daya180407.github.io/privacy-policies/apps/<app-name>.html
